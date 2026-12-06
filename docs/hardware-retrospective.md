# Hardware retrospective: Echo Dot (5th generation) intercom pair

## 1. Scope and non-operational statement

This file is a retrospective record of what is *known and observed* about the hardware used by this
project, written from the documentation already kept in this repository. It is a report, not a guide.
The configuration it describes is experimental and single-household (see the README Status), and this
file makes no reliability claim.

It is **not** an installation, configuration, recovery, or modification document. It deliberately
contains:

- no installation, rooting, firmware-flash, or preparation procedures;
- no pinout, wiring, connector, board-layout, or disassembly information;
- no hardware diagrams, and none were produced or verified for this file.

Readers must not infer any such procedure, pinout, wiring layout, or diagram from this file. This
repository supports **only already-prepared devices**; it contains no preparation steps. If a reader
needs preparation information, this file is the wrong source and offers none.

Everything below is attributed to the source that supports it. Where the checkout is silent,
this file is silent too.

## 2. Device identity

| Attribute | Value | Basis |
| --- | --- | --- |
| Device class | Amazon Echo Dot (5th Generation) | `README.md` (title and status); the project's manufacturer-documentation review (internal evidence pack not published in this repository) |
| Project codename | `cannoli` | `README.md` (status paragraph); used here as in the checkout |
| Observed firmware baseline | hassmic `2026.11.26.214508` | `README.md` (status), `docs/settings.md` (observed configuration) |
| ESPHome version shown | `2025.5.0` | `README.md` (status paragraph) |
| Device count in the described setup | Two Echo Dot (5th generation) devices | `README.md` |

The firmware string is an **observed baseline**, not a minimum-version guarantee. No serial, MAC,
network, account, or revision identifier appears in this retrospective, and none is needed to read it.

## 3. Firmware path status

The project's manufacturer-documentation review (internal evidence pack not published in this
repository) reached this conclusion, quoted in substance:

> Official manufacturer documentation does not establish a supported firmware path for this exact
> device and revision. The only officially supported firmware path documented for the Echo Dot
> (5th Gen, 2022 release) is Amazon's own firmware, which Amazon states it delivers automatically
> while the device is connected to the internet. Amazon documents no support for hassmic or ESPHome
> on this device, and the hassmic build is not an Amazon release.

That conclusion is reproduced here, not re-derived: no new manufacturer research was done for this
retrospective. It does not assert that Amazon says "custom firmware is forbidden"; it records that no
official supported path for third-party firmware was found, and that the cited Amazon terms restrict
use of Amazon software and circumvention of service protections. The upstream project likewise
describes itself as not affiliated with or endorsed by Amazon (per the evidence file).

Consequences for this repository: the intercom automation documented here assumes devices that are
already prepared and already running hassmic. This repository contains no flashing, preparation, or
recovery content, and this retrospective adds none.

## 4. Documented history

Documentation history of this checkout, oldest first, commit titles only:

1. `Initialize Echo Dot 5 intercom documentation`
2. `Add hardware-tested listening-state intercom automation` (a commit title, not a test claim)
3. `Document Echo settings and optional sound detection`
4. `Record diagnosis, stale session handling and open voice hang-up issue`

This is the history of the *documentation*, not a record of hardware modification. The commits do not
establish what was done to any device, in what order, or by what method; they record the order in
which the project's written material was added or revised.

## 5. Observed hardware behavior

Each item is an observation recorded in the checkout, with its source. No observation is added beyond
these files, and no new measurements were taken for this publication.

- **Wake-word detection and wake-word arbitration were observed selecting the Echo that heard the wake
  word.** A November 29, 2026 boot-log excerpt shows successive wake attempts that "won arbitration"
  and the same Echo proceeding to its listening state (`docs/troubleshooting.md`). The retained
  automation relies on this behavior (`README.md`).
- **A bare wake word leads to `listening` without a spoken command.** The same excerpt shows
  `idle -> listening` after the wake word; the bare wake word frequently produced no transcript at
  all, which is why the automation triggers on the listening state rather than on a sentence
  (`README.md`, `docs/troubleshooting.md`).
- **The pipeline can report `nothing said`.** After `listening -> thinking`, the pipeline reported
  `nothing said` (`docs/troubleshooting.md`, both the excerpt and the diagnose-by-layer table).
- **Successful Drop In calls were recorded.** The same boot log "contained successful Drop In calls"
  (`docs/troubleshooting.md`); connection is described as a two-way audio session between the two
  devices (`README.md`).
- **Wake events are suppressed during far-end speech in a connected session.** In one connected
  session, both the wake word and the stop keyword were recognized and then ignored while the other
  side of the Drop In was speaking, after which the call was ended with the action button
  (`docs/troubleshooting.md`). This is consistent with the upstream far-end guard described there.
- **A 647-line burst of defensive Pryon wake-decoder (the wake-word engine) restarts appears in the
  earlier November 28, 2026 boot log.** The lines report a defensive restart after too many detection
  events in a short period. No causal link to the hang-up failures has been established
  (`docs/troubleshooting.md`, "Separate Pryon decoder warning").

## 6. Owner-reported findings

The following are **owner reports, not tests performed for this publication**. They are labeled as
reported and should be read with that weight.

- On **December 6, 2026**, the owner reported that call initiation worked using only the wake word,
  that both devices connected with Drop In working, and that wake-word recognition was generally
  reliable on two Echo Dot 5 devices (`README.md`, "Reported findings (owner-reported, December 6,
  2026)"; `docs/troubleshooting.md`).
- The owner also reported that **stop requests sometimes took multiple attempts, two to four**,
  while call initiation worked with only the wake word (`README.md`, "Reported findings
  (owner-reported, December 6, 2026)"; `docs/troubleshooting.md`, "Open issue: voice hang-up").

No new tests were performed for this publication. No claim of measured reliability, success rate, or
repeatability is made on the basis of these reports.

## 7. Retrospective assessment and open questions

*Voice hang-up reliability.* The recorded failure mode is a command that is heard but not acted on:
the far-end speech guard suppresses wake events while the other room is talking. That explains at
least one recorded failure but not necessarily every failed stop command
(`docs/troubleshooting.md`). Whether failures are dominated by missed keywords, detected-but-ignored
keywords, or a call that fails to release is unresolved; the documented next step is to separate
those cases with fresh sanitized logs from both devices.

*Stale sessions.* The upstream changelog of November 22, 2026 documents a fix for a lost call-end
notification that could leave an Echo unable to place or receive calls until restart. The observed
November 26 firmware was newer than that fix, so the fix alone did not make sentence-dependent
initiation reliable (`docs/troubleshooting.md`). Upstream firmware defaults for unanswered, ringing,
and live-audio-loss timeouts are distinct from this automation's own five-second wait. What the
retained automation does *not* do is documented explicitly: it does not silently end a live call or
claim to repair a firmware deadlock.

*Pryon decoder restarts.* The 647-line burst is a separate firmware-level symptom with no established
causal link to the hang-up failures. It is recorded as an observation awaiting recurrence data, not
as a diagnosis (`docs/troubleshooting.md`).

Open questions for future evidence, all already named in the checkout: separate missed from ignored
commands; test both directions, near and far microphone distances, simultaneous speech, and repeated
connect/disconnect cycles; and confirm that any local recognition change preserves the protection
against the other room's speech. No remedy beyond the already documented fallbacks (ask the far end to
pause, say the wake word followed immediately by "stop", use the physical action button or Home
Assistant's End Drop In) is proposed here.

## Sanitization note

This file was written from the sanitized checkout documentation only. Raw boot logs, screenshots,
hardware suffixes, MAC and LAN addresses, account and network identifiers, and room details are
intentionally absent. No capture, hardware contact, or new test was performed; evidence gaps are
recorded in the project's internal review notes (not published in this repository).
