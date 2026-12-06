# Amazon Echo 5 Intercom

Turn two Amazon Echo Dot (5th generation) devices into a simple, local, two-way voice intercom with Home Assistant and [echo-dot-assist (hassmic)](https://github.com/Gamer92000/echo-dot-assist).

**Say “Alexa” on either Echo. Wait for the connection chime, then talk.** No room name, second command, speech recognition result, or cloud conversation agent is needed to initiate the call.

## Status

The listening-state automation in this repository is based on a configuration successfully tested by the project owner on two physical Echo Dot 5 devices. The owner reported consistently working call initiation on December 6, 2026. Voice hang-up remains less consistent and may take several attempts. No formal reliability benchmark has been performed.

The firmware observed during troubleshooting was hassmic `2026.11.26.214508` (Echo Dot 5, cannoli; ESPHome protocol version shown as 2025.5.0). This is an observed baseline, not a minimum-version guarantee.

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

## Prerequisites

- Two compatible Echo Dot 5 devices already running hassmic in ESPHome mode. Follow the [upstream installation instructions](https://github.com/Gamer92000/echo-dot-assist#readme); this repository does not contain modified firmware.
- Both Echos connected to Home Assistant and assigned to working Assist pipelines.
- Both in the same hassmic Echo network (check their Echos settings page); Drop In enabled, microphones unmuted, Do Not Disturb off.
- Home Assistant supporting the modern automation YAML syntax (2024.10 or later; actual minimum not separately tested).
- Firmware containing the November 22, 2026 Drop In session fixes, or a later compatible version.

## Install

1. In Home Assistant, open **Settings → Devices & services → ESPHome**. Open each Echo device. Confirm that each exposes a Drop In sensor and an Assist satellite.
2. On each Echo's local settings page (the **Visit** button on its Home Assistant device page), configure Drop In to answer automatically. See [settings](docs/settings.md).
3. Find the actual entity IDs in **Developer tools → States** and the ESPHome Drop In action names in **Developer tools → Actions**. Confirm that the action from each Echo can call the other by its original node name. End the test call.
4. Copy [automations/echo_intercom.yaml](automations/echo_intercom.yaml). Replace every `aaaaaa` and `bbbbbb` with your own respective node suffixes. If you have renamed entities, also replace all sensor IDs with their actual entity IDs. Verify the action and target names independently: entity renames do not necessarily rename ESPHome actions or node names.
5. Under **Settings → Automations & scenes**, create an automation and choose **Edit in YAML**. Paste the adapted YAML and save it. Disable any earlier sentence-triggered or wildcard Drop In automation for these devices.
6. With both Drop In sensors idle, say only “Alexa” near one Echo. Wait for the call chime. Confirm both sensors become `connected`, speak in both directions, and end the call. Repeat from the opposite Echo.

The template triggers automatically discover the Assist satellite associated with each Drop In sensor; this assumes one relevant satellite per Echo. Do not copy the example identifiers unchanged.

## Usage

| Action | How |
| --- | --- |
| Connect | Say “Alexa” near either idle Echo |
| Talk | Wait for the connection chime, then speak normally |
| Disconnect by voice | Say “Alexa, stop” or “Alexa, ophangen” (Dutch); “hang up” is also supported by hassmic |
| Disconnect physically | Press the action button on either connected Echo |
| Disconnect in Home Assistant | Press **End Drop In** on either Echo device |

For voice hang-up, ask the other person to stop talking briefly, then say the wake word followed immediately by “stop”. The physical button or Home Assistant's End Drop In button is the fallback if voice commands are ignored.

## Limitations

- Speech recognition is removed from the **call initiation decision**, not disabled in the Echo or Home Assistant. The normal Assist pipeline can still briefly run and process speech. Muting assistant responses only suppresses playback.
- Any transition into `listening` on these two satellites can start a call, including an action-button press while idle or an unintended wake. Use this only in a household where everyone understands that a wake can open a live room microphone. The call chime should remain audible.
- Both Drop In sensors must report idle. The automation deliberately does not hang up a real conversation or force-clear an apparently stale call. If necessary use End Drop In on both Echos and check that they return to idle.
- One retry is attempted only when both sensors are still idle after the five-second wait. A pending call is left alone. There is no permanent retry loop.
- Voice hang-up is an open improvement; see [troubleshooting and findings](docs/troubleshooting.md).
- This is a dedicated two-device setup, not a general-purpose Alexa replacement or alarm system.

## Further reading

- [Configuration and settings](docs/settings.md)
- [Troubleshooting, diagnostic findings and next steps](docs/troubleshooting.md)
- [Upstream hassmic guide](https://github.com/Gamer92000/echo-dot-assist/blob/main/docs/GUIDE.md)
- [Upstream Drop In blueprint](https://github.com/Gamer92000/echo-dot-assist/blob/main/blueprints/automation/drop_in.yaml)
- [Upstream changelog](https://github.com/Gamer92000/echo-dot-assist/blob/main/CHANGELOG.md)

This is an independent Home Assistant configuration built on the excellent work of the echo-dot-assist project. Amazon and Alexa are trademarks of their respective owners; this project is not affiliated with Amazon.
