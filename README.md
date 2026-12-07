![J9 connector area on the Echo Dot 5 board, with an annotation panel identifying the USB test pads](docs/images/echo-dot-j9-technical.png)

*Hero: “The Seam” is pending the owner's re-shoot — one Echo Dot closed in household light, then the same unit opened to its base side: one framing, one scale, the `FLEX SIDE` orientation, no serials. Until then a borrowed photograph stands in: owner-supplied [OR], its baked-in annotation crediting the teardown photograph to Pallav Aggarwal [C5] and the pin assignments to `canoli-pads-dark.svg` [C4]. Provenance unresolved; illustration, not measurement [U]. It settles the J9 geometry — a 3 × 3 field of gold pads, with ground, D−, and D+ at pads 5, 8, and 7 [C4][OR] — and it does not settle voltage, board revision, UART, or JTAG [U].*

> [!WARNING]
> Do not connect +5 V to any J9 pad [C4]. Pad 6 measured about 12.09 V [C3]; the logic pads appear to be 1.8 V [I]. Keep the stock adapter, and leave the USB +5 V lead disconnected and insulated [C4].

**EDUCATIONAL FIELD GUIDE**

# The Echo Dot (5th generation) at the hardware trust boundary

A smart speaker is a microphone with a power supply and a business model [O1]. The Echo Dot (5th generation) is also a computer: a MediaTek MT8519BAAV, Micron NW942 NAND, a signed boot chain, and nine gold pads under a rubber foot [C4][C5][I]. This is the distance between the object you were sold and the machine it is.

**Status:** experimental · owner-reported · single household · no independent re-test · evidence cut-off 2026-12-06 [OR]

**[Read the guide](redteam-hardware-writeup.md)** · [The board](redteam-hardware-writeup.md#8-board-photographs-with-labelled-test-points) · [What is unknown](redteam-hardware-writeup.md#open-questions-and-unknowns) · [I'm here for the intercom](docs/intercom.md)

---

## Why this exists

Two Echo Dots in one home [C9][OR]. Say the wake word on either, wait for the chime, and talk: the receiving room goes live with no accept prompt [C9][OR]. That is the intercom this project started with, and it is a trust boundary in miniature [C9][OR]. The full setup survives as the [original Home Assistant intercom guide](docs/intercom.md); the rest of this page is the field guide it led to.

> [!CAUTION]
> A wake word opens a live microphone. Drop In answers automatically, so the receiving room is live as soon as a call connects — no accept prompt [C9][OR]. Use this only where everyone in both rooms understands that.

## The chain

Four stages, one direction: **acquire → bypass → flash → recover** [C4][OR]. Every stage after the first assumes physical access: the case open, ground, D−, and D+ soldered to J9, and the unit in hand [C4][OR]. The bypass is not a remote vulnerability [C4][I]; the absent USB connector raises the skill floor, not the threat model [C4].

| Stage | What it turns on | Gate | Where |
| --- | --- | --- | --- |
| **1 Acquire** | A hash-pinned OTA, build 8349, and a complete image set [C4][OR] | Every hash matches before anything is written [C4][OR] | §3.1, §4 |
| **2 Bypass** | A FIT whose stock signature still verifies while patched code executes; RSA is intact, an unsigned hint defeats the check [O6][C4] | The signature verifies offline over the patched node [C4][O6] | §3.2, §5–6 |
| **3 Flash** | Slot B recovery, then slot A system/boot/U-Boot, each write read back [OR][C4] | Readback matches, every time [OR][C4] | §3.3, §12 |
| **4 Recover** | The preloader while it enumerates; slot A from a verified backup [C4][OR] | The device cold-boots twice [OR] | §3.4, §13 |

The bound: U-Boot before 2026.04, documented on two units on build 8349 [O6][C4][OR]. A fixed bootloader closes the path, and anti-rollback is a one-way ratchet, so the bypass gives persistence, not downgrade [O6][OR]. Recovery is not a factory restore: an unrestored backup is a hypothesis, and JTAG is unknown [C4][OR][U].

## Read by intent

Five doors into one canonical document. The numbering runs §8 → §11: §9–10 are absent, and nothing has been renumbered — a deliberate gap, a numbering fact, not a missing file.

| Door | Sections | What it answers |
| --- | --- | --- |
| [I. Frame and trust boundaries](redteam-hardware-writeup.md#1-educational-red-team-framing) | §1–2 | The object, the permission to open it, the trust-boundary table, and the five labels that govern every claim. |
| [II. Acquisition](redteam-hardware-writeup.md#4-firmware-acquisition) | §3.1, §4 | The hash-pinned image, build 8349, provenance, and what a hash does not prove. |
| [III. Bypass and flash](redteam-hardware-writeup.md#5-signing-and-verification-bypass) | §3.2–3.3, §5–8, §11–12 | The FIT hint, the signature that still verifies, the board and its nine pads, the first write, and the error that stops being cheap. |
| [IV. Recovery](redteam-hardware-writeup.md#13-recovery-procedure) | §3.4, §13 | Preloader, slot B, the decision tree; recoverable while it enumerates, and not a factory restore. |
| [V. Open questions and reproducibility](redteam-hardware-writeup.md#open-questions-and-unknowns) | §14–17, open questions, [reproducibility](redteam-hardware-writeup.md#reproducibility-notes) | Twenty printed unknowns, the validation checklist, the second-reviewer set, and the sources. |

## Evidence, up front

Claims on this page carry their write-up labels where present, and each numbered label resolves in the [source register](redteam-hardware-writeup.md#151-source-register): **[O#]** official · **[C#]** community-sourced · **[OR]** owner-reported · **[I]** inferred · **[U]** unknown or unverified. A label covers the claim it is attached to, and repetition never promotes one. This page introduces no new evidence.

## What is not known

Five unknowns travel with the whole chain, printed rather than hidden:

- **UART.** A community claim for pads 1/2, with no console capture; 1.8 V logic is inferred [C3][I][U].
- **Cross-revision reproduction.** Two units on one pinned build; other board revisions are untested [C4][OR][U].
- **Stock restore after the eFuse.** Anti-rollback is one-way, and the backup is narrower than “factory” [OR][U].
- **Preloader authentication.** The route works; whether the preloader verifies an uploaded loader is not established [C4][U].
- **JTAG.** No documented header, IDCODE, or procedure [U].

The full set is [twenty questions with their resolving evidence](redteam-hardware-writeup.md#open-questions-and-unknowns).

A successful flash does not make the device yours. The microphone is still in the house, the room still opens without an accept prompt, and the wake-word engine is still someone else's [C9][OR]. What you have at the end is a map with blank spaces — and that is the only kind of map that is honest [I].

It is the beginning of knowing what to trust.

---

**Colophon.** The hero is a placeholder: the borrowed J9 photograph is owner-supplied [OR], its annotation credits Pallav Aggarwal's teardown [C5] and `canoli-pads-dark.svg` [C4], and its provenance remains unresolved until the owner re-shoots it [U]. The shot list is one provided and eleven outstanding [OR] ([§8.5](redteam-hardware-writeup.md#85-photographs-provided-and-outstanding)).

**No firmware link. No vendor manual. No independent re-test.** This page offers none of the three: no public service manual was found [O5][U], and the document's citation and image rules are stated at [§15.5](redteam-hardware-writeup.md#155-what-a-citation-is-not) and [§16](redteam-hardware-writeup.md#16-custom-firmware-url-restriction). The source-label discipline is the five labels above; the limits are printed at [§2.7](redteam-hardware-writeup.md#27-the-honest-limits-of-this-document) and in the twenty open questions [OR][U]. An independent educational project, not affiliated with or supported by Amazon [C9]. The publication's own [hardware retrospective](docs/hardware-retrospective.md) records what it deliberately does not contain [C9].

Evidence cut-off 2026-12-06T21:50Z [OR]. Landing written 2026-12-07.

Canonical repository: [`echo-dot-5-hardware-field-guide`](https://github.com/DreamMakers2/echo-dot-5-hardware-field-guide).
