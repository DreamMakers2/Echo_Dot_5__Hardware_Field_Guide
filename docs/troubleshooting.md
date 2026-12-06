# Troubleshooting and development notes

## Why the first automations failed

The owner's development notes describe three approaches tried during development:

| Approach | Result |
| --- | --- |
| Exact conversation sentences: `drop in`, `intercom` | Speech recognition errors sometimes fell through to normal Home Assistant device lookup. |
| Catch-all sentence `{anything}`, clear both calls, retry | Still depends on a nonempty transcript; a bare wake word frequently produced no sentence. Unconditional hang-up adds unnecessary call-state races. |
| Assist satellite enters `listening` | Owner reported that call initiation worked with only the wake word. This is the retained approach. |

The initial automation also used single mode and waited several seconds for a call result; repeated requests while it ran could be ignored. The final implementation keeps single mode deliberately to avoid competing simultaneous call attempts, with a five-second connection wait and one bounded retry if both Echos remain idle.

The November 29, 2026 boot log showed several successive wake attempts that won arbitration but ended with no speech. (Two boot logs are quoted in these notes: this November 29 log, and the earlier November 28 log used for the hang-up and Pryon-warning excerpts below.) An anonymized, shortened example (timestamps and sample counters omitted):

```text
wake: ALEXA type=2
arbitration: this Echo answers
state: idle -> listening
state: listening -> thinking
pipeline: nothing said
state: thinking -> idle
```

The same log contained successful Drop In calls. Therefore the evidence separated wake-word recognition and Home-Assistant-based calling from the unreliable sentence-dependent initiation path. The solution was to move the automation trigger before speech-to-text.

These development notes and the reports below come from the owner; no new tests were run for this publication.

## Diagnose by layer

| What you observe | What to check |
| --- | --- |
| No wake detection or listening state | Microphones, wake-word engine/model, network connection, Assist pipeline, arbitration. |
| `wake: ALEXA` but another Echo wins | Arbitration network and which Echo actually heard the wake word. |
| Satellite enters listening but no call starts | Automation enabled, traces, actual entity IDs, associated satellite, both Drop In sensors idle. |
| `pipeline: nothing said` | Expected with the wake word alone; no longer blocks initiation. |
| `drop in: calling` | Automation reached the firmware; check receiving Echo. |
| `drop in: connected` | Call established; both sensors should report connected. |
| `not_found` | Wrong node name or Echos not in the same Echo network. |
| `busy_here` / `busy` | Existing session or competing call; check both endpoints. |
| `no_answer` | Receiver offline/unreachable, or no response to the invitation. |
| `do_not_disturb`, `microphones_off`, `drop_in_off` | Receiver settings. |
| `microphones_off_here` | Originating Echo muted. |

Other upstream result types include `ringing`, `declined`, `not_answered`, `cancelled` and `failed`. The current automation intentionally uses the sensors rather than depending on these result events.

The result strings in this table and paragraph are as observed on the retained firmware and in upstream source at the revision checked (upstream `main`, `5b80042`, December 6, 2026); they are not independently re-derived for this publication, so confirm a name against your own device state before relying on it.

To inspect the state of each device, open Home Assistant's device page or Developer tools → States. Check that the actual `assist_satellite.*` entity transitions to `listening` and that the Drop In entity is `idle` before calling. If it does, inspect the automation trace and test the ESPHome action manually. Do not rely on an automation's manual Run actions button to reproduce a template-triggered execution: it will lack the real trigger ID.

## Stale sessions

Upstream's [November 22, 2026 changelog](https://github.com/Gamer92000/echo-dot-assist/blob/main/CHANGELOG.md) documents a fix for a lost call-end notification that could leave an Echo unable to make or receive calls until restart. The observed November 26 firmware was newer than that fix. Updating is appropriate for older firmware, but the fix alone was not sufficient to make sentence-dependent initiation reliable.

Current upstream [dropin.c](https://github.com/Gamer92000/echo-dot-assist/blob/main/src/hassmic/dropin.c) implements a four-second unanswered-invitation timeout, a thirty-second ringing period, and a five-second live-audio-loss timeout. These are firmware defaults, separate from the automation's five-second wait.

If the sensors remain non-idle after a call should have ended, treat the call as possibly still open: the microphone may remain part of a live session. Use the End Drop In button on both Echos and check that both report idle. If this fails, inspect the logs and restart the affected Echo. The retained automation does not silently terminate live calls, or claim to repair a firmware deadlock.

## Open issue: voice hang-up

The owner reports that call initiation worked using only the wake word, but “Alexa, stop” sometimes needs two to four attempts.

The earlier November 28, 2026 boot log gives a concrete clue. In one connected session, it recorded both keywords being recognized and then ignored (anonymized and shortened):

```text
wake: ALEXA while the other side of the Drop In talks (-23.6 dBFS here), ignored
wake: STOP while the other side of the Drop In talks (-47.7 dBFS here), ignored
drop in: ended ... (action button)
drop in: idle
```

In these log lines, dBFS is a relative audio level (more negative is quieter). This is consistent with the upstream wake-word guard in [main.c](https://github.com/Gamer92000/echo-dot-assist/blob/main/src/hassmic/main.c): it suppresses wake events during far-end speech so the other room cannot accidentally wake this Echo through the speaker. It explains at least one recorded failure, not necessarily every failed stop command.

Recommended immediate workaround: ask the other person to pause, say “Alexa, stop” without a long gap, or press the action button. Home Assistant's End Drop In button is another fallback.

Future investigation:

- Capture fresh logs from both devices during failed and successful hang-ups, including whether the far end is quiet.
- Separate a missed keyword from a detected-but-ignored keyword and a failure to release the call.
- Investigate whether a narrowly scoped upstream improvement could make local stop recognition more reliable while preserving protection against the other room's speech.
- Test both directions, near and far microphone distances, simultaneous speech, and repeated connect/disconnect cycles before changing the working initiation automation.

Do not simply disable the far-end guard without testing: audio from one room could be interpreted as a command by the other Echo.

## Separate Pryon decoder warning

The supplied November 28 boot log contained 647 lines reporting a defensive restart of the Pryon wake decoder (the wake-word engine) in a short burst. The warning reported too many detection events in a short period (11 accepted, one near miss). This is a separate observed firmware-level symptom; no causal link to the current hang-up failures has been established. If it recurs, capture a fresh sanitized log and firmware version for upstream troubleshooting.

## Regression checklist

- [ ] Both directions connect when only “Alexa” is spoken.
- [ ] A second wake during an active call does not initiate a competing call.
- [ ] The connection chime is audible in both rooms.
- [ ] Two-way audio works.
- [ ] Voice hang-up works with the far end quiet.
- [ ] Physical action button and End Drop In work.
- [ ] Both sensors return to idle after each call.
- [ ] Repeated reconnects do not leave a stale session.
- [ ] No unintended home-control actions occur.

Raw boot logs, screenshots, hardware suffixes, MAC addresses, LAN addresses and private room details have intentionally been excluded from this repository. Only relevant diagnostic excerpts and configuration settings are retained. The final successful settings export was not supplied, so recommended settings are distinguished from the earlier observed configuration.
