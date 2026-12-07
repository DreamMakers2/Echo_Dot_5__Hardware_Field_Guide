# Unofficial Amazon Echo Dot (5th gen) intercom

*This is the original Home Assistant intercom guide, moved from the repository front page on 2026-12-07; the setup content is unchanged.*

Turn two Amazon Echo Dot (5th generation) devices into a simple, Home-Assistant-based, two-way voice intercom with Home Assistant and [echo-dot-assist (hassmic)](https://github.com/Gamer92000/echo-dot-assist).

**Say “Alexa” on either Echo. Wait for the connection chime, then talk.** No room name, second command, speech recognition result, or cloud conversation agent is needed to initiate the call.

An unintended wake or button press can open a live microphone in that room, and because Drop In answers automatically, the receiving room is live as soon as a call connects with no accept prompt. Use this only where everyone in both rooms understands that.

## How it works

```mermaid
flowchart TD
    A["Say Alexa"] --> B["Echo recognises wake word"]
    B --> C["Wake-word arbitration selects Echo"]
    C --> D["Assist satellite: listening"]
    D --> E{"Both Drop In sensors idle?"}
    E -->|Yes| F["ESPHome drop_in action to other Echo"]
    E -->|No| G["Leave existing call alone"]
    F --> H{"Both connected?"}
    H -->|Yes| I["Two-way audio"]
    H -->|No, both still idle| J["Retry once"]
    H -->|No, non-idle| K["Leave pending call alone"]
```

The important change is triggering on the satellite's **listening** state rather than a conversation sentence. A bare wake word normally leaves no command for the speech-to-text pipeline, so even a wildcard sentence trigger cannot reliably start a call.

## Status: EXPERIMENTAL (single-household, owner-reported)

**This project is experimental.** It is a single-household configuration based on owner-reported evidence, with no formal reliability benchmark. It is not affiliated with or supported by Amazon. Running hassmic/ESPHome on an Echo Dot is an unofficial path that Amazon does not document or support (see the [hardware retrospective](hardware-retrospective.md)). Expect rough edges, especially with voice hang-up. This guide does not claim that all audio stays off Amazon's services; the wake-word engine and the unofficial firmware path are outside any such claim.

The owner reported the findings below on December 6, 2026. They are reports from use in one home, not new tests performed for this publication; no independent re-testing was done.

The firmware observed during troubleshooting was hassmic `2026.11.26.214508` (Echo Dot 5, cannoli; ESPHome version shown as 2025.5.0, as reported by the device page). This is an observed baseline, not a minimum-version guarantee.

## Reported findings (owner-reported, December 6, 2026)

- Both Echo Dot 5 devices connected, with Drop In working.
- Call initiation worked using only the wake word (no spoken command).
- Wake-word recognition was generally reliable.
- Some “Alexa, stop” requests took multiple attempts (two to four).

These are owner reports. They are **not** results of new tests performed for this publication, and no independent re-testing was done.

## Prerequisites (prepared devices only)

This guide assumes both Echos are **already prepared**. It contains no preparation steps; use the [upstream installation guide](https://github.com/Gamer92000/echo-dot-assist) only. Upstream currently lists the Echo Dot 5 (`cannoli`) as **manual install only** and notes it has not been run on a Dot in that shape; follow that guide at your own risk.

- Both Echo Dot 5 devices are already running hassmic in ESPHome mode and are connected to Home Assistant.
- Each Echo is assigned to a working Assist pipeline (the built-in conversation agent is sufficient).
- Both Echos are in the same hassmic Echo network, with Drop In enabled and set to answer automatically. There is no accept button on the receiving Echo, so everyone in both rooms must understand that the room is live once a call connects.
- Microphones are on and Do Not Disturb is off on both Echos.
- Home Assistant is 2024.10 or later (for modern automation YAML syntax; the actual minimum was not separately tested).
- Firmware is recommended to contain the November 22, 2026 Drop In session fixes, or a later compatible version. This is a recommendation from the upstream changelog, not a tested minimum; check the installed hassmic build on the device's **Visit** page and compare it with that date.

## Setup

1. In Home Assistant, open **Settings → Devices & services → ESPHome** and open each Echo. Confirm it exposes a Drop In sensor and an Assist satellite. On each Echo's local settings page (the **Visit** button), confirm Drop In answers automatically; see [settings](settings.md).
2. Find the real entity IDs in **Developer tools → States**: they follow `sensor.echo_dot_5_<node>_drop_in`, with `aaaaaa` and `bbbbbb` as the placeholders used here. In **Developer tools → Actions**, confirm the matching actions `esphome.echo_dot_5_<node>_drop_in` (`esphome.echo_dot_5_aaaaaa_drop_in`, `esphome.echo_dot_5_bbbbbb_drop_in`); their call targets are the node names `echo-dot-5-<node>` (`echo-dot-5-aaaaaa`, `echo-dot-5-bbbbbb`). When Echo `aaaaaa` triggers, it calls `esphome.echo_dot_5_aaaaaa_drop_in` with target `echo-dot-5-bbbbbb`; `bbbbbb` does the reverse.
3. Copy [automations/echo_intercom.yaml](../automations/echo_intercom.yaml) and replace every `aaaaaa` and `bbbbbb` with your own node suffixes. Keep entity IDs, action names and node-name targets consistent: renaming entities does not rename ESPHome actions or node names. The example YAML's `description` line is legacy wording; the Home-Assistant-based framing and the audio-path caveat above govern.
4. Under **Settings → Automations & scenes**, create an automation, choose **Edit in YAML**, paste the adapted YAML and save. Disable any earlier sentence-triggered or wildcard Drop In automation, especially any global `{anything}` wildcard: it can intercept requests from other Assist devices, not only these two.

The automation uses two template triggers, one per Echo, and fires when that Echo's associated Assist satellite enters `listening`. Its condition requires both Drop In sensors to be `idle`; it calls the triggering Echo's Drop In action with the other Echo's node name as the target, waits up to 5 seconds for both sensors to report `connected`, and retries once only if both are still `idle`. Mode is `single` with `max_exceeded: silent`, so a second request while the automation runs is ignored rather than queued.

The example YAML sets `continue_on_error: true`, so a failing Drop In action does not stop the run; check the trace and the Drop In sensor states if nothing happens.

The template triggers discover the Assist satellite associated with each Drop In sensor, assuming one relevant satellite per Echo; if a device exposes more than one `assist_satellite` entity, replace `first` with a selector for the correct entity ID, or the trigger may watch the wrong satellite. Do not copy the example identifiers unchanged. Do not use an automation's manual **Run** action to reproduce a template-triggered run: it will lack the real trigger ID.

## Checks

With both Drop In sensors `idle`, verify:

- [ ] Both directions connect when only “Alexa” is spoken, testing from each Echo in turn.
- [ ] The connection chime is audible in both rooms.
- [ ] Two-way audio works after connection.
- [ ] Both Drop In sensors report `connected` during the call, then `idle` after hang-up.
- [ ] Hang-up works by voice (may need several attempts; test with the far end quiet), by the physical action button, and by **End Drop In**.

This is the minimum check. See the [regression checklist](troubleshooting.md#regression-checklist) in the troubleshooting notes for the full list.

## Usage

| Action | How |
| --- | --- |
| Connect | Say “Alexa” near either idle Echo |
| Talk | Wait for the connection chime, then speak normally |
| Disconnect by voice | Say “Alexa, stop”. Voice hang-up is the least reliable path; the physical button or **End Drop In** is the fallback |
| Disconnect physically | Press the action button on either connected Echo |
| Disconnect in Home Assistant | Press **End Drop In** on either Echo device |

For voice hang-up, ask the other person to stop talking briefly, then say the wake word followed immediately by “stop”. The far-end wake guard can ignore commands while the other side is talking, which is why the pause helps. The physical button or Home Assistant's End Drop In button is the fallback if voice commands are ignored.

## Limitations

- Any transition into `listening` on these two satellites can start a call, including an action-button press while idle or an unintended wake. Use this only in a household where everyone understands that a wake can open a live room microphone. Because Drop In answers automatically, the other room is live as soon as a call connects and has no accept prompt; everyone in both rooms must understand this. Keep the call chime audible.
- Do Not Disturb or muted microphones prevent Drop In, and the automation does not override them. Check both Echos if a call does not start.
- Speech recognition is removed from the **call initiation decision**, not disabled in the Echo or Home Assistant. The normal Assist pipeline can still briefly run and process speech; muting assistant responses only suppresses playback.
- Both Drop In sensors must report `idle`. The automation deliberately does not hang up a real conversation or force-clear an apparently stale call. If the sensors do not return to `idle` after a call, treat the call as possibly still open: press **End Drop In** on both Echos and verify both are `idle`; if either stays non-idle, restart the affected Echo.
- One retry is attempted only when both sensors are still `idle` after the five-second wait. A pending call is left alone; there is no permanent retry loop.
- Voice hang-up is an open improvement; see [troubleshooting and findings](troubleshooting.md).
- This configuration is experimental, based on one household and owner reports, and has no formal reliability benchmark.
- This is a dedicated two-device setup, not a general-purpose Alexa replacement or alarm system.

## Further reading

- [Configuration and settings](settings.md)
- [Troubleshooting, diagnostic findings and next steps](troubleshooting.md)
- [Hardware retrospective and observed behavior](hardware-retrospective.md)
- [Upstream hassmic guide](https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/GUIDE.md)
- [Upstream Drop In blueprint](https://github.com/Gamer92000/echo-dot-assist/blob/main/blueprints/automation/drop_in.yaml)
- [Upstream changelog](https://github.com/Gamer92000/echo-dot-assist/blob/main/CHANGELOG.md)

This is an independent Home Assistant configuration built on the excellent work of the echo-dot-assist project. Amazon and Alexa are trademarks of their respective owners; this project is not affiliated with or supported by Amazon.

---

[Back to the hardware field guide](../README.md)
