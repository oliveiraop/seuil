# Galaxy Buds4 Pro Auto Switch between a Galaxy S24 and Linux

Investigation performed on December 11, 2026 (`America/Bahia`). The repository baseline was Seuil `v1.0.2` (`0a1513c`); the work is on `debug/galaxy-s24-coc`.

## Environment

| Component | Environment |
| --- | --- |
| Operating system | Ubuntu 26.04 LTS, `pt_BR.UTF-8` locale |
| Kernel | `7.0.0-48-generic` |
| Bluetooth stack | BlueZ 5.85 |
| Audio stack | PipeWire 1.6.2 with WirePlumber 0.5.13 |
| Desktop | GNOME |
| Adapter | TP-Link UB500, USB ID `2357:0604`, Realtek RTL8761 family, controller `hci0` |
| Phone | Samsung Galaxy S24 |
| Earbuds | Samsung Galaxy Buds4 Pro |
| Seuil | 1.0.2; `seuil.service` runs as a systemd user service |
| Other Bluetooth client | GalaxyBudsClient installed locally; it was not running during the investigation |
| Credentials | Existing file at `~/.config/seuil/credentials.json`; contents were not read or included here |

Bluetooth MAC addresses and other unique device identifiers are omitted from this public report. No authentication keys, tokens, or credential values are included.

The authenticated LE pairing restored the Samsung command channel. Four transfers in each direction were confirmed. On the last return to the PC, Chrome kept playing and moved from the built-in speakers to the Buds without user intervention in the player. Switch latency and call priority are the next items to validate.

## Diagnosis and evidence

| Symptom | Evidence and conclusion |
| --- | --- |
| Timeout while opening the command channel | BlueZ initially stored only `[LinkKey]` for the S24. Seuil received a PSM in advertisements from a resolvable private address (RPA), then tried the configured public address as `LePublic`, without an IRK to resolve that RPA. Turning the S24 Bluetooth off and on changed the PSM from `0x009a` to `0x00b0`. The capture showed a connectable RPA at roughly −78 to −82 dBm RSSI. A diagnostic socket using the address, `LeRandom`, and PSM from the same advertisement opened the physical link. |
| SMP failure when connecting to the advertised address | In the socket test, Linux offered `NoInputNoOutput` while the S24 required MITM. Linux ended pairing with `Authentication requirements (0x03)`. `Device1.Pair` also failed because no agent was available. A temporary D-Bus `KeyboardDisplay` agent allowed numeric comparison and LE pairing. BlueZ then stored `[IdentityResolvingKey]`, `[PeripheralLongTermKey]`, and `[SlaveLongTermKey]` under the public identity, alongside the existing `[LinkKey]`. |
| Socket reported ready before the handshake | `bluer` 0.17.4 waits for write readiness after `EINPROGRESS` and checks `SO_ERROR`. The diagnostic socket reported `SO_ERROR=0` before SMP had completed. In daemon attempts, the first write failed with `ENOTCONN` after the existing 500 ms handshake delay. The upstream report concerns classic L2CAP and is a reference about readiness, not confirmed to share this root cause. [bluez/bluer #163](https://github.com/bluez/bluer/issues/163) |
| Authenticated channel after LE bonding | At `12:50:00.493`, the host sent `LE Connection Request (0x14)` on handle 16, PSM `0x00b0`, source CID 64, shortly after AES-CCM became active. At `12:50:00.585`, it received a successful `LE Connection Response (0x15)` with destination CID 77. The daemon logged `security=Fips`, completed the Samsung handshake, and reported readiness at `12:50:01.313`. The service itself opened the channel after restart. |
| Local audio stayed `Idle` or caused repeated requests | In Portuguese, `pactl` prints localized labels such as `Entrada do destino`, `Cork`, and `Mudo`, which the English text parser did not recognize. In one reproduction, PipeWire showed Chrome continuously uncorked while Seuil switched from `Idle` to `Streaming` after about 644 ms and repeated its request. Handling of missing `State:` was already present in version 1.0.2. [Eddie02345/seuil #10](https://github.com/Eddie02345/seuil/issues/10) |
| Chrome paused after the Buds returned to the PC | A D-Bus monitor recorded `org.mpris.MediaPlayer2.Player.Pause` from the `wireplumber` process at `12:50:33.085`. During that interval, the graph moved through `headset-head-unit` and then to `a2dp-sink`. Retesting with `linking.pause-playback=false` kept playback running through the switch. [WirePlumber linking and MPRIS hooks](https://pipewire.pages.freedesktop.org/wireplumber/scripting/existing_scripts/linking.html) |

On the third return to the PC, the user reported about 20 seconds of silence and crackling during recovery. The S24 LE handle dropped with `Connection Timeout (0x08)` at `12:50:31.557`. The kernel logged corrupted SCO at `12:50:54`, and PipeWire logged missing packet acknowledgements at `12:50:57`. The authenticated channel returned without intervention at `12:51:00.638`. The last return to the PC did not repeat this failure. The records point to a transport interruption; whether radio, firmware, USB, or driver caused it remains unresolved.

MCF advertisements of 22 and 26 bytes worked during the investigation. The cause of the earlier registration failure remains open. GalaxyBudsClient was not running. HCI captures, PipeWire graph samples, and MPRIS logs were kept in private temporary files on the local machine.

## Repository changes

- In [`daemon/src/ble/l2cap.rs`](../daemon/src/ble/l2cap.rs), socket connectivity and negotiated encryption at security level `High` or above are checked before the Samsung handshake. Socket connection, security validation, and MTU reading share the 10-second deadline. Logs include the handle, MTU, and security level so the socket can be correlated with HCI events.
- In [`daemon/src/media/mod.rs`](../daemon/src/media/mod.rs), the `C` locale is applied to the `pactl` subprocess. The transition to `Idle` now requires 600 ms continuously below the threshold, and the supervisor preserves the last state when recreating the monitor. The start window remains configurable; tests used 200 ms. Regression tests cover locale handling and short peak dips.
- `cargo build --locked --release` and `cargo test --locked` passed: 344 tests passed, 15 ignored, and none failed. `cargo clippy --locked --all-targets` completed with the pre-existing `byteorder` unused dependency warning.

## Local system changes

| Change | Location and effect |
| --- | --- |
| Authenticated S24 LE bond | One-time BlueZ pairing using numeric comparison. The IRK and LTKs were stored with the identity already used by Classic pairing. The pairing agent used for diagnosis was temporary. |
| Seuil installation and restarts | The tested build replaced `~/.local/bin/seuil`. The original binary is backed up at `~/.local/bin/seuil.pre-s24-20261211`. The earlier build with CoC validation and locale changes, before the 600 ms debounce, is at `~/.local/bin/seuil.pre-media-hold-20261211`. |
| Removed the service locale workaround | The active unit drop-in `~/.config/systemd/user/seuil.service.d/locale.conf` was archived as `locale.conf.pre-s24-20261211` in the same directory. The validated service inherited `LANG=pt_BR.UTF-8`. |
| Restored WirePlumber Bluetooth roles | `~/.config/wireplumber/wireplumber.conf.d/51-bluetooth-roles.conf` was absent and was recreated with `bluez5.roles = [ a2dp_source hfp_ag bap_source bap_sink ]`. After restarting WirePlumber, the adapter stopped advertising A2DP Sink and HFP Hands-Free. Direct S24-to-Buds playback was confirmed by listening, the Buds disconnecting from Linux, and the absence of S24 audio in the PipeWire graph. |
| Playback pause policy when an output disappears | `wpctl settings --save linking.pause-playback false` saved the user-session setting in `~/.local/state/wireplumber/sm-settings`. This setting applies to removed audio outputs in the session. The Buds A2DP and HFP profiles remain available. [WirePlumber settings](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/settings.html) |

Existing Samsung credentials and global configuration were preserved. The Rust toolchain, build dependencies, and diagnostic files were kept in `/tmp`. Temporary monitors were stopped after the tests.

## Physical test results

| Scenario | Result |
| --- | --- |
| PC → S24 | Four transfers confirmed with audio directly from the S24. The first displayed a connection failure notice before audio reached the Buds. The following rounds felt fast. |
| S24 → PC | Four transfers confirmed. The first three required resuming Chrome after it paused. In the fourth, after changing the pause policy, playback continued and switched to the Buds automatically. |
| Stability | The third return to the PC had the transport failure described above. The fourth maintained audio and the authenticated channel during observation, without another pause or repeated request. |
| Independence and persistence | After the initial LE bond, the service re-established the channel by itself across `seuil.service` restarts. A full computer reboot remains for a later round if needed. |
| Calls | Pending; a physical call test was not available during this session. |

## PC handoff latency

On the S24, the user heard music in the Buds almost immediately after pressing play. With the phone volume raised, any sound from its speaker was imperceptible. Android's routing policy and the instant of the first speaker sample still need measurement. On the PC, Chrome initially played through the built-in speakers and kept playing there until the Buds took over in the last retest. The user estimated a 3–5 second wait.

The intervals below come from the Seuil journal and PipeWire graph samples collected about once per second. The start is the first sample showing Chrome on the built-in output. `ConnectProfile` confirmation is when BlueZ returned. In all four rounds, the first sample showing Chrome on the Buds used `headset-head-unit`. The final point is the next sample showing Chrome on the Buds over `a2dp-sink`. The user's listening experience is the reference for when the change became audible.

| PC handoff round | Chrome internal to request | Request to S24 response | Response to BlueZ A2DP confirmation | Confirmation to first Buds route | HFP route to A2DP |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 at 12:41 | 1.88 s | 0.31 s | 2.22 s | 4.11 s | 2.12 s |
| 2 at 12:45 | 1.84 s | 0.17 s | 2.82 s | 3.75 s | 2.17 s |
| 3 at 12:50 | 2.31 s | 0.13 s | 3.05 s | 3.07 s | 2.15 s |
| 4 at 12:54 | 1.52 s | 0.20 s | 2.45 s | 4.34 s | 2.13 s |

In the last round, the request went out at `12:54:02.732`, the S24 responded at `12:54:02.935`, and BlueZ confirmed A2DP at `12:54:05.384`. Chrome appeared on the Buds at `12:54:09.722`, and the graph showed `a2dp-sink` at `12:54:11.854`. The time between the two sampled Chrome routes was about 8.5 seconds in all four rounds; this is an operational measurement, distinct from perceived audio latency. All `ConnectProfile` calls succeeded on the first attempt. Seuil's 5-second per-attempt timeout is a ceiling; the measured S24 response was under one third of a second.

### Next latency experiments

1. Measure five switches in each direction with the same track, fixed volume, and the CoC channel already active. Use monotonic timestamps for play, first audio peak, request and CoC response, `ConnectProfile`, `MediaTransport1` state, profile change, PipeWire link creation, and audible confirmation. On the S24, record externally near its speaker to distinguish no speaker audio from a segment too short to notice. Report time to the Buds separately from audible time at the phone speaker.
2. First investigate the BlueZ → WirePlumber → PipeWire sequence. Check when `MediaTransport1` becomes active, whether a client opens the microphone, why `headset-head-unit` appears before A2DP, and when the stream follows the default output. The installed WirePlumber scripts include a hook that can suspend route rescan for up to 2 seconds after a Bluetooth output disappears during a profile change. Its connection to these measured intervals is only a hypothesis until graph events confirm it. [WirePlumber routing](https://pipewire.pages.freedesktop.org/wireplumber/scripting/existing_scripts/linking.html)
3. Measure startup of the `parec` tap and time to its first useful sample before changing `media_window_ms`. The 200 ms value explains only part of the 1.5–2.3 seconds before the request. A PipeWire event subscription or lower-latency tap is useful only if it preserves filtering of media, alerts, and voice capture.
4. If speaker playback remains disruptive after reducing latency, consider a per-stream option that briefly holds the internal output while a handoff request is active. Detection must keep receiving audio while output is held, and cancellation, rejection, or timeout must restore normal routing. Measure lost audio at the start and the silence introduced by this option.
5. If SCO failures and timeouts recur, correlate each link's HCI handle, HFP/A2DP transitions, RSSI, and USB events. An initial comparison can keep the kernel and firmware unchanged and vary only the adapter's position or USB port, with a baseline run before and after.

## Pending call test

Prepare Seuil journal, PipeWire input/output profiles, and Bluetooth event capture before the first physical action. For each stage, ask the operator to perform the action, wait for physical confirmation, and record the time, audio destination, active microphone, pauses, crackling, and dropouts. Use a test call with an interlocutor who can confirm two-way audio.

| Step | Physical action | What to verify |
| --- | --- | --- |
| F1 | With the Buds connected to the PC, start a meeting and use the Buds for input and output. Start PC media during the call. | Voice and microphone remain usable. Record the active profile, how media is handled, and whether media causes an unintended handoff request. |
| F2 | Keep the meeting active, receive an ordinary S24 notification, and leave phone media stopped. | Buds stay with the meeting and the notification does not cause a transfer. Record where the notification sound was heard. |
| F3 | During the meeting, receive a call on the S24. Let it ring briefly, confirm where the ringtone is heard, then answer. | Distinguish ringtone from answered call. If the S24 sends `BudsSwitchRequest` with `reason=2`, correlate call priority, actual output, and microphone. Confirm what happens to the PC meeting. |
| F4 | During the S24 call, start PC media briefly. | PC media does not reclaim the Buds while the call owns them. Check that media handoff requests are suppressed in the journal. |
| F5 | End the S24 call and, after confirming the Buds state, resume the meeting or start PC media. | Confirm call priority ends, expected audio and microphone recover, and no repeated switching occurs. |

Current code distinguishes media (`reason=1`) and call (`reason=2`) requests. The physical test should check whether the S24 sends these reasons to Seuil and whether the call-ended announcement releases the block at the correct time. Repeat any failing scenario before changing the policy. [Daemon handoff handling](../daemon/src/main.rs)

## Rollback and upstream contribution

To restore the executable and user settings from before the investigation, use the backups and remove the recreated WirePlumber fragment. Restart services while audio is paused.

```bash
install -m 0755 ~/.local/bin/seuil.pre-s24-20261211 ~/.local/bin/seuil
cp -p ~/.config/systemd/user/seuil.service.d/locale.conf.pre-s24-20261211 \
  ~/.config/systemd/user/seuil.service.d/locale.conf
wpctl settings --delete linking.pause-playback
wpctl settings --reset linking.pause-playback
mv ~/.config/wireplumber/wireplumber.conf.d/51-bluetooth-roles.conf \
   ~/.config/wireplumber/wireplumber.conf.d/51-bluetooth-roles.conf.disabled
systemctl --user daemon-reload
systemctl --user restart wireplumber.service
systemctl --user restart seuil.service
```

To roll back only the 600 ms debounce in the executable, restore `~/.local/bin/seuil.pre-media-hold-20261211` and restart `seuil.service`. Reverting the LE bond needs its own procedure because BlueZ stored LE and Classic bonds under the same identity.

For upstream, the `pactl` locale fix, `Idle` stabilization, and authenticated CoC readiness should be presented separately. `seuil doctor` could also guide users through LE bonding when Classic pairing exists and advertisements arrive from an unresolved RPA. A contribution report should use sanitized evidence and include the S24 One UI version and corresponding `logcat` when available. [Contribution guide](../CONTRIBUTING.md)
