> There is a kind of power that lives in the margins of consumer electronics: the power to decide what a user is allowed to know about the object they have bought. A voice assistant may be presented as a piece of tasteful domestic technology, but its true nature is a chain of permissions—firmware, signatures, debug access, recovery. If the only document offered is a cautious note stating that no official support exists, the reader is being kept at arm's length. The silence around pinouts, test points, flashing sequences, and recovery procedures functions as control. It preserves a brand's authority while leaving the customer without a usable map.
>
> A red-team write-up worth reading refuses that control. It treats the device as a machine, with all the consequences that follow. It shows where the board opens, which pads matter, what the serial interface expects, how the boot configuration is selected, how a firmware image is obtained and verified, how a signature check can be bypassed, and what happens when a flash goes wrong. It names its sources and its limits—official, community, inferred, unknown—rather than confusing a forum thread with a factory manual or dressing a community project in vendor language. That discipline is the etiquette of confidence. A guide that can be followed, tested, and challenged respects the customer's intelligence, time, and continuing interest in the object.
>
> This matters because the object carries consequences. A microphone in the home, a stored identifier, a privileged shell, a locked bootloader—these are questions of trust as much as engineering. A good write-up explains them without alarm, and without pretending that opening the case is consequence-free. It warns about private data, about assistant behavior, about the line between local control and cloud dependency. It avoids the temptation of handing over a direct firmware link as if provenance were trivial, because it is not. A stable project reference, a clear chain of custody, a procedure that survives changing downloads—these are the signs of work done for the long term. A device that cannot be understood is never truly owned; one that cannot be repaired is already obsolete before it has failed.

# The Echo Dot (5th generation) at the hardware trust boundary

### An educational red-team field guide to acquisition, signature bypass, flashing, and recovery

**Document control**

| Field | Value |
| --- | --- |
| Deliverable | `redteam-hardware-writeup.md`, workspace root |
| Subject | Amazon Echo Dot (5th generation), 2022 release, model **C2N6L4**, project codename **`cannoli`** |
| Publication transformed | `DreamMakers2/AmazonEcho5-Intercom` at commit `333bfd0adb68ccc8e8f9163ffb85b5ccf0cca0dd`, 2026-12-06T20:02:44+01:00 |
| Local working copy consulted | `17626c7` plus ignored, unpublished hardware notes, tools, logs, and backups |
| Evidence cut-off | 2026-12-06T21:50Z |
| Status | Educational field guide. Not a vendor manual, not a turnkey exploit, not a reliability benchmark. |
| Owner-reported findings | Preserved as owner-reported and experimental, never re-branded as test results. |
| Custom firmware | Referenced generically only. No URL, download link, repository link, release link, or image link appears in this document. |
| GitHub changes | None. Written offline; nothing committed, pushed, opened as a pull request, or posted. |

---

## How to read this document

This is a field guide for a reader who has never opened an Echo Dot, never flashed a MediaTek device, and has no reason to trust either a forum post or a manufacturer's silence. It is written to be followed, checked, and argued with — not pasted into a terminal by someone who has skipped the warnings.

Five evidence labels carry the argument. They are not decoration; they are the difference between a fact and a rumour:

| Label | Meaning | Typical example |
| --- | --- | --- |
| **[O#]** | **Official.** The manufacturer, a regulator, an upstream project, or a platform vendor publishes it. The number resolves in the source register, §15.1. | Amazon's statement that Alexa devices update automatically; the FCC filing for model C2N6L4; the NVD record for a U-Boot CVE. |
| **[C#]** | **Community-sourced.** A named public observer, repair guide, forum thread, teardown, or community project reports it. It may be right, partly right, or wrong. | iFixit's screw sizes; a forum user's J9 voltage measurements; a community device note's boot-chain table. |
| **[OR]** | **Owner-reported.** The publication's own account of its two devices, or the owner's unpublished local notes. First-hand, not independently replicated, and not a test performed for this publication. | The December 6 intercom findings; the local install transcript; the partition hashes in the owner's backup metadata. |
| **[I]** | **Inferred.** This write-up draws a conclusion from cited facts. The premises are stated so a reader can attack the inference. | That a measured 1.79 V pad is likely 1.8 V logic; that the board stack is CPU PCB above switch PCB. |
| **[U]** | **Unknown or unverified.** The evidence is absent, contradictory, or too weak. This is a finding, not a failure of the document. | The UART baud rate; whether JTAG is enabled; whether the preloader authenticates an uploaded image; the full stock-restore path. |

For quick scanning, a coarser chip set appears at the head of the longer sections: 〔official〕 manufacturer, regulator, upstream, or platform vendor; 〔community〕 named public observer, teardown, repair guide, forum, or community project; 〔owner〕 these two devices or the owner's unpublished notes; 〔inferred〕 this write-up's conclusion; 〔unknown〕 absent, contradictory, or too weak. The chips orient a reader; the numbered labels do the citing. Every chip's claim carries a numbered label somewhere in its section, and a chip never upgrades a source.

Three conventions follow. **A tag covers the claim it is attached to:** in a table, the status column carries the label; in prose, the tag ends the sentence or paragraph, and a paragraph mixing an official fact with an inference shows both. **"Owner-reported" is a ceiling, not a promotion:** repeating a statement in a guide, a commit title, or a forum thread does not make it a tested result. **"Unknown" is written down:** a guide that hides its unknowns is not a guide; it is a sales brochure with a command line.

> [!WARNING]
> **Safety and authorization, up front.** Work only on hardware you own or have written permission to test. Opening the case, soldering to test pads, and flashing unsigned images will void warranties, may violate the platform's terms of use, and can destroy the device. The Echo Dot runs from a mains-derived adapter; a community measurement put one pad at approximately 12 V, and the logic pads appear to be low-voltage. Do not connect a 5 V USB supply to the data pads. Do not connect any supply to an unknown pad. Do not work on a powered board with a low-impedance meter or a grounded probe. The legal and ethical questions are discussed in §2 and §7; they are not softened here.

**A note on the publication's silence.** The public guide is scoped to readers whose devices are already prepared. Its hardware retrospective says it contains no pinout, wiring, connector, board-layout, disassembly, installation, rooting, flashing, or recovery procedure, and that no hardware diagrams were verified for it. That is an editorial boundary, not a claim that nobody knows how the device is built. The owner's local working copy contains preparation notes, build tooling, transcripts, and backups that were never published; this write-up uses them only where labelled **[OR]**, and public community material only where labelled **[C#]**. It can say more than the publication without pretending the publication tested more.

---

## 1. Educational red-team framing

A smart speaker is a microphone with a power supply and a business model. The Echo Dot (5th generation) is a particularly tidy version of that sentence: a small, fabric-covered puck, a 1.73-inch speaker, a microphone array, a Wi-Fi and Bluetooth radio, a temperature sensor, and a button that electronically disconnects the microphones **[O1][C5]**. It is also a computer: a MediaTek **MT8519BAAV** system-on-chip, Micron **NW942** NAND storage, a boot chain, a signed firmware policy, and a persistent network identity **[C4][C5][I]**. The distance between "a puck that answers questions" and "a general-purpose computer with a microphone" is the distance this document is about.

Evidence mix: 〔official〕 product and terms · 〔community〕 teardown · 〔owner〕 intercom findings · 〔unknown〕 UART/JTAG.

### 1.1 The object, in plain terms

The 5th-generation Echo Dot was released in 2022. Amazon describes the microphone-off button as electronically disconnecting the microphones, lists wake-word technology and streaming indicators among its privacy features, and sells the device as a Wi-Fi and Bluetooth speaker with Alexa **[O1]**. Independent teardown photographs identify the main processor as the MT8519BAAV, the NAND flash as a Micron NW942, and the supplied adapter as a 12 V, 1.25 A, 15 W unit **[C5]**. Community device notes add what a photograph cannot show: an MT7653BSN Wi-Fi/BT radio, a TI TLV320ADC5140 microphone front end on the switch PCB, a Maxim MAX98396 mono amplifier, and a W4970 driving 12 RGB LEDs in the light ring **[C4]**. Those part numbers are orientation, not a schematic. No public Amazon service manual for this device was found, and the FCC filing's schematics and block diagrams are confidential metadata, not public exhibits **[O5][U]**.

The device has no USB connector **[C4]**. A phone can be put into fastboot with a cable; this Echo cannot. Its USB signals come out on a 3 × 3 matrix of gold test pads behind the rubber foot, and the community route requires soldering ground, D−, and D+ to those pads while leaving the adapter's power path alone **[C4]**.

The boot chain is what matters for trust:

| Stage | What it is | What it does | Evidence |
| --- | --- | --- | --- |
| Boot ROM | Code inside the MT8519 that runs first | Loads the next-stage preloader from NAND into internal SRAM | [I] from the standard MediaTek boot flow and the community boot-chain description |
| Preloader | A small vendor stage stored near the bootloader area | Initializes enough hardware to continue; exposes a USB serial interface (`0E8D:2000`) that accepts a download/jump sequence | [C4], corroborated by the owner's local host notes [OR] |
| BL2 / LK | The next-stage bootloader in the `brhgptlk_0..3` raw partitions | Verifies the `uboot` FIT before handing control to U-Boot | [C4] |
| U-Boot | The bootloader in `uboot_a` / `uboot_b` | Reads the kernel FIT from a UBI volume and boots the selected configuration | [C4] |
| Kernel | A signed FIT in `boot_a` / `boot_b` | Starts the Linux kernel and the Android/Fire OS user space | [C4] |
| Fire OS | Amazon's Android-based user space | Runs the assistant, the audio stack, the network services, and the update machinery | [C4][I] |
| Community service | An ESPHome-based satellite service installed on a rooted stock system | Replaces the cloud assistant interaction while keeping the stock kernel, audio mixer, and wake-word engine | [C4], [OR] |

The boundaries between those stages are community findings, not a vendor block diagram. The structural fact is not the part numbers. It is that **each stage is a permission**: the boot ROM decides what the preloader may run, the preloader what the next loader may run, BL2 whether U-Boot is acceptable, U-Boot which kernel configuration is acceptable, and the kernel whether the system partition's integrity policy is enforced. A red-team review asks where that chain can be interrupted, what an interruption costs, and whether the owner can detect or reverse it.

### 1.2 The publication's use case, restated without inflation

The publication being transformed is not a hardware guide. It is a Home Assistant intercom guide for two already-prepared Echo Dot 5 devices running a community ESPHome-based firmware path **[C9]**. Its trick is small and clever: instead of waiting for a spoken command such as "drop in", the automation watches the Echo's Assist satellite entity for the transition into `listening`. A bare wake word produces that transition even when speech-to-text produces nothing. When both Drop In sensors report `idle`, the automation calls the other Echo's Drop In action, waits up to five seconds for both to report `connected`, and retries once if both are still `idle`. It runs in `single` mode and ignores a second request rather than queueing it **[C9]**.

That use case is why the hardware work matters, and it is a trust case study in miniature. The publication is explicit about the consequences:

- **A wake word opens a live microphone.** Any transition into `listening` can start a call, including an unintended wake or an action-button press while idle **[C9][OR]**.
- **Drop In answers automatically.** There is no accept prompt on the receiving Echo, so the receiving room is live as soon as a call connects **[C9][OR]**.
- **The audio path is not fully local.** The publication does not claim all audio stays off Amazon's services; the wake-word engine and unofficial firmware path are outside any such claim **[C9][OR]**.
- **A stale session may leave the microphone live.** If the sensors do not return to `idle`, treat the call as possibly open, press **End Drop In** on both Echos, and restart either that stays non-idle **[C9][OR]**.
- **Voice hang-up is unreliable.** "Alexa, stop" sometimes took two to four attempts; in one recorded session both the wake word and the stop keyword were recognized and ignored while the other side was speaking, consistent with the upstream far-end speech guard **[C9][OR]**.
- **A separate firmware symptom exists.** A 647-line burst of defensive Pryon wake-decoder restarts appeared in an earlier boot log (11 accepted detections, one near miss). No causal link to the hang-up failures is established **[C9][OR]**.

The owner-reported findings, as published on 2026-12-06, are modest and should stay that way: both devices connected with Drop In working; call initiation worked using only the wake word; wake-word recognition was generally reliable; some stop requests took multiple attempts **[C9][OR]**. The publication calls the project experimental, single-household, and not a reliability benchmark; the findings are reports from use in one home, not new tests, and no independent re-testing was done **[C9][OR]**. Two devices in one house are not a population study.

What the intercom adds to the red-team frame is a concrete answer to "why would anyone open this thing?" Not "to run Linux for its own sake," but "to decide, locally, when a microphone opens, where its audio goes, and which service gets to answer." That legitimate owner interest is exactly what a locked boot chain, a signature policy, and an automatic update mechanism are built to mediate.

### 1.3 Trust boundaries

A trust boundary is a place where one component decides whether to believe another. The Echo Dot has more than its appearance suggests. This table is a review model, not a claim that every boundary is equally strong; the status column says what evidence supports the description.

| Trust boundary | Review question | Why it matters | Status |
| --- | --- | --- | --- |
| **Boot ROM → preloader** | What does the chip accept as the first stage, and can outside influence it? | An immutable first stage makes later compromise conditional on a later bug; otherwise the chain has a root-level exception. | [I] review model; preloader USB behavior is [C4]/[OR] |
| **Preloader → BL2/LK** | Does the preloader authenticate the next stage, or only load it? | A loader that accepts an arbitrary image is a maintenance interface with root consequences; one that authenticates is a gate. | [U] whether it authenticates; [C4] says the USB path accepts a D7 upload / D5 jump |
| **BL2/LK → U-Boot** | Is the U-Boot FIT signature checked, and is the check's input trustworthy? | This is the boundary the known FIT flaw attacks; a check that trusts an attacker-controlled hint is a check in name only. | [O6] for the flaw; [C4] for its application here |
| **U-Boot → kernel** | Is the kernel FIT signature checked, and which configuration is selected? | The kernel owns the microphone, network, and storage drivers; a booted kernel is the payload's foundation. | [C4]; [U] independent verification |
| **Kernel → system partition** | Is dm-verity or AVB enforcing the system image? | Disabling verity lets a writable system survive reboots and block updates — persistence. | [OR] local builder notes; [C7] |
| **System → privileged shell** | Is there a uid 0 shell, and what can it reach? | Root is the ability to read the microphone path, network credentials, device identity, and update config. | [OR] local install notes; [C7] |
| **Microphone → assistant service** | Which process opens the microphone, on what event, and where does audio go? | A wake word is an authorization decision by a model; a mis-triggered wake is a live microphone. | [O1] mic-off control; [C9][OR] intercom behavior |
| **Assistant service → cloud** | Which requests leave the device, under whose account, with what identifiers? | Local control is not cloud independence; the publication declines to claim all audio stays local. | [C9][OR]; [U] exact flow for the community path |
| **Update service → device** | Who can replace the firmware, and can the owner refuse? | An automatic update can close an unlock, change a boot policy, or alter assistant behavior. | [O4] automatic updates; [OR] local OTA-autostart notes |
| **Physical case → board** | What does opening the case expose, and what does it destroy? | Clips, adhesive, ribbon cables, and antenna parts are one-time costs; physical access precedes every other boundary. | [C1][C2] repair guides; [C4] pad access |

Two boundaries deserve a second look because they are easy to conflate.

**A signature is not an integrity measurement.** A valid signature says a trusted key signed a byte stream. It does not say the byte stream currently executing is the one that was signed. The U-Boot FIT flaw in §5 is precisely that gap: the signed bytes stay untouched while the executed configuration is replaced. A device can pass a signature check and still run patched code. That is the difference between "verified boot" as a policy and "verified boot" as a feeling.

**Root is not control.** A uid 0 shell on a rooted stock image can change files, read credentials, and disable services. It does not automatically give the owner the wake-word engine, the cloud account, the radio firmware, or the next Amazon update. The community path keeps the stock kernel and Amazon's wake-word engine **[C4]** — a deliberate compatibility choice that makes "rooted" and "de-Amazonized" different claims. The publication is careful about this; this write-up is too.

### 1.4 What a red-team reviewer cares about

A red-team review is not a burglary. It is a structured argument about what an adversary with a given level of access can do, what the defender can observe, and what the defender can recover. Seven questions organize the work.

**Firmware provenance.** Where did the image come from, who signed it, and how would the owner know if it changed? No standalone firmware download page for this model was found; Amazon's public position is automatic updates while connected **[O4][U]**, so the community route depends on a third-party record and a pinned hash **[C4][OR]**. A hash proves two byte streams match. It does not say who produced them, whether they are complete, or whether the device will accept them.

**Signature bypass.** Which checks are enforced, which advisory, and which can be made to pass over the wrong bytes? The useful answer is not "the signature is broken" but "this path trusts a hint the attacker controls, so signed bytes survive while executed bytes change" **[O6]**.

**Persistence.** What survives a reboot, account reset, or update? A rooted slot A with a writable overlay, recovery slot B, disabled OTA autostart, and a patched bootloader persist; so does an anti-rollback eFuse, in the opposite direction, making downgrade an impossibility **[OR]**. Persistence decides who can change the device and who cannot.

**Recoverability.** If the flash fails, what remains? The preloader route, slot B recovery, and a host backup are three different answers. A device without a recovery path is disposable; one with a path is an experimental platform. The owner's backup covers slot A's system, boot, and U-Boot, plus slot B's boot and U-Boot and `misc`, but not the original slot B images or the boot selection **[C4][OR]**. That belongs in the security story, not a footnote.

**Physical access.** Opening the case is the adversary's first move and the owner's first cost. What does it hide, what does it destroy, and what can a patient person reach with a soldering iron? The 3 × 3 pad matrix answers the last question **[C4]**.

**Debug interfaces.** A UART has a voltage, a baud rate, and a pinout; a JTAG port has an IDCODE and instructions; a pad that looks like a debug pad may be a test point, a GPIO, a power rail, or nothing. The evidence is strong on USB, weak on UART, silent on JTAG **[C3][C4]**.

**Vendor-supported versus community-observed.** Amazon documents the product, privacy controls, automatic updates, and terms, but no supported third-party firmware path, service manual, pinout, or flashing procedure **[O1][O2][O3][O4][O5]**. The community documents a route that works on at least two units, with a specific build and tool set **[C4][OR]**. Mixing those kinds of knowledge produces the failure the epigraph warns about: a forum thread dressed as a factory manual.

### 1.5 Why each major step matters

Each stage answers a different question and carries a different failure cost: acquisition decides what you are about to run, the bypass decides who may run it, flashing makes the change persistent, and recovery decides whether a mistake is survivable. **Board access**, **privileged access**, and **validation** support all four.

### 1.6 A minimal vocabulary

These definitions are functional, not exhaustive.

| Term | Working definition |
| --- | --- |
| **SoC** | System-on-chip. The MT8519BAAV combines CPU, memory interfaces, and peripherals on one package **[C5]**. |
| **Boot ROM** | Immutable code inside the SoC that runs first and loads the next stage. The root of the boot chain. |
| **Preloader** | A small vendor boot stage that initializes hardware and loads the next stage. Here it also exposes a USB serial interface **[C4]**. |

| **dm-verity / AVB** | Linux and Android mechanisms that verify a block device or boot image against a signed digest. Disabling them makes a writable system persistent. |
| **eFuse / anti-rollback** | A one-time programmable bit or monotonic counter that prevents downgrade to older trusted firmware. Burning it is irreversible. |
| **NAND / UBI** | Raw NAND flash and the Unsorted Block Images layer. This device uses NAND and UBI volumes, not a GPT-partitioned eMMC **[C4][OR]**. |

| **UART** | An asynchronous serial interface with TX, RX, and ground; it needs a voltage level, a baud rate, and a pinout to be useful. |

| **SELinux** | A mandatory access control system. "Enforcing" means the policy is applied; a "permissive root domain" means root is exempted from some denials **[C7]**. |
| **Root** | Here, a uid 0 shell on the device, usually over USB adb, able to modify the system. Not a phone-style app-root claim, and not "fully open." |
| **OTA** | Over-the-air update. Amazon's public position is that Alexa devices update automatically while connected **[O4]**. |

---

## 2. Scope and assumptions

Scope is a promise about what a document will not pretend to know. This one promises a chain: acquire the image, understand the signature boundary, write the image, recover from a bad write. It also promises to say which link is documented, which is inferred, and which is a forum post with a multimeter.

### 2.1 The reader, and the permission to do this

The reader is assumed to have no prior context about the Echo Dot 5, its firmware, its board, or the community discussions around it, and to be an adult with a bench, a Linux host, a soldering iron, and a device they own or are authorized in writing to modify. This is not a guide for a remote attacker: it contains no remote vector, cloud exploit, account-takeover path, or technique that works without physical access.

The authorization sentence is not a formality. Opening the case will damage or destroy adhesive, clips, and possibly the microphone ribbon. Soldering to the test pads can lift a pad or bridge a rail. Flashing a modified bootloader can leave the device unbootable. The anti-rollback eFuse, once burned, cannot be unburned **[OR]**. Amazon's terms restrict reverse engineering and circumvention, and the Acceptable Use Policy separately prohibits circumventing measures designed to ensure the safety, security, or intended functionality of the services **[O2][O3]**. Whether a particular personal modification is permitted is a legal question for the reader and, if necessary, a lawyer; this document cannot answer it, and the technical interest of the work does not make it less serious.

The reader is also assumed not to publish identifiers. The owner's local backups contain USB serials, and the publication deliberately excludes serials, MAC addresses, LAN addresses, account identifiers, and room details **[C9][OR]**. A write-up that redacts the serial number but publishes a full partition image with the same identifiers embedded has redacted nothing. §8.5 and §14 return to this.

### 2.2 What is documented, and to what standard

The table below is the contract. "Documented" does not mean "vendor-supported." It means the document states what is known, labels the evidence, and names the gap.

| Area | What this document provides | Evidence ceiling | What remains undocumented or unverified |
| --- | --- | --- | --- |
| **Firmware acquisition** | How to identify the stock build and OTA, pin and verify a hash, distinguish image types, and reason about provenance. | [O4] automatic-update position; [C4][OR] pinned build and hash; [O5] model identity. | No standalone firmware download was found. The OTA's path from Amazon to the community mirror is not independently established. |
| **Signing and verification bypass** | The boot-chain checks, the specific FIT flaw, required conditions, and which checks are bypassed or survive. | [O6] the flaw; [C4] its application; [OR] local patch behavior. | Reproduction on a second revision; whether BL2 uses the same path; whether the preloader authenticates the loader. |
| **Flashing** | Observed install stages, boot-mode and partition selection, write order, transcript lines, and failure handling. | [OR] two-unit install; [C4] community route; [C7] builder checks. | Exact installer syntax is not reproduced; serial-protocol details are incomplete; preloader authentication is unknown. |
| **Board access, pinouts, wiring** | One labelled J9 photograph, a line-art diagram, a pad table, a shot list, and USB wiring guidance. | [C4] pad matrix and USB mapping; [C3] measurements; [C1][C2] case access. | No full board photographs; the UART pin claim is one post; pads 3, 4, 9, A, and TM52 unknown; no JTAG pinout. |
| **Disassembly** | Ordered case and board sequence, fastener sizes, connector order, risks. | [C1][C2] repair steps; [C4] pad recess. | Adhesive replacement, torque, and antenna connector details are undocumented; revisions may differ. |
| **Privileged access** | What root means, the access planes, verification indicators, persistence, and exposure. | [OR] local root adb and SELinux state; [C4] community route. | Whether a unit's root shell is keyless by default; the full reachable credential set; the long-term update story. |
| **Intercom payload** | Automation logic, owner-reported findings, and the trust consequences of an auto-answering live microphone. | [C9] publication; [OR] owner reports. | Reliability across households, the cause of voice hang-up, the cloud/local audio split, and behavior after updates. |
| **Community material** | What is claimed, corroborated, conflicting, or self-flagged low-confidence. | [C3][C4][C5] and local notes. | Community claims are not vendor documentation; a successful install is not a security proof. |

### 2.3 The evidence taxonomy, in practice

Labels apply to individual claims, not sections. That produces sentences with two tags and tables with a status column; it is more work to read, and it is the point. **The source type travels with the claim:** a teardown photograph showing a chip is community-sourced even if the datasheet is official, and an owner's transcript is owner-reported even if the output looks authoritative. **Corroboration raises confidence without changing the category:** the USB mapping on the 3 × 3 pads is supported by two community descriptions and the owner's install **[C3][C4][OR]**, stronger than a single post and still not official, while the UART pin claim is one post with no console capture **[C3]**. **A contradiction is a finding:** when sources disagree, state both and explain which one you use for safety. The power-rail conflict in §8 and §15.3 is the clearest case — a teardown's 12 V, 1.25 A, 15 W adapter, the community's "15 V," and pad 6 at ~12.09 V **[C5][C4][C3]**. The safe instruction is not to pick the convenient number but to avoid connecting power to the pads and measure your own unit.

### 2.4 Provenance chronology: what was published, and when

The publication is small, recent, and assembled quickly. That matters for how much weight its prose can bear. A separate git-history dossier, prepared from a full clone of the publication, records five commits reachable from the tip, with author and committer timestamps in agreement, spanning **2026-12-06T18:02:47+01:00** to **2026-12-06T20:02:44+01:00** — one hour, fifty-nine minutes, and fifty-seven seconds **[O8]**. The tip is `333bfd0adb68ccc8e8f9163ffb85b5ccf0cca0dd` **[O8]**.

| Time (2026-12-06, +01:00) | Commit | What changed | What it tells a red-team reader |
| --- | --- | --- | --- |
| 18:02:47 | `e989f6b` | Initial 79-line README: a wake-word intercom for two prepared fifth-generation Echo Dots. | The project began as a use-case guide, not a hardware log. |
| 18:03:25 | `b50e944` | Added the 69-line listening-state automation. The file is byte-identical at the publication tip. | The automation is the stable artifact; its commit title says "hardware-tested," but the publication later attributes the behavior to owner reports, not a test report. |
| 18:03:27 | `fbf40bb` | Added the settings guide: target configuration, a partial observed export, optional acoustic detection. | The guide distinguishes a target configuration from what was actually observed. |
| 18:04:11 | `17626c7` | Added the troubleshooting guide: failed sentence triggers, stale sessions, the open voice hang-up issue, the regression checklist. | The project's evidence discipline was present before the publication review. |
| 20:02:44 | `333bfd0` | The publication commit: experimental framing, review fixes, the 147-line hardware retrospective, a decorative SVG, and README/settings/troubleshooting revisions. | The final review added consent and scope language, and explicitly excluded hardware preparation from the public guide. |

The local working copy is at `17626c7` — the fourth commit — plus ignored, unpublished material not in the public repository at all: `docs/install/`, `tools/`, `backups/`, `logs/`, and `scripts/` **[OR]**. It predates the publication. The owner's install runbook records both units installed on **2026-11-28**, with the 8349 upgrade, the anti-rollback eFuse burn, the `brhgptlk` ring fix, root adb, SELinux enforcing, and the community service running **[OR]**. The public retrospective, added eight days later, says it contains no pinout, wiring, disassembly, installation, rooting, flashing, or recovery information, and no verified hardware diagrams **[C9]**. The two documents do not contradict each other; they divide the work. Treat the publication as a **use-case and evidence-quality document** and the local notes as an **owner's lab notebook** — neither a vendor service manual, both more useful than silence, provided they are labelled.

The publication's only image asset is a decorative SVG badge reading "Censored by OpenAI" **[C9]**, not a board photograph, pinout, or diagram; the repository contains no board photograph. The owner has since supplied one annotated J9 photograph for §8 — the only board photograph here — and §8.5 lists what is still missing.

### 2.5 Assumptions

The procedure in §3–§13 assumes all of the following. If any assumption is false, stop and re-scope.

1. **The device is an Echo Dot (5th generation), model C2N6L4, codename `cannoli`.** Supported by the FCC filing, teardown, and community notes **[O5][C5][C4]**. A different Echo generation has a different boot chain, pads, and risks.
2. **The stock build is Fire OS 6.5.7.5 / NS6575 / build 8349 (2026-10-27), or the device has reached it by the documented upgrade path.** The community route is pinned to this build; the local builder's OTA hash is an 8349 artifact **[C4][OR]**. A launch-firmware unit fails a prerequisite gate and needs a one-way upgrade **[OR]**.
3. **The reader has physical access, a Linux x86-64 host, a USB cable or breakout, a soldering iron, and the patience to verify hashes.** The community route assumes roughly 50 GB free for the recovery tree and build inputs **[C4]**.
4. **The reader has a backup strategy that does not depend on the device booting.** The preloader route is the unbrick path; a host-side backup alone is not a full restore **[C4][OR]**.
5. **The reader accepts that the anti-rollback eFuse may burn, the warranty is void, and Amazon may close the route with an update.** An update moves the device off 8349 and can close the unlock; keep it off Wi-Fi until the route is complete **[OR][C4]**.
6. **The reader will not use this document to attack someone else's device, account, or network.** The technical content is inseparable from that condition.

### 2.6 Out of scope

This document does not cover:

- **Cloud or account exploitation.** No Amazon account takeover, token theft, backend API abuse, or remote attack path.
- **RF or wireless exploitation.** No Wi-Fi, Bluetooth, or eero mesh attacks. The radio part numbers are orientation, not a target list.
- **Other Echo models.** The Echo Show, Echo Dot 4, Echo Pop, and older Dots have different boot chains and pads. Do not generalize the pinout.
- **Legal advice.** The terms-of-use discussion points at the official documents; it is not a legal opinion.
- **Data recovery or forensic extraction.** The document explains what privilege exposes but provides no forensic imaging procedure, and warns that factory reset is not a proven secure erase here.
- **Reliability benchmarking.** The intercom findings are owner-reported; this is not a population study, soak test, or certification.
- **Custom firmware distribution.** The document contains no custom-firmware URL, download link, repository link, release link, or image link. §16 is the compliance note.

### 2.7 The honest limits of this document

The limits are part of the deliverable, not an apology at the end.

- **No independent re-test was performed for this write-up.** The owner's two units and the community reports are the evidence. A second reviewer with a second household, board revision, and host is the next step, not a footnote.
- **Only one board photograph was available from the owner.** It shows the J9 area and corroborates the data-pad positions; it does not replace the full shot list in §8.5, and its own annotation credits a third-party teardown (see §8.1).
- **The UART claim is weak.** A single community post claims pin 2 is TX and pin 1 is RX; no boot log, baud rate, or logic-level capture was provided **[C3]**. The USB mapping is stronger, but still community-sourced plus an owner install, not a vendor schematic.
- **JTAG is unknown.** No public source identifies a header, IDCODE, or working procedure; absence of evidence is not evidence of absence, but it is not a procedure either.
- **The preloader's authentication behavior is unknown.** The community notes describe a download/jump path that accepts an image; whether the preloader verifies it, and under what conditions, is not established **[C4][U]**.
- **A complete stock restore is not documented.** The backup covers slot A's system, boot, and U-Boot, plus slot B's boot and U-Boot and `misc`, but not the original slot B images or the boot selection **[C4][OR]**. The eFuse is one-way **[OR]**. "Restore to stock" is narrower than it sounds.
- **The publication was assembled in under two hours.** Its prose is careful but not a lab notebook; the git dossier shows how quickly the final framing was added.

---

## 3. Required executable chain

The chain has four stages, in this order: **acquire, bypass, flash, recover**. The order is not a suggestion. Acquisition without provenance is gambling; bypass without acquisition is guesswork; flashing without recovery is a one-way trip; recovery without a verified image is a different kind of gamble. Later sections carry the detail; this one is the executable spine. Each stage below states its inputs, outputs, tools, and procedure, then the failure modes, rollback, and the red-team note; the gate column in §3.0 is the stage's expected result.

### 3.0 Chain overview

| Stage | Input | Output | Primary tools and interfaces | Gate to the next stage | Evidence status |
| --- | --- | --- | --- | --- | --- |
| **1. Firmware acquisition** | Device identity; build; host; storage; a pinned hash | A verified stock OTA, extracted images, a hash manifest, an offline copy | Linux, `sha256sum`, archive tools, the community firmware record, a local preparer | Every image hash matches the pin; the build is 8349; the image set is complete | [O4] official update position; [C4] build/route; [OR] hash and image set |
| **2. Signing and verification bypass** | Stock images; a patched loader; the U-Boot FIT flaw; a host; USB access | A loader whose stock signature verifies over patched code; verity disabled; a policy patch; OTA autostart off | FIT parsing and signing tools; U-Boot source and patch knowledge; a cross-compiler; a policy patcher; an offline verifier | The stock signature verifies over the patched loader; the patched image boots in a test; the verity and policy changes are confirmed | [O6] the flaw; [C4] the application; [OR] the local implementation |
| **3. Flashing** | A verified bundle; the USB serial; a backup directory; a host; soldered USB pads; power control | Slot B recovery; slot A rooted system; a verified backup manifest; a transcript | Torx drivers, soldering iron, USB breakout, Linux, `adb`, `fastboot`, `cdc_acm`, udev rules, the community installer | Slot A boots; root adb works; SELinux is enforcing; OTA autostart is off; the ring is live; Home Assistant adopts the device | [OR] two-unit install; [C4] community route |
| **4. Recovery** | The backup; the bundle; a recovery image; a host; USB; power control | A bootable device, or a documented unrecoverable state; a recovery transcript | The preloader serial route; fastboot; slot B recovery; `adb`; hash verification | The device boots reliably across cold starts; the backup is restorable; the failure is understood | [OR] owner's recovery assets; [C4] community route; [U] full stock restore |

### 3.1 Stage 1 — Firmware acquisition

**Why.** Every later claim inherits the image's provenance. A hash proves two byte streams match; it does not prove who made them, whether the mirror is trustworthy, or whether the device will accept them.

**Inputs.** Model and codename (Echo Dot 5th generation, C2N6L4, `cannoli`) **[O5][C4]**; the community-pinned build, Fire OS 6.5.7.5 / NS6575 / 8349 (2026-10-27) **[C4][OR]**; a Linux host with roughly 50 GB free for the recovery tree and build inputs **[C4]**; the owner's OTA pin, SHA-256 `a55e7223383ec0c3987b0bcdda4105049a5433b11b1ef3d0053566b10f5996d9` **[OR]** — the owner's pin, not a vendor checksum; and an offline place to keep the verified OTA and extracted images.

**Outputs.** A hash-matching OTA; an extracted image set (`boot`, `uboot`, `system`, `tee1`, `tee2`, `scp`, `mcupm`, `brhgptlk_0..3`; `misc` and slot B variants are protected-volume set members) **[C4][OR]**; a per-image manifest of name, size, and SHA-256; and a provenance note recording source, time, host, and hash checked.

**Tools.** `sha256sum`; archive and filesystem tools that can unpack the OTA; the community firmware record and a local preparer, if you use that route (a third-party index, not an Amazon download page) **[C4]**; a manifest generator, since the owner's backup metadata is a JSON manifest with a bundle hash plus per-volume hashes and sizes **[OR]**.

**Procedure.** (1) Confirm model and codename from the label, the FCC filing, and `ro.product.device` if the unit boots **[O5][C4]** — not from a marketplace listing. (2) Confirm 8349; a launch-firmware unit needs the separate, potentially one-way protected-volume upgrade first (§12.9, §13.7) **[OR][C4]**. (3) Obtain the 8349 OTA from the community record or a local cache, recording URL, time, and expected hash; stop if the record is ambiguous or the download unavailable. (4) Hash before unpacking, comparing the full SHA-256 — no prefixes, no file sizes, no "looks right" dates. (5) Unpack into a fresh directory, hash every image, and compare against what the builder or installer expects; the owner's builder verifies stock inputs against a pinned set **[C7]**. (6) Record the set and sizes. The owner's two units agreed: `system_a` 131,088,384 bytes, `boot_a` and `boot_b` 13,676,544 each, `uboot_a` and `uboot_b` 1,032,192 each, `misc` 258,048 **[OR]** — observations, not constants. (7) Keep the verified OTA and manifest offline.

**Failure modes.** **Hash mismatch:** stop and fix the source, not the hash — it can mean corruption, a changed mirror, a wrong build, or tampering. **Ambiguous record:** stop; an unpinned image is not a baseline. **Wrong build:** launch firmware is not the same starting point, which is why the prerequisite gate exists **[OR]**. **Incomplete extraction:** a missing `tee`, `scp`, or `mcupm` can turn a routine install into a boot failure. **No official download:** Amazon's public position is automatic updates, not an image portal **[O4]**; if you need a vendor checksum, this device does not provide one.

**Rollback.** None needed — nothing was written. Delete a bad download and re-acquire from a different, hash-pinned source; do not keep a "probably fine" copy in the build path.

**Red-team notes.** Provenance is the first security property: record retrieval, hash, extraction, manifest. A hash is not a signature — it proves integrity against your pin, not authenticity against Amazon; Stage 2's signature check is the one the boot chain enforces. Version identity is layered: 8349 is the build, `NS6575` the Fire OS string, and the kernel, U-Boot, and community service have their own; the publication's observed community build was `2026.11.26.214508`, with ESPHome `2025.5.0` **[C9][OR]**. Publish hashes and sizes, never serials, MACs, or tokens.

### 3.2 Stage 2 — Signing and verification bypass

**Why.** The boot chain is the boundary between an owner-controlled machine and a vendor-controlled appliance, and the bypass is the moment it moves. It is also where a careless claim does the most damage: "the signature is bypassed" can mean several things, and only one is true here.

**Inputs.** Verified stock images, especially the U-Boot and kernel FITs; a patched loader plus a way to verify that the stock signature still validates over it; the target U-Boot version and whether it carries the CVE-2026-46728 fix — the flaw is in U-Boot before 2026.04, and the community notes describe this device's U-Boot as `2019.04-g71f44a240c` **[O6][C4]**; a host with FIT parsing, RSA verification, and patching tools, a cross-compiler if rebuilding, and a policy patcher; an offline test environment; physical access and the §8 USB pads.

**Outputs.** A patched loader whose signed stream still verifies against the stock key while the executed configuration is patched; a boot image with verity disabled (the observed local patch moves boot arguments toward `androidboot.veritymode=disabled` and a writable root) **[OR]**; a policy that leaves SELinux enforcing but grants a permissive root domain **[C7][OR]**; OTA autostart disabled **[C7][OR]**; and a record of which checks were bypassed, which survived, and which were never in scope.

**Tools.** A FIT parser/verifier (the stock tooling verifies a FIT signature; the community route also uses an offline parser against the real key) **[C4]**; a binary diff/patch workflow able to recompute container offsets and hashes; a cross-compiler and source tree if rebuilding (the local builder uses an Android NDK toolchain and a policy patcher) **[C7]**; the preloader route and fastboot, since the patched loader runs from RAM before it is persistent.

**Procedure.** (1) Identify the exact U-Boot build and whether it has the fix; if it does, this bypass does not apply. (2) Verify the stock loader's signature with the stock key to establish a baseline. (3) Build the shadowed FIT: keep the signed node's bytes in an archived path, repoint the signature's `hashed-nodes` hint at the archive, put the patched payload in the live node **[C4][O6]**. (4) Verify offline against the stock public key; the expected result is counter-intuitive — a signature that verifies over patched code. If it fails, fix the shadowing before touching the device. (5) Prepare the boot image: disable the integrity policy, make the root filesystem writable as the build expects, and keep the stock kernel and audio stack if the goal is the community service **[C4][OR]**. (6) Patch SELinux so the root domain is permissive while the rest stays enforcing; confirm the device boots and non-root services run **[C7][OR]**. (7) Disable OTA autostart — an update is a remote party that can undo the boot policy you just changed **[C7][OR]**. (8) Record every change as a hash and a description: "loader X, stock hash Y, patched hash Z, signature verified against key K at time T."

**Failure modes.** **Signature fails:** wrong archived node or hash list — do not flash a loader that fails offline verification. **Device rejects the loader:** an extra check may exist in preloader, BL2, or U-Boot; stop, and note the device is still recoverable through the preloader if it enumerates. **Boot loop:** verity or policy change is incompatible; restore stock slot A and re-derive. **Verity still enforcing:** boot arguments or fstab are wrong. **Policy patch breaks boot:** a permissive root domain is not a licence to break the rest; boot with stock policy, then narrow the change. **CVE fixed on your build:** the route does not apply, and a blind downgrade may be blocked **[OR]**.

**Rollback.** Keep the stock loader and stock slot A images. The preloader route can load a recovery image even when both slots are broken, provided it enumerates **[C4][OR]**. Slot A alone can be restored from the backup and bundle, but the backup lacks the original slot B images and boot selection **[C4][OR]**. Do not delete the only completed backup to "start clean" — a failed slot A write resumes with the same bundle and backup directory **[C4]**.

**Red-team notes.** The boundary is narrower than a headline: the bypass does not break RSA, it exploits a verification path that trusts an attacker-controlled hint, so signed bytes stay valid while executed bytes change. The fix is upstream: U-Boot 2026.04 and later rebuild the signed-node list instead of trusting `hashed-nodes` **[O6][O7]**; older builds stay exposed unless the vendor backports it. Anti-rollback survives — the eFuse is a one-way ratchet, so the bypass gives persistence, not downgrade **[OR]**. Reproducibility is conditional: community notes, an owner implementation, and two units are not a second lab on a different revision **[C4][OR]**.

### 3.3 Stage 3 — Flashing

**Why.** Flashing is how new code becomes persistent, and it is where immediate risk peaks: a power loss, a wrong partition, or a missed preloader window can leave the device unbootable. Each write must be verifiable and each failure recoverable.

**Inputs.** The verified bundle (loader, recovery, boot, system, manifest); the USB serial from `fastboot devices` while the action button holds the unit in fastboot **[C4][OR]**; a host backup directory — the owner's backup holds `system_a`, `boot_a`, `uboot_a`, `boot_b`, `uboot_b`, `misc`, each with SHA-256 and size **[OR]**; a Linux host with `adb`, `fastboot`, `cdc_acm`, and udev permissions (owner's IDs: `0e8d:2000` preloader, `1949:0660/0668`, `18d1:d001` adb) **[OR]**; data and ground leads soldered to the 3 × 3 pads, +5 V unconnected and insulated (§8) **[C4]**; and a power-cycle method — the owner's driver waits for USB to drop, then prompts for power-on, with a preloader window of roughly 45–50 seconds **[OR][C4]**.

**Outputs.** Slot B recovery installed and verified; slot A `system`, `boot`, and `uboot` written and verified; a host backup with per-volume hashes; a transcript; and a booted system with root adb, SELinux enforcing, OTA autostart off, and the service running.

**Tools.** T8/T6/T5 Torx drivers **[C1][C2]**; fine-tip iron, flux, 26–30 AWG wire, USB cable or breakout **[C4]**; `lsusb`, `fastboot devices`, `adb devices`; the community installer in the owner's observed shape `unlock --device cannoli --bundle <bundle-dir> --serial <serial> --backup <backup-dir>` **[OR]** (binary name and flags are project-specific, not a download instruction); and a power-cycle driver or a patient human, since missed windows are harmless before any write.

**Procedure.** (1) **Bench check:** power off, unplug, confirm ground on the centre pad, D− straight below it, D+ on the corner left of D− **[C4]**, check continuity and bridges, insulate, leave +5 V off. (2) **Fastboot check:** hold the action button at power-on, run `fastboot devices`, record the serial; if it does not enumerate, check cable, pads, and host before soldering more. (3) **Preloader cycle 1:** start the installer listening, power on, watch for `0e8d:2000`; the installer loads the patched loader into RAM and verifies the fastboot identity. (4) **Slot B recovery:** write and verify recovery, boot it (Volume Up at power-on or the installer flow), confirm `adb devices`. (5) **Backup:** back up `system_a`, `boot_a`, `uboot_a`, `boot_b`, `uboot_b`, `misc`; verify every hash; store off-device; do not proceed until verified. (6) **Write slot A:** write and verify `system_a`, `boot_a`, `uboot_a`; the observed transcript shows a check mark and a readback per write **[OR]**; stop at the first failure. (7) **Preloader cycle 2:** load the slot A selection and verify the RAM fastboot identity again. (8) **First boot:** let it finish; success is "rooted on slot A; Volume Up at power-on for recovery" **[OR]** — not a single LED colour. (9) **Post-install checks:** root adb, SELinux enforcing, OTA off, ring, mute, volume, Wi-Fi persistence, Home Assistant adoption; record each. (10) **Record the transcript** so a future reader can compare.

**Failure modes.** **Missed window:** nothing was written; power off, wait, retry — the owner's driver retries before any write **[OR]**. **Prerequisite gate:** on factory-fresh units the installer stops after writing recovery; run the 8349 protected-volume upgrade, then rerun — the first 8349 TEE boot burns the eFuse **[OR]**. **Bundle hash mismatch:** stop; it is a different artifact. **Readback mismatch:** stop; do not write the next partition. **Power loss during a write:** do not power-cycle repeatedly; re-enter the preloader, inspect the volume, restore from backup if needed. **USB drop or host sleep:** disable sleep, use a powered hub, retry from the last verified step. **Wrong slot or target:** confirm the serial before every write; a second Echo on the host is a real hazard, and the owner's notes use `ANDROID_SERIAL` when both are attached **[OR]**. **Generic wipe:** do not use a wipe, format, or ZIP-flash menu on this NAND **[C4][OR]**.

**Rollback.** Rerun the installer with the same bundle and backup directory — the community notes say this resumes a failed slot A write **[C4]**. Restore slot A from the host backup; slot B's original images and the boot selection are not in it **[C4][OR]**. Use the preloader to load recovery even with both slots broken, provided it enumerates. If it does not enumerate at all, stop and treat it as hardware or preloader-level; JTAG recovery is unknown (§13.6).

**Red-team notes.** Persistence cuts both ways: a rooted slot A with OTA off persists, and so does a bad bootloader — verify before you persist. Recovery first, then slot A, and keep the backup until the device has booted repeatedly; a backup that has never been restored is a hypothesis. The preloader is the safety net, and a unit that does not enumerate does not have it **[C4]**. The eFuse is not a rollback: plan the upgrade separately and do not burn it until committed.

### 3.4 Stage 4 — Recovery

**Why.** Recovery is the difference between an experiment and a gamble, and it is the stage most often underspecified because a successful install is more photogenic than a failed one.

**Inputs.** The verified host backup and manifest; the verified bundle and recovery image; the preloader route and a host with `cdc_acm`, `adb`, `fastboot`; power control and USB wiring; and a written record of the last known good state — slot, images, hashes.

**Outputs.** A bootable device, or a documented unrecoverable state with the evidence that led to it; a recovery transcript (enumeration, commands, hashes, boot result); and a revised backup if recovery wrote new images.

**Tools.** The preloader serial route (`0e8d:2000`) and RAM-loader step; slot B recovery via Volume Up at power-on **[C4][OR]**; `adb` and `fastboot`; `sha256sum` for every restore and reflash; the `brhgptlk` raw-MTD reflash for a dark ring **[OR]**.

**Procedure.** (1) **Triage:** does `0e8d:2000` appear in the window, fastboot with the action button, recovery with Volume Up, or does slot A boot and fail a service? The answers choose the §13.2 branch. (2) **Preloader:** power off, listen, power on, catch the window, load the loader into RAM — the most general path and the least dependent on either slot. (3) **Recovery:** boot slot B, verify `adb devices`, inspect before writing; restore slot A if corrupt, reflash recovery if slot B is corrupt. (4) **Ring:** on a launch-bootloader unit, back up each `brhgptlk_N` launch copy, flash the 8349 image, dump it back, and compare the image's own 249,856 bytes; the owner's script stops on a mismatch **[OR]**. (5) **Validate** with §7.5 and at least two cold boots. (6) **Record** what failed, what was restored, which hashes matched, and what remains uncertain — including enumeration behaviour if the device is unrecoverable.

**Failure modes.** **No preloader enumeration:** check power, cable, pads, `cdc_acm`, udev, and port; if a second host fails too, the preloader or board may be damaged, and JTAG is unknown. **Preloader enumerates but the loader does not run:** retry with a verified loader; preloader authentication is unknown **[U]**. **Recovery boots, backup corrupt:** a bad hash is not a backup; use verified stock images or accept the unit may not return to its prior state. **eFuse blocks downgrade:** anti-rollback is one-way, and a launch-firmware restore may be impossible **[OR]**. **Hardware damage:** a lifted pad, torn ribbon, or shorted rail is not a software problem; stop and document.

**Rollback.** The layers, outermost first: preloader (most software failures recoverable), slot B (slot A restore and ring fixes), host backup (corrupt slot A restore). Beyond that there is no documented layer; JTAG and a full stock restore are unknowns, not fallbacks.

**Red-team notes.** Test recovery before you need it: an unrestored backup, an uncaught window, and an unbooted recovery slot are untested assumptions. Recovery is also a security property — the same preloader route that saves an owner can save an attacker with physical access. And "it bricked" is not a finding; "it no longer enumerates `0e8d:2000`, the last successful write was `boot_a`, the backup hash matched, and two cables showed nothing" is.

### 3.5 Stop conditions

🛑 Stop the chain, and do not proceed to the next stage, if any of the following is true:

- The model or codename is not confirmed as Echo Dot (5th generation), C2N6L4, `cannoli`.
- The stock build is not the pinned 8349 build, and you have not completed the documented upgrade path.
- A hash does not match, and you cannot explain why.
- The backup has not been verified by re-reading it.
- The preloader window has been missed repeatedly and nothing has been written; do not start changing the wiring to "make it work" without re-checking the pads.
- The device shows hardware damage: a lifted pad, a torn ribbon, a short, or a hot component.
- The anti-rollback eFuse has already burned and your plan depends on a downgrade.
- You cannot articulate which check the bypass is bypassing and which checks survive.
- You are unsure about authorization, terms of use, or the legality of the work in your jurisdiction.

---

## 4. Firmware acquisition

Firmware acquisition sounds like the boring part. It is the part that decides whether the rest of the project is an experiment on a known artifact or a performance of confidence on an unknown one. The Echo Dot does not make it easy: Amazon publishes version numbers, not images; the community route depends on a third-party record and a pinned hash; and the device's storage is NAND with UBI volumes, not a tidy eMMC with a GPT.

Evidence mix: 〔official〕 update policy · 〔community〕 route · 〔owner〕 hash · 〔unknown〕 chain of custody.

### 4.1 What counts as "the firmware"

The word "firmware" collapses several different artifacts. A useful acquisition plan separates them before it downloads anything.

| Artifact | What it is | Where it lives | Why it matters | Evidence |
| --- | --- | --- | --- | --- |
| **Boot ROM** | Immutable first-stage code in the MT8519 | Inside the SoC | The root of the boot chain; cannot be updated by an OTA | [I] from the standard MediaTek flow |
| **Preloader** | Small vendor boot stage | Near the bootloader area; not in the public OTA per the community notes | Exposes the USB serial maintenance path | [C4] |
| **Kernel** | Linux kernel plus ramdisk/configuration | `boot_a` / `boot_b` FIT images | Starts the drivers that own the microphone, network, and storage | [C4] |
| **System** | Fire OS user space | `system_a` (and `system_b` in a stock layout) | Contains the assistant, audio stack, update service, and SELinux policy | [C4][C7] |
| **TEE / SCP / MCUPM** | Coprocessor and trusted-environment firmware | `tee1`/`tee2`, `scp_a`/`scp_b`, `mcupm_a`/`mcupm_b` | Participate in boot and device behavior; the community notes tie the SCP to the light-ring manager | [C4][OR] |
| **Payload / service** | The community ESPHome-based satellite service | Installed into the rooted system, with a writable overlay | The use case, not the boot chain | [C4][OR] |

A "custom firmware" can mean any of these. In this device's community route it most often means the **system-level payload plus a rooted stock boot image**, not a from-scratch kernel or a replacement bootloader. The bootloader is patched just enough to let the rooted image run; the stock kernel, Amazon audio mixer, wake-word engine, and DSP firmware are retained **[C4]**. That distinction matters for the risk, and for what "de-Amazonized" can honestly mean.

### 4.2 Official sources, and what they do not provide

Amazon's official material is useful for identity, privacy controls, update behavior, and terms. It is not a firmware download portal.

- **Product and privacy documentation.** Amazon describes the Echo Dot (5th generation, 2022 release) as a Wi-Fi/Bluetooth speaker with a microphone-off button that electronically disconnects the microphones, wake-word technology, streaming indicators, and voice-recording controls **[O1]**. That is the source for what the device is marketed to do, not for the boot chain.
- **Software versions.** Amazon's Alexa device software-version page says devices with Alexa built in receive updates automatically when connected, and lists version information by device. At the time of writing, its Echo Dot (5th Gen) entry listed a string in the `12584493188` range **[O4]**. A version string is not an image: the page offered no full OTA file, checksum, or recovery image **[O4]**.
- **Terms of use.** The Alexa Terms of Use define "Software" broadly and restrict reverse engineering, decompilation, disassembly, and circumvention except where law expressly permits **[O2]**. The Alexa and Amazon Devices Acceptable Use Policy separately prohibits circumventing measures designed to ensure the safety, security, or intended functionality of the services **[O3]**. Read them before deciding whether the work is permissible; they are not technical obstacles, and this document does not reinterpret them.
- **Regulatory filings.** The FCC ID `2A4DH-0821` filing covers model C2N6L4. It includes internal and external photographs, but schematics, block diagrams, BOM, and software-security operational description are confidential metadata rather than public exhibits **[O5]**. It can confirm model identity and show board photographs; it publishes no pinout and no flashing procedure.

### 4.3 Community and custom firmware, referenced generically

The community route used by the publication's owner is an **ESPHome-based firmware path** installed on a rooted stock Fire OS system **[C9][C4]**. It is not a vendor release. It keeps the stock kernel (reported as 5.4.86), Amazon's audio mixer, the Pryon wake-word engine, and the DSP firmware, and adds a local satellite service with a writable system overlay **[C4]**. The publication calls the path unofficial and unsupported by Amazon, and does not claim that all audio stays off Amazon's services **[C9]**.

This document calls that work **the community firmware project**, **the custom firmware build**, **the third-party firmware repository**, or **the community firmware release**, without naming it, linking to its repository or release, or reproducing a download URL. The reason is not coyness. A direct link becomes a de facto endorsement of whatever artifact sits behind it when a reader clicks, and the artifact can change, disappear, or be replaced. The stable reference is the project's own chain of custody, not a URL frozen in a red-team write-up. §16 states the restriction as a compliance note.

The generic description is still useful. The path is **application-layer first**: it does not replace the kernel with from-scratch Linux, but makes the stock system writable and replaces the assistant service. The **boot chain is still the hard part**, needing a patched loader, a recovery environment, and a way to write NAND. The **wake-word engine is still Amazon's**, so a local assistant path reduces cloud dependency for commands without making the microphone path vendor-free. And the **update path is still a trust boundary**: the local build disables OTA autostart **[C7][OR]**, and an update that re-enables it, or moves the device off the pinned build, can close the route.

### 4.4 Identifying the image and the version

Version identity is layered. A single number is never enough.

| Identifier | Example observed | Where to find it | What it identifies | Status |
| --- | --- | --- | --- | --- |
| Model | C2N6L4 | Device label, FCC filing, product page | The hardware model | [O5][O1] |
| Codename | `cannoli` | Community device notes; `ro.product.device` on a booting unit | The software target | [C4] |
| Fire OS / build | 6.5.7.5 / NS6575 / 8349 (2026-10-27) | Community device notes; system properties; OTA metadata | The stock system baseline | [C4] |
| Kernel | 5.4.86 | Community device notes; `uname -r` on a booting unit | The kernel baseline | [C4] |
| U-Boot | `2019.04-g71f44a240c` (built 2026-04-07) | Community device notes; bootloader strings | The bootloader baseline; relevant to the FIT flaw | [C4] |
| Community firmware build | `2026.11.26.214508` | The publication's observed baseline; the device's local settings page | The payload build, not the stock OS | [C9][OR] |
| ESPHome version shown | `2025.5.0` | The publication's observed baseline | The service framework version shown by the device page | [C9][OR] |
| OTA SHA-256 | `a55e7223383ec0c3987b0bcdda4105049a5433b11b1ef3d0053566b10f5996d9` | The owner's local preparer | The pinned 8349 OTA artifact | [OR] |

The publication's version string is an **observed baseline**, not a minimum-version guarantee **[C9]**. The same caution applies to the kernel and U-Boot strings: they describe the units the community notes examined, not every retail unit. Board revisions exist — the kernel FIT carries per-board configurations such as `cannoli-hvt` and `cannoli-evt-aluminum` in the community notes **[C4]** — and a different revision can change the pad layout, boot behavior, or compatible image set. Board revision is an assumption to verify, not a constant.

### 4.5 Hashing, provenance, and the difference between them

A SHA-256 is a fingerprint, not a birth certificate. It answers one question — are these bytes the bytes I expected? — and none of the interesting ones: who made them, are they complete, are they the right build for this device, or did the mirror swap in a different artifact with the same name?

A workable provenance record has five fields:

1. **Source.** The record or mirror, the retrieval time, and the person or process that retrieved it.
2. **Expected hash.** The pin you check against, and where the pin came from.
3. **Observed hash.** The full SHA-256 of the file you actually have, computed on your host.
4. **Extraction record.** The tool, the image names, and the per-image hashes.
5. **Storage record.** Where the verified copy lives, and who can change it.

Three practical rules follow:

- **Hash the OTA before unpacking and every image after.** A file can be intact as an archive and wrong as a set of images.
- **Do not truncate hashes in a manifest.** A prefix is a human convenience, not a verification; the owner's builder records full SHA-256 values **[OR]**.
- **Do not confuse a hash with a signature.** A hash compares against your pin; a signature is a cryptographic statement by a key holder. A file can match your hash and still be a malicious repack if the pin came from the same attacker.

Provenance has a privacy dimension too. The OTA and backups can contain serial numbers, MAC addresses, Wi-Fi credentials, account tokens, and logs. The publication deliberately excludes serials, MACs, LAN addresses, account identifiers, and room details **[C9]**. The owner's local `backup.json` files do contain USB serials; this document does not reproduce them **[OR]**. If you publish a hash manifest, publish hashes and sizes, not the identifiers embedded in the images.

### 4.6 Partition and image layout

The Echo Dot 5 does **not** use a GPT-partitioned eMMC. The community notes describe raw NAND with UBI volumes: no GPT, no eMMC, and a set including `boot_a`/`boot_b`, `uboot_a`/`uboot_b`, `system_a`/`system_b`, `tee1`/`tee2`, `scp`, `mcupm`, and the raw-MTD `brhgptlk_0..3` **[C4]**. The owner's backup metadata confirms the slot A/B pattern for the volumes it captured and records consistent sizes across two units **[OR]**.

| Volume | Role | Observed size (owner units) | Access method | Status |
| --- | --- | --- | --- | --- |
| `system_a` | Fire OS system image (SquashFS, per the builder's ownership/SELinux handling) | 131,088,384 bytes | UBI write from recovery | [OR][C7] |
| `boot_a` | Kernel + ramdisk FIT for slot A | 13,676,544 bytes | UBI write / fastboot | [OR][C4] |
| `boot_b` | Kernel + ramdisk FIT for slot B; used for the recovery image | 13,676,544 bytes | UBI write / recovery | [OR][C4] |
| `uboot_a` / `uboot_b` | U-Boot FIT | 1,032,192 bytes each | UBI write | [OR][C4] |
| `misc` | Small boot-control volume; exact contents not published | 258,048 bytes | UBI write / backup | [OR][U] |
| `tee1` / `tee2` | Trusted-environment firmware | Not captured in the owner's manifest | Protected-volume write in the upgrade path | [OR] |
| `scp_a` / `scp_b` | Coprocessor firmware associated with the light-ring manager | Not captured in the owner's manifest | Protected-volume write in the upgrade path | [OR][C4] |
| `mcupm_a` / `mcupm_b` | MCU power-management firmware; named in the prerequisite gate | Not captured in the owner's manifest | Protected-volume write in the upgrade path | [OR] |
| `brhgptlk_0..3` | BL2/LK launch bootloader copies; raw MTD, not UBI | 249,856 bytes of image content per partition; erase block 0x40000 | `dump_image` / `flash_image` from recovery | [OR][C4] |
| `system_b` | Stock second system slot | Not captured in the owner's backup | Unknown / not part of the route | [U] |

Three cautions follow:

- **"Flash the firmware" is not one operation.** It is a set of writes to different volume types, with different tools and failure modes. The `brhgptlk` partitions are raw MTD, not UBI; using a UBI writer on them is not a subtle error.
- **The backup is not the whole device.** The owner's backup covers `system_a`, `boot_a`, `uboot_a`, `boot_b`, `uboot_b`, and `misc`. It does not cover the original `system_b`, the original `brhgptlk` launch copies (kept separately in the local firmware tree), or the boot selection **[C4][OR]**. A restore plan that assumes a complete image of the device is wrong.
- **Sizes are observations, not specifications.** Two units produced the same sizes for the captured volumes — a useful consistency check, not a guarantee for every board revision.

### 4.7 Firmware, bootloader, recovery, and payload

Forum posts use these four terms interchangeably. They are not interchangeable.

| Term | Definition for this device | What it can do | What it cannot do |
| --- | --- | --- | --- |
| **Firmware** | Stock Fire OS plus the boot chain that loads it | Boot, run the assistant, apply updates | Recover a failed write; that is the bootloader and recovery's job |
| **Bootloader** | Preloader, BL2/LK, and U-Boot | Load and verify the next stage; expose fastboot or a serial path | Replace the SELinux policy or install an application |
| **Payload** | The community ESPHome-based service and its files | Provide local satellite/intercom behavior | Change the boot chain or signature policy by itself |

A "rooted firmware" is a system image with privilege changes and a boot configuration that lets it run; a "custom boot chain" is a patched loader and boot policy; a "recovery" is the environment that undoes a mistake; a "payload" is the thing you wanted to run. Confusing them writes the wrong artifact to the wrong volume and then blames the device.

### 4.8 Acquisition checklist

- [ ] Model confirmed as Echo Dot (5th generation), C2N6L4, `cannoli`.
- [ ] Stock build confirmed as 8349, or the documented upgrade path completed.
- [ ] OTA source recorded, with retrieval time and expected hash.
- [ ] Full SHA-256 verified before unpacking.
- [ ] Every extracted image hashed and recorded.
- [ ] Image set complete: `boot`, `uboot`, `system`, `tee1`, `tee2`, `scp`, `mcupm`, `brhgptlk_0..3`.
- [ ] Sizes recorded; anomalies explained.
- [ ] Manifest stored offline with the verified images.
- [ ] No identifiers (serials, MACs, tokens) in any file intended for publication.
- [ ] The community firmware is referenced generically; no URL is recorded in this document.

---

## 5. Signing and verification bypass

A signature check is a promise that the bytes you are about to execute are the bytes a trusted party signed. A bypass is not necessarily a broken promise. Sometimes it is a promise made to the wrong question. The interesting part of this device's bypass is that the signature can remain valid while the executed code changes. That is not a magic trick; it is a specific flaw in how a verification hint is trusted.

### 5.1 How the chain is supposed to hold

The normal chain, as described by the community notes, has four verification moments:

1. **BL2/LK verifies the U-Boot FIT.** The notes describe an RSA-PSS signature with a key named `key-fit`, with the key blob in an FDT inside BL2 at an address the notes give as `0x353E8` **[C4]**. That address is a community observation, not an official map.
2. **U-Boot verifies the kernel FIT.** The notes describe a signed FIT with `sha256,rsa2048` and a key named `fireos-production`, with one configuration per board revision (`cannoli-hvt`, `cannoli-evt-aluminum`, and recovery variants) **[C4]**.
3. **The kernel enforces the system-integrity policy.** On Android-derived systems, dm-verity or Android Verified Boot checks the system image against a signed digest. Disabling that policy makes a writable system persistent.
4. **SELinux enforces the access-control policy.** A permissive root domain is a policy change, not a signature bypass, but it is part of the privilege story.

The chain is only as strong as its weakest question. If a verifier asks "which nodes does the signature cover?" and accepts the answer from the same unsigned container it is trying to verify, the answer is attacker-controlled. That is the shape of CVE-2026-46728.

> [!IMPORTANT]
> A valid signature is not an integrity measurement. The signed bytes can be untouched while the executed node is patched. Any claim of the form "it is signed, therefore it is what Amazon shipped" is unsupported on this device.

### 5.2 What "bypass" means here

The word covers at least four different techniques. Keeping them separate prevents a reader from concluding that the device's RSA implementation is broken.

| Family | What is bypassed | Mechanism | Does it break the cryptography? | Evidence |
| --- | --- | --- | --- | --- |
| **Verification-logic bypass** | The FIT signature check's decision | The verifier trusts an attacker-controlled `hashed-nodes` hint, so it can be made to verify a signed archive copy while the live node is patched | No. The RSA math is intact; the input to the check is wrong. | [O6][O7][C4] |
| **Policy disable** | The system-integrity policy (dm-verity/AVB) | Boot arguments and image patches disable verification or make the root filesystem writable | No. The policy is turned off or weakened. | [OR] |
| **Policy relaxation** | SELinux denials for the root domain | A patched policy makes the root domain permissive while the rest of the system stays enforcing | No. The policy is edited. | [C7][OR] |
| **Update suppression** | The automatic update path | OTA autostart is disabled so an update cannot close the route | No. The update service is prevented from running. | [C7][OR] |

This document uses "signature bypass" for the first family, "verity bypass" for the second, "policy relaxation" for the third, and "update suppression" for the fourth. A procedure that says "the bootloader is unlocked" without naming the family is not precise enough to evaluate.

### 5.3 The checks, one by one

| Check | Normal enforcement | What the route does | Bypassed? | Residual risk | Status |
| --- | --- | --- | --- | --- | --- |
| **Preloader image authentication** | May verify, may not | Uploads a loader over the preloader serial path | **Unknown** | If it authenticates, the route needs a separate flaw or a signed loader | [U] |
| **BL2/LK → U-Boot FIT** | Verifies against `key-fit` | Shadowed FIT keeps signed bytes and changes the executed configuration | **Yes**, via CVE-2026-46728 | A fixed BL2/U-Boot closes it; anti-rollback may block downgrade | [O6][C4] |
| **U-Boot → kernel FIT** | Verifies against `fireos-production` | Same class of FIT-hint flaw | **Yes**, if the same vulnerable path is used | Board config; a fixed U-Boot closes it | [O6][C4] |
| **dm-verity / AVB** | Verifies the system image against a signed digest | Boot arguments and image patches disable or weaken it | **Yes**, by policy disable | Writable system persists; tamper evidence lost | [OR] |
| **SELinux** | Enforced for all domains | Permissive root domain patched in; rest remains enforcing | **Partially**, by policy relaxation | Root can do more; non-root services still run under policy | [C7][OR] |
| **OTA update** | Automatic updates while online | OTA autostart disabled | **Suppressed** | Owner manages updates; a future path may still apply them | [O4][C7][OR] |
| **Anti-rollback** | eFuse or counter prevents downgrade | Not bypassed; the 8349 upgrade can burn the eFuse | **No** | Downgrade may be impossible | [OR] |
| **Version / build gate** | Installer or bootloader may reject an unknown build | Pinned to 8349; factory-fresh units need the upgrade; the gate is compatibility, not signature | **Not bypassed; worked around by upgrading** | Upgrade may burn the eFuse; another build may differ | [OR][C4] |
| **Partition table** | GPT defines the layout | NAND/UBI, not GPT/eMMC | **Not applicable** | Wrong-volume writes are a config risk | [C4][OR] |
| **Recovery image authentication** | May verify before boot | Recovery installed in slot B; exact verification undocumented | **Unknown** | Verified recovery is stronger; unverified is a risk | [U] |

The table is deliberately uncomfortable: several rows are conditional or unknown, and an assessment that claims every check is bypassed is less useful than one that says which boundary moved.

### 5.4 The attack path

The path has five logical steps. None requires Amazon's private key. That is the point.

**Step 1: Reach the bootloader.** There is no USB connector; the signals are on the 3 × 3 matrix behind the rubber foot. Solder ground, D−, and D+, leaving the adapter's power path alone **[C4]**. Hold the action button at power-on for fastboot, or use the preloader window (`0E8D:2000`) to load a loader into RAM **[C4][OR]**.

**Step 2: Load a patched loader into RAM.** The preloader accepts an upload/jump sequence to a RAM address the community notes give as `0x200000` **[C4]**. This is volatile: a power cycle returns the device to its stored boot chain. It is also the safest place to test a loader, because nothing has been written yet.

**Step 3: Make the patched loader carry a valid stock signature.** The loader is a FIT. The signed node's bytes are kept intact in an archived path. The signature's `hashed-nodes` hint is repointed at the archived copy. The live node is replaced with the patched payload. The signature verifies over the archived bytes; the device executes the live node **[C4][O6]**.

**Step 4: Use the loader to write a rooted system.** With fastboot or the recovery environment, write the recovery to slot B, back up slot A, and write the rooted system/boot/U-Boot to slot A. Verify each write. The local builder's patch set includes verity-disabling boot arguments and a permissive root domain **[OR][C7]**.

**Step 5: Persist and verify.** Boot slot A, confirm root adb and SELinux enforcing, disable OTA autostart, and verify that the system survives cold boots. The anti-rollback eFuse is a separate, one-way step; do not confuse it with the root write **[OR]**.

### 5.5 Conditions required

The bypass is not a remote vulnerability. It requires a conjunction of conditions:

- **Physical access** to the unit, including the base and pad matrix.
- **A soldered or reliable temporary connection** to ground, D−, and D+. The pads are small, and a bridge can damage the board.
- **A vulnerable bootloader.** The flaw is in U-Boot before 2026.04; the community notes describe a 2019.04 build **[O6][C4]**. A fixed build closes this path.
- **A preloader that accepts the upload.** Whether it authenticates the image is unknown; the community route reports a D7 upload / D5 jump without an exploit **[C4][U]**.
- **The pinned build and image set.** The route is built around 8349; a different build may fail the prerequisite gate or use a different layout **[C4][OR]**.
- **A host with the right drivers and permissions:** `cdc_acm`, udev rules for the USB IDs, `adb`/`fastboot`, and disk for the build.
- **A verified backup and a recovery plan.** The bypass is reversible only if the preloader route still works and the backup is real.
- **An anti-rollback decision.** If the upgrade burns the eFuse, the downgrade path is gone — a one-way commitment, not a checkbox **[OR]**.
- **Boot-mode selection.** Action button for fastboot, Volume Up for slot B recovery after the install, preloader window on power-on. No test-point boot strap is documented **[C4][OR][U]**.

UART, JTAG, and direct flash-chip access are not part of the documented route. The USB pads are the physical interface; the rest are research unknowns. That is a narrower requirement than a chip-off attack, and a different one **[C4][U]**.

### 5.6 Security consequences

**Persistence.** A rooted slot A with a writable system, recovery slot B, and OTA off persists across reboots. The modification is not a debug session; it is the new normal until someone re-flashes it.

**Downgrade is not recovery.** The eFuse is a one-way ratchet. A successful bypass does not return the owner to launch firmware; it runs a different image on the current ratchet. A recovery plan that assumes a downgrade has a missing step **[OR]**.

**Tamper resistance is weakened, not eliminated.** A physical attacker can run code the vendor did not sign, and a signature check can pass over patched code. That is a serious loss of boot-chain integrity — not a remote attacker owning the device, and not a broken RSA key. Anti-rollback, the signed stock images, and whatever identity or attestation the device uses may still constrain a remote party.

**Trust in the firmware changes.** "The signature verifies" no longer answers "is this device running what Amazon shipped?" The signed bytes may be an archive copy, and an examiner or update service relying on a signature check alone can be misled. That is a finding about the verifier, not just the device.

**The update channel can close it.** Amazon's automatic update path is a remote party that can change the boot policy, which is why the local build disables OTA autostart **[C7][OR]**. An online, updating device is a moving target, not a stable experimental platform.

### 5.7 Red-team assessment

For a **physical-access adversary**, the bypass is high impact: it converts a locked appliance into a persistent, owner-controlled computer with a privileged shell, writable system, and recovery environment — without Amazon's private key, using a verification-logic flaw in a widely used bootloader. The absent USB connector raises the skill floor, but not the threat model: a patient person with a soldering iron and a Linux host can do it.

For a **remote adversary**, the bypass is not a path. It requires physical access, a vulnerable bootloader, and a permissive preloader. There is no evidence here of a remote exploit chain, and the intercom work is not one.

For the **vendor**, the lesson is not "the device was rooted" but "a signature check that trusts an attacker-controlled hint can verify the wrong bytes." The upstream fix rebuilds the signed-node list from the selected configuration instead of trusting `hashed-nodes` **[O7]**. A vendor that backports it, enforces anti-rollback, and verifies the recovery image closes most of this path; a vendor that treats a signature check as a feeling does not.

For the **owner**, the bypass gives control and takes away the vendor's ability to promise that an update will not change the device. It also creates a device that is harder to sell, support, and prove clean. Those are real costs — reasons to work with a backup, a recovery plan, and an honest account of what changed, not reasons to avoid it.

---

## 6. Exploit write-up synthesis

An exploit write-up is useful when it says what was achieved, what it cost, and what it did not prove. A forum post that says "it works" is a data point. A write-up that says "it works on this build, with this loader, after this backup, and here is the failure it does not survive" is evidence. This section folds the public and owner-reported material into that shape.

### 6.1 CVE-2026-46728: the FIT hint that should not be trusted

**What it achieves.** A bypass of U-Boot's FIT signature verification. The vulnerable verifier trusts the `hashed-nodes` property in the FIT's signature node to decide which device-tree nodes the signature covers. That property is a hint, not a signed fact. An attacker who controls the FIT can move the signed node into an archived path, point `hashed-nodes` at the archive copy, and replace the live node with patched code. The signature still verifies over the archived bytes; the device executes the patched node **[O6][O7][C4]**.

**Prerequisites.** A U-Boot build before 2026.04 (the fix is upstream in 2026.04 and later), the ability to supply a FIT to the verifier, and a boot path that reaches the vulnerable code. On this device, the community notes apply it to the BL2/LK → U-Boot check and describe the same class of flaw in the U-Boot → kernel check **[C4]**. Physical access and the preloader route are required to get the patched loader onto the device.

**Observed behaviour.** The community notes report that a patched U-Boot carrying a valid stock Amazon signature was produced and verified offline against the real key. The signed byte stream is unchanged; the live node is patched. The owner's builder implements the same idea as a "shadow" step and treats the resulting loader as signature-valid **[C4][OR]**.

**Reproduction, conceptually.** The full recipe is not reproduced here, but the shape is:

1. Parse the FIT and locate the signed configuration node.
2. Copy the signed node's bytes into an archived subnode.
3. Repoint the signature's `hashed-nodes` hint at the archived copy.
4. Replace the live node with the patched payload.
5. Verify the signature offline against the stock public key.
6. Load the patched FIT through the preloader/fastboot path.
7. Verify that the device boots the patched configuration.

The critical check is step 5. If the signature does not verify offline, the shadowing is wrong; do not proceed to step 6.

**Limitations.** The technique is specific to the vulnerable U-Boot verification path. A fixed bootloader closes it. Anti-rollback may prevent a downgrade to a vulnerable build. The preloader's own authentication behaviour is unknown, so the route may depend on a separate property of the preloader. The community evidence is two units, not a board-revision survey. The exact patch offsets and the full loader are not published here, by design.

### 6.2 The preloader upload: a maintenance path, not necessarily an exploit

**What it achieves.** The preloader exposes a USB serial interface with vendor/product ID `0E8D:2000`. The community notes describe a D7 upload / D5 jump sequence that loads an image to a RAM address given as `0x200000`, with "no exploit needed" **[C4]**. The owner's install transcript shows the result: a RAM fastboot identity is verified, then the installer proceeds to slot B recovery and slot A writes **[OR]**.

**Prerequisites.** USB pads connected (ground, D−, D+). The host needs `cdc_acm` and the right udev permissions. The unit must be power-cycled while the listener is open; the window is roughly 45–50 seconds **[OR][C4]**. The uploaded loader must match the device's boot mode and board configuration.

**Observed behaviour.** The owner's transcript shows "Listener ready. Connect Echo power now," "RAM fastboot identity verified," and the subsequent install stages **[OR]**. The community notes describe the same path as the recovery route when A and B are broken **[C4]**.

**Reproduction, conceptually.** Power off; start the listener; power on; catch `0E8D:2000`; upload the loader; jump to it; verify the fastboot identity; proceed with recovery or install. The exact serial protocol bytes are not reproduced here.

**Limitations.** Whether the preloader authenticates the uploaded image is unknown **[U]**. The window is short, the path is volatile — a power cycle returns to the stored boot chain — and a fixed or fused preloader may reject the upload. The protocol is a vendor maintenance interface, not a documented public API.

**Failure modes.** The host misses the window. `cdc_acm` is unavailable. The USB wiring is wrong. The preloader enumerates but rejects the jump. The loader starts but fastboot does not enumerate. Each failure leaves the device recoverable if the preloader still enumerates; if it does not, the next step is unknown.

### 6.3 Verity and policy patches: privilege without a signature break

**What it achieves.** A writable system partition and a privileged root domain. The local builder's notes describe boot arguments that disable Android verity mode, a SquashFS root with an overlay, a permissive root domain while SELinux remains enforcing, keyless USB adb, and OTA autostart disabled **[C7][OR]**. These are policy changes, not a break of the FIT signature.

**Prerequisites.** A patched boot image and a rebuilt system image; a policy patcher; a recovery environment to write them; a verified backup. The builder must preserve SquashFS ownership and SELinux labels, which is why the local build requires root on the host **[C7]**.

**Observed behaviour.** The owner's notes report root USB adb, SELinux enforcing with a permissive root domain, OTA autostart off, and a booting system with the community service running **[C7][OR]** — owner-reported build properties, not a third-party audit.

**Reproduction, conceptually.** Patch the boot image to disable verity and mount the root filesystem as the build expects; rebuild the system image with the policy change; write both to slot A; boot; verify the root shell and policy state; confirm OTA autostart is off. The exact offsets and policy rules are not reproduced here.

**Limitations.** Disabling verity removes tamper evidence. A permissive root domain can mask policy bugs. Keyless adb is convenient and dangerous: anyone with USB access can use the shell. OTA suppression means the owner manages updates manually, and a future update may restore the policy or close the route.

**Failure modes.** The system boot-loops because the verity or fstab change is inconsistent. A non-root service is denied because the policy patch is too broad or too narrow. The root shell is not keyless because the adb configuration did not apply. OTA autostart remains on, and the device updates itself.

### 6.4 UART and J9: measurements without a protocol

**What it achieves.** Nothing demonstrated. The community has measurements and pin claims, but no published console capture, baud rate, or boot log from the J9 connector **[C3]**. The USB mapping on the same pad matrix is corroborated by the owner's successful install; the UART mapping is not.

**Prerequisites.** A 1.8 V-tolerant USB-UART adapter or level shifter, a ground reference, the correct pins, and a known baud rate. None of the last two are established.

**Observed behaviour.** A self-described AI-generated community post reports contact 5 as ground (continuity), contact 6 at approximately 12.09 V, contacts 1, 2, and 9 at approximately 1.79 V, and contacts 3, 4, 7, and 8 near 0 V when powered **[C3]**. A later comment claims pin 2 is TX and pin 1 is RX; another claims pin 7 is USB D+ and pin 8 is USB D− **[C3]**. The USB mapping is consistent with the community device notes and the owner's install **[C4][OR]**. The UART mapping is not independently corroborated.

**Reproduction, conceptually.** Do not connect VCC. Connect ground, then probe with a high-impedance meter or a scope. For UART, use a 1.8 V-level adapter, try standard baud rates, and capture boot output. If no output appears, do not conclude the pin is wrong; the interface may be disabled, the baud may be nonstandard, or the pin may not be UART.

**Limitations.** The measurement post is self-flagged as AI-generated and low-confidence. The pin numbering is the investigator's convention, not an official Amazon pinout. The UART claim has no console capture. Contact 6 is a power rail; connecting a logic analyser or a 5 V adapter to it can damage the device. The 1.79 V readings suggest 1.8 V logic, but that is an inference, not a datasheet.

**Failure modes.** Wrong pin, wrong voltage, wrong baud, no ground reference, a short between adjacent pads, or a damaged pad. A 3.3 V adapter on a 1.8 V input can damage the SoC. A 5 V USB supply on a data pad can damage the board.

### 6.5 Factory-fresh upgrade and the eFuse: a prerequisite, not an exploit

**What it achieves.** It brings a 2022 launch-firmware unit to the 8349 protected-volume set so the community route's prerequisite gate passes **[OR][C4]**. It is not a signature bypass; it is a compatibility upgrade using stock 8349 images.

**Prerequisites.** A recovery environment, the 8349 `tee1`, `tee2`, `scp_a/b`, `mcupm_a/b`, `uboot_a`, `boot_a`, and `system_a` images, stable power, and a backup. The owner's upgrade log shows writes and verifications for `system_a`, `boot_a`, `uboot_a`, `mcupm_a/b`, `scp_a/b`, `tee1`, and `tee2` **[OR]**.

**Observed behaviour.** The owner's log reports a prerequisite upgrade and then a rerun of the install; the ring fix is a separate `brhgptlk_0..3` raw-MTD reflash **[OR]**. The anti-rollback state is one-way.

**Reproduction, conceptually.** From recovery, write the 8349 protected volumes in the upgrade direction, verify each write, reboot, confirm the prerequisite gate passes, and only then proceed with the root install. The exact command syntax is project-specific and is not reproduced here.

**Limitations.** This is a one-way upgrade, unnecessary on a unit already on 8349. A power loss during a protected-volume write can leave the unit unbootable. The eFuse burn is irreversible, and a downgrade to launch firmware may be impossible.

**Failure modes.** Wrong image, incomplete volume set, power loss, a prerequisite gate that still fails, a ring that stays dark because the 2022 BL2 starves the 8349 SCP. The ring fix has its own failure mode: a mismatch after `flash_image` means stop and use the saved launch copy **[OR]**.

### 6.6 Community success reports: useful, not decisive

A Home Assistant community thread includes a user who reports completing the process and says it worked **[C3]**. That is a useful signal: the route is not purely theoretical. It is not decisive. The report does not include the build, board revision, hashes, recovery test, or failure modes. It is a self-report, not an independent replication.

The same thread includes the J9 measurement post, the pin claims, and a link to a community device note. It is a good example of why the labels matter: one thread contains a measurement, a claim, a success report, and a link to a project, all with different evidentiary weight. A reader who treats the whole thread as one source has flattened the evidence.

### 6.7 Synthesis table

| Technique | Achieves | Prerequisites | Affected component | Observed behaviour | Reproduction | Limitations | Dependencies |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **CVE-2026-46728 FIT shadowing** | Patched loader that passes the stock signature check | Vulnerable U-Boot; FIT tooling; offline verifier; physical access; preloader route | U-Boot FIT verification; BL2 → U-Boot and U-Boot → kernel | Stock signature verifies over patched code; owner's build implements it | Community notes + owner's build; no independent lab | Fixed in U-Boot 2026.04; board config; anti-rollback; preloader auth unknown | Firmware version, board revision, boot mode, physical access |
| **Preloader D7/D5 upload** | Loads a loader into RAM; enables fastboot/recovery | USB pads; `0E8D:2000`; host `cdc_acm`; 45–50 s window; correct loader | Preloader/boot ROM USB stack | RAM fastboot identity verified; install proceeds | Owner transcript + community notes | Volatile; auth unknown; window; fixed/fused preloader may reject | USB wiring, host driver, boot mode |
| **Verity/policy patch** | Writable system; permissive root domain; keyless adb; OTA off | Patched boot image; rebuilt system; policy patcher; recovery write; backup | Kernel bootargs; system image; SELinux; adb; OTA service | Root adb; SELinux enforcing; OTA autostart off (owner-reported) | Owner's build notes | Removes tamper evidence; keyless adb; update may restore | System image, board config, kernel, policy version |
| **J9/UART probing** | Nothing demonstrated beyond measurements | 1.8 V adapter; ground; correct pins; baud | J9 debug connector | Voltages measured; pin claims; no console capture | Measurement post only | AI-generated caveat; no protocol; pin 6 ~12 V; unknown pins | Board revision, connector population, boot mode |
| **8349 upgrade / eFuse** | Passes the prerequisite gate; brings protected volumes to 8349 | Recovery; 8349 protected images; stable power; backup | `tee`, `scp`, `mcupm`, `uboot`, `boot`, `system` | Writes/verifies; eFuse burns; ring fix may be needed | Owner's upgrade log + runbook | One-way; power-loss risk; downgrade may be impossible | Launch firmware, board revision |
| **Community success report** | Anecdotal confirmation that the route can work | Same as the install | Whole chain | "It worked" | Self-report in a forum thread | No hashes, build, revision, or recovery test | Unknown |

### 6.8 What the sources do not establish

- **No independent laboratory replication.** The community notes and owner install are the evidence; two units are a sample, not a survey.
- **No public UART console capture.** The J9 UART claim is a pin assertion without a boot log; the USB mapping is much stronger.
- **No JTAG procedure.** No header, IDCODE, or toolchain is documented.
- **No preloader authentication answer.** The route works, but whether the preloader verifies the uploaded image is not established.
- **No complete stock restore.** The backup is partial, the eFuse is one-way, and the original slot B images and boot selection are not preserved.
- **No board-revision map.** The kernel FIT has per-board configs; which retail revisions exist and how they differ is unknown.
- **No remote vector.** The chain depends on physical access. Nothing here suggests a network exploit.

---

## 7. Rooting or privileged-access guide

Root is a capability, not a ceremony. On an Android phone, "root" usually means a userspace privilege escalation and a manager app. On this device, the community route means something different: a rooted stock Fire OS image, a uid 0 shell over USB adb, a permissive root domain inside an otherwise enforcing SELinux policy, a writable system overlay, and a recovery environment in slot B **[C7][OR]**. The word is still useful, but only if it is unpacked.

### 7.1 What "root" means on this device

The Echo Dot 5 is not an Android phone. It runs Fire OS, which is Android-derived, but the community route uses no phone-style bootloader unlock token and no app-based root manager. It uses four things:

1. **A patched boot chain** that lets a rooted stock image run. The patch is the FIT-shadowing technique in §5, not a vendor unlock command **[C4][OR]**.
2. **A rooted system image** with a writable overlay, a permissive root domain, keyless USB adb, and OTA autostart disabled **[C7][OR]**.
3. **A recovery environment in slot B** that can back up, restore, and write NAND **[C4][OR]**.
4. **A preloader route** that can load a recovery loader into RAM even when both slots are broken **[C4][OR]**.

That combination is more accurately called **privileged access through a custom boot chain and a rooted stock system** than "rooting" in the phone sense. The distinction matters because the privileges differ. A phone root manager can grant or deny per-app root. This device's root shell is a system-level capability with no per-app gate. If you have the shell, you have the device.

### 7.2 The three access planes

| Plane | What it is | How you reach it | What it can do | What it cannot do (by itself) |
| --- | --- | --- | --- | --- |
| **Bootloader plane** | Preloader, fastboot, and the patched loader | USB pads; action button at power-on; preloader `0E8D:2000` window | Load a loader into RAM; write images; enter fastboot | Change the running system's policy; install an app; read user data |
| **Recovery plane** | Slot B recovery environment | Volume Up at power-on after the install; or the installer's flow | Back up, restore, write NAND volumes, repair the ring | Provide a full stock image you did not bring; replace the boot ROM |
| **OS plane** | Rooted slot A Fire OS with uid 0 adb | USB adb after boot; keyless in the local build | Modify the system, read credentials and identifiers, disable OTA, run the community service | Change the boot chain without a reboot into the bootloader; guarantee that an update will not revert the change |

### 7.3 Prerequisites

- **Authorization and a disposable unit.** Do not learn on the only Echo in the house. The procedure can brick the device, and the recovery path is not guaranteed on every revision.
- **The hardware skills** to open the case, solder three wires to small pads, and avoid bridging a rail. The pad matrix is not a header but gold pads in a recess **[C4]**.
- **A Linux host** with `adb`, `fastboot`, `cdc_acm`, udev permissions, Python, and enough disk for the build inputs — the community route quotes roughly 50 GB for the recovery tree plus inputs **[C4]**.
- **A verified stock image and bundle**, built from the pinned stock build, not an arbitrary download.
- **A verified backup.** Re-read and hashed, not merely created.
- **A recovery plan.** Know how to catch the preloader window, boot slot B, and restore slot A before you need to.
- **A legal/terms decision.** The official terms restrict reverse engineering and circumvention **[O2][O3]**. The technical route does not resolve the legal question.

### 7.4 Procedure, stage-gated

This is the privilege-focused view of the chain in §3: what each stage buys you, and when to stop.

**Stage 0 — Baseline.** Record model, build, USB serial, and board revision; photograph the board before soldering; confirm 8349 or complete the upgrade. **Stop** if model or build is unconfirmed.

**Stage 1 — Acquire and verify.** Obtain the pinned OTA, hash, extract, and build or verify the bundle. **Stop** on any hash mismatch; nothing has been written, so this is the cheapest place to stop.

**Stage 2 — Open and wire.** Remove the rubber foot, four T8 case screws, and four T6 CPU-PCB screws; expose the 3 × 3 matrix; solder ground to centre, D− below it, D+ left of D−; leave +5 V off and insulated. **Stop** on a lifted pad, bridge, or damaged ribbon.

**Stage 3 — Bootloader access.** Hold the action button at power-on and confirm `fastboot devices`, then load the patched loader into RAM via the preloader. **Stop** if the preloader never enumerates on two hosts and two cables; do not keep power-cycling a possible hardware fault.

**Stage 4 — Recovery and backup.** Enter slot B, back up `system_a`, `boot_a`, `uboot_a`, `boot_b`, `uboot_b`, and `misc`, and verify every hash. **Stop** on a failed backup hash; a bad backup is worse than none.

**Stage 5 — Write slot A.** Write and verify rooted `system_a`, `boot_a`, and `uboot_a`. **Stop** on a readback mismatch.

**Stage 6 — First boot and verification.** Confirm `adb devices`, uid 0, SELinux enforcing, product name, ring, mute, and volume. **Stop** on a boot loop or an unreachable shell; restore before changing anything else.

**Stage 7 — Harden.** Disable OTA autostart if not already, document the update policy, and keep the device off Wi-Fi until finished. **Stop** if an update starts.

**Stage 8 — Payload.** Install the community ESPHome service and adopt it in Home Assistant — the use case, not the privilege step. **Stop** if it needs a cloud account you do not want; "local" here is narrower than "no cloud."

**Stage 9 — Recovery drill.** Catch the preloader window, boot slot B, restore or re-read a non-critical volume, and confirm the device still boots. An unexercised recovery path is a hypothesis.

### 7.5 Verification indicators

The commands are standard; the expected values are indicators, not a guaranteed transcript.

| Indicator | Command or check | Healthy result | Status |
| --- | --- | --- | --- |
| USB device visible | `adb devices` | A device entry, not an empty list | [OR] |
| Privileged shell | `adb shell id` | A uid 0 identity | [OR] |
| Product identity | `adb shell getprop ro.product.device` | `cannoli` | [C4] |
| SELinux global state | `adb shell getenforce` | `Enforcing` | [OR] |
| Root-domain behaviour | The build's documented capability test | Root can perform the intended operation; non-root services still run | [C7][OR] |
| ADB authentication | The build's `ro.adb.secure` / key configuration | Keyless USB adb as documented by the build | [C7][OR] |
| OTA autostart | The build's OTA service state | Disabled, as documented by the build | [C7][OR] |
| Light ring | Visual check after boot | Live, not dark; if dark on a launch-BL2 unit, the `brhgptlk` fix applies | [OR] |
| Mute button | Physical check | Microphones mute/unmute as expected | [O1] for the control; [OR] for the unit |
| Volume controls | Physical check | Volume changes as expected | [OR] |
| Recovery | Volume Up at power-on | Slot B recovery enumerates | [C4][OR] |
| Home Assistant adoption | ESPHome device discovery | The device appears and can be adopted | [C9][OR] |

The `getenforce` row deserves a caveat. `Enforcing` is the global SELinux state; a permissive root domain can coexist with it. A reader who checks only `getenforce` and concludes "the policy is fully enforcing" has missed the point of the patch. Verify the root domain's actual behaviour against the build's documentation.

### 7.6 Persistence and recovery

**What persists.** The rooted slot A, the recovery slot B, the disabled OTA autostart, and the patched boot chain persist across reboots. The community service persists as installed files and a start-up path. The anti-rollback eFuse, if burned, persists as a one-way state.

**What does not persist.** A loader loaded into RAM disappears on power loss. A temporary USB connection disappears when the wire moves. An unlocked state that depends on a running exploit, rather than a written image, is not persistence. The community route writes the images; it does not rely on a RAM-only patch for normal boot.

**Recovery implications.** The preloader route is the outer layer, slot B recovery the middle, the host backup the inner. A device with all three is recoverable from most software failures. A device with none is a brick with a nice fabric finish. The anti-rollback eFuse means even a full recovery may not restore the original firmware version.

### 7.7 What the privilege exposes

A uid 0 shell on this device is not an abstract "win." It is access to specific things:

- **The microphone path.** Root can inspect and modify the software that opens the microphone, the audio routing, and the service that consumes the audio. Whether it can override the hardware microphone-off button is **not established**; Amazon describes the button as electronically disconnecting the microphones **[O1]**, and root-level software is not the same as a hardware disconnect.
- **Network credentials and identifiers.** The device stores Wi-Fi credentials, device identifiers, and likely account/session material. Root can read them. A backup or published image can leak them if not sanitized.
- **The update configuration.** Root can disable OTA autostart, change the update channel, or install a persistent payload — the power to keep the device stable, and the power to leave it unpatched.
- **The assistant behaviour.** Root can change which service receives audio, which wake word is used, and which local pipeline runs. It cannot, by itself, make the cloud disappear from every path; the wake-word engine and stock audio stack are still there.

**The microphone is available to the wake-word engine whenever the microphone-off button is not engaged.** That is the normal assistant model, not something the intercom introduces: the device listens for its wake word, and the documented hardware control is the microphone-off button **[O1][I]**. The intercom adds a second path to live audio — an automatic Drop In that answers without a prompt — so the risk is not only "the assistant heard a wake word" but "a room became live without anyone accepting a call" **[C9][OR]**.

The trust consequences are not hypothetical. A microphone that a wake word can open, an auto-answering intercom that makes the far room live without a prompt, a root shell that can read the Wi-Fi password, and an update service that can be disabled are all part of the same object. The point is not to make the reader afraid of it. It is to make the reader precise about which capability they have, which they do not, and what they owe the people in the room.

### 7.8 Why this is not a one-click root

A one-click root hides the chain; this exposes it and makes the reader responsible for each link. Soldering to unlabeled pads, identifying a bootloader, understanding a FIT signature flaw, building a recovery environment, writing NAND, and testing a recovery path are not decorative obstacles — they are the difference between "I ran a script" and "I can explain what changed, verify it, and undo it." The guide is intentionally not turnkey: a reader without the expertise should not attempt the chain from this document alone, and a reader with it should still build a bench unit, a backup, and a recovery drill first.

### 7.9 The community firmware path, and what it does not claim

The community path is an ESPHome-based service on a rooted stock system. It keeps the stock kernel, Amazon audio mixer, Pryon wake-word engine, and DSP firmware **[C4]**, and replaces the assistant interaction with a local service and a Home Assistant adoption path. That is a real achievement, and it is not a fully open, cloud-free device: the publication does not claim that all audio stays off Amazon's services, because the wake-word engine and the unofficial firmware path are outside any such claim **[C9]**. It also warns that a wake or button press can open a live microphone, that Drop In answers automatically, and that a stale session may leave the microphone live **[C9][OR]** — not reasons to avoid the project, but the conditions under which it is honest.

---

## 8. Board photographs with labelled test points

One board photograph now exists. The owner supplied an annotated image of the J9 connector area, and it is the only board photograph in this document. It is useful and incomplete — a start, not a gallery: one corner of the base side, annotation inherited from a vector diagram, and a credit line pointing at a third-party teardown. Everything else here — the line-art reconstruction, the ASCII sketch, the pad table — remains a provisional map built from the community description, with a shot list for the images still missing.

Evidence mix: 〔owner〕 supplied image · 〔community〕 pad data · 〔inferred〕 1.8 V logic · 〔unknown〕 UART/JTAG.

### 8.1 The photograph, and what it settles

![J9 connector area on the Echo Dot 5 board, with an annotation panel identifying the USB test pads](docs/images/echo-dot-j9-technical.png)

*Photograph 1 — J9 area, base side. Owner-supplied annotated photograph of the owner's unit.*

What is visible: a circular green PCB with the fabric-covered case rim at the edge; the `FLEX SIDE` silkscreen near the top; the `J9` silkscreen beside a 3 × 3 field of round gold pads set in a recess; two large gold-plated screw holes flanking the field; nearby `FL2`, `TM52`, `DS10`, a metal can near `U7`, and small passives. The annotation panel magnifies the field, circles three pads, and assigns **GND** to the centre pad, **D−** to the pad directly below, and **D+** to the pad left of D−. A red panel reads "+5 V / DO NOT CONNECT — insulate the USB +5 V lead." A source line credits the teardown photograph to Pallav Aggarwal and the pin assignments to `canoli-pads-dark.svg`.

What it corroborates: J9 is a 3 × 3 field of gold pads, not a connector; the centre/below/left positions used by the install for ground, D−, and D+ are exactly the positions assigned to pads 5, 8, and 7; and the image itself warns against +5 V, consistent with the procedure **[C4][OR]**. That is real corroboration of geometry and wiring convention, and it refutes reading J9 as a populated connector.

What it does not corroborate: any voltage. Pad 6's ~12.09 V, the ~1.79 V readings on pads 1, 2, and 9, and the UART claim are absent; so are pads 3, 4, 9, A, and TM52, JTAG, board revision, and the component side.

> [!NOTE]
> **Provenance, stated plainly.** The owner supplied this file and describes it as a photograph of the owner's unit. The annotation panel baked into the image credits the teardown photograph to Pallav Aggarwal and the pin assignments to `canoli-pads-dark.svg`. Those two statements cannot both be taken at face value, and this write-up does not resolve the difference. Treat the image as 〔owner〕-supplied and its annotations as 〔community〕-derived until the owner confirms which unit is shown. The mapping it supports is corroborated elsewhere by a successful install **[OR]**; the photograph is illustration, not measurement.

### 8.2 Labelled line-art diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 720" role="img" aria-labelledby="boardTitle boardDesc" style="max-width:100%;height:auto;background:#f7f5ef;border:1px solid #c9c2b4;border-radius:9px">
  <title id="boardTitle">Provisional line-art diagram of the Echo Dot 5 base-side pad matrix</title>
  <desc id="boardDesc">A reconstruction, not a photograph. The 3 by 3 gold pad matrix sits between two large gold screw holes behind the rubber foot. Pad 5 is ground, pad 8 is claimed USB D-minus, pad 7 is claimed USB D-plus, pads 1 and 2 are claimed UART RX and TX, pad 6 measured about 12 volts and must not be connected, and pads 3, 4, 9, A, and TM52 are unknown. The relative positions of pads 5, 7, and 8 are corroborated by the owner-supplied photograph. Orientation reference: FLEX SIDE silkscreen at the top.</desc>
  <style>
    .board { fill:#efe9dc; stroke:#2b2b2b; stroke-width:3; }
    .hole { fill:#c8a54a; stroke:#6b5320; stroke-width:2; }
    .pad { fill:#d8b45a; stroke:#6b5320; stroke-width:2; }
    .pad-unknown { fill:#b9b2a2; stroke:#6b5320; stroke-width:2; stroke-dasharray:4 3; }
    .pad-power { fill:#d97a6c; stroke:#8b2e22; stroke-width:2; }
    .pad-ground { fill:#7fae7a; stroke:#2f5d2a; stroke-width:2; }
    .pad-usb { fill:#7fa7d1; stroke:#2c5a86; stroke-width:2; }
    .label { font-family:Helvetica,Arial,sans-serif; font-size:15px; fill:#1f2933; }
    .small { font-family:Helvetica,Arial,sans-serif; font-size:13px; fill:#3b4652; }
    .tiny { font-family:Helvetica,Arial,sans-serif; font-size:11.5px; fill:#5b6672; }
    .leader { stroke:#5b6672; stroke-width:1.2; fill:none; }
    .leader-claim { stroke:#2c5a86; stroke-width:1.4; stroke-dasharray:5 3; fill:none; }
    .leader-power { stroke:#8b2e22; stroke-width:1.6; fill:none; }
    .leader-ground { stroke:#2f5d2a; stroke-width:1.6; fill:none; }
    .silkscreen { font-family:Helvetica,Arial,sans-serif; font-size:13px; letter-spacing:1.5px; fill:#5b6672; }
    .j9box { fill:none; stroke:#2c5a86; stroke-width:1.6; stroke-dasharray:7 4; }
  </style>

  <!-- board outline -->
  <rect class="board" x="300" y="110" width="600" height="470" rx="26"/>

  <!-- orientation -->
  <text class="silkscreen" x="600" y="140" text-anchor="middle">FLEX SIDE (SILKSCREEN) ▲ — BASE SIDE</text>
  <line x1="600" y1="150" x2="600" y2="170" stroke="#5b6672" stroke-width="1.5" marker-end="url(#arrow)"/>
  <defs>
    <marker id="arrow" markerWidth="8" markerHeight="8" refX="4" refY="4" orient="auto">
      <path d="M0,0 L8,4 L0,8 z" fill="#5b6672"/>
    </marker>
  </defs>

  <!-- round pad A -->
  <circle class="pad-unknown" cx="600" cy="205" r="15"/>
  <text class="small" x="625" y="210">A — unknown</text>
  <text class="tiny" x="625" y="226">no continuity to ground [C3]</text>

  <!-- J9 field highlight -->
  <rect class="j9box" x="505" y="250" width="195" height="196" rx="10"/>
  <text class="tiny" x="707" y="262" fill="#2c5a86">J9 field — D+/D−/GND positions corroborated by Photograph 1</text>

  <!-- 3x3 matrix -->
  <!-- coordinates: x 530,600,670; y 280,350,420 -->
  <g>
    <circle class="pad" cx="530" cy="280" r="18"/>
    <text class="label" x="530" y="286" text-anchor="middle">1</text>
    <circle class="pad" cx="600" cy="280" r="18"/>
    <text class="label" x="600" y="286" text-anchor="middle">2</text>
    <circle class="pad-unknown" cx="670" cy="280" r="18"/>
    <text class="label" x="670" y="286" text-anchor="middle">3</text>
    <circle class="pad-unknown" cx="530" cy="350" r="18"/>
    <text class="label" x="530" y="356" text-anchor="middle">4</text>
    <circle class="pad-ground" cx="600" cy="350" r="18"/>
    <text class="label" x="600" y="356" text-anchor="middle">5</text>
    <circle class="pad-power" cx="670" cy="350" r="18"/>
    <text class="label" x="670" y="356" text-anchor="middle">6</text>
    <circle class="pad-usb" cx="530" cy="420" r="18"/>
    <text class="label" x="530" y="426" text-anchor="middle">7</text>
    <circle class="pad-usb" cx="600" cy="420" r="18"/>
    <text class="label" x="600" y="426" text-anchor="middle">8</text>
    <circle class="pad-unknown" cx="670" cy="420" r="18"/>
    <text class="label" x="670" y="426" text-anchor="middle">9</text>
  </g>
  <text class="small" x="600" y="465" text-anchor="middle">J9 — 3 × 3 pad matrix</text>

  <!-- TM52 -->
  <circle class="pad-unknown" cx="730" cy="455" r="11"/>
  <text class="small" x="748" y="451">TM52 — unknown</text>
  <text class="tiny" x="748" y="467">no continuity to ground [C3]</text>

  <!-- two large gold screw holes -->
  <circle class="hole" cx="390" cy="500" r="24"/>
  <circle class="hole" cx="810" cy="500" r="24"/>
  <text class="tiny" x="390" y="540" text-anchor="middle">large gold screw hole</text>
  <text class="tiny" x="810" y="540" text-anchor="middle">large gold screw hole</text>

  <!-- leader lines and labels on the left -->
  <path class="leader-claim" d="M512,280 L450,240 L290,240"/>
  <text class="small" x="285" y="235" text-anchor="end">1 — RX? (claim)</text>
  <text class="tiny" x="285" y="251" text-anchor="end">1.79 V; 1.8 V logic inferred [C3][I]</text>

  <path class="leader-claim" d="M582,262 L500,200 L290,200"/>
  <text class="small" x="285" y="195" text-anchor="end">2 — TX? (claim)</text>
  <text class="tiny" x="285" y="211" text-anchor="end">1.79 V; no console capture [C3]</text>

  <path class="leader" d="M512,350 L450,315 L290,315"/>
  <text class="small" x="285" y="310" text-anchor="end">4 — unknown</text>
  <text class="tiny" x="285" y="326" text-anchor="end">0 V measured [C3]</text>

  <path class="leader-ground" d="M600,368 L600,390 L450,390 L290,390"/>
  <text class="small" x="285" y="385" text-anchor="end">5 — GND</text>
  <text class="tiny" x="285" y="401" text-anchor="end">0 V; continuity to shell [C3]</text>

  <path class="leader-claim" d="M582,420 L450,420 L290,420"/>
  <text class="small" x="285" y="430" text-anchor="end">8 — USB D− (claim)</text>
  <text class="tiny" x="285" y="446" text-anchor="end">install-corroborated [C4][OR]</text>

  <path class="leader-claim" d="M512,438 L450,470 L290,470"/>
  <text class="small" x="285" y="480" text-anchor="end">7 — USB D+ (claim)</text>
  <text class="tiny" x="285" y="496" text-anchor="end">install-corroborated [C4][OR]</text>

  <!-- leader lines and labels on the right -->
  <path class="leader" d="M688,280 L760,280 L920,280"/>
  <text class="small" x="925" y="275">3 — unknown</text>
  <text class="tiny" x="925" y="291">0.02 V measured [C3]</text>

  <path class="leader-power" d="M688,350 L760,350 L920,350"/>
  <text class="small" x="925" y="345">6 — ~12.09 V measured</text>
  <text class="tiny" x="925" y="361">DO NOT CONNECT [C3]</text>

  <path class="leader" d="M688,420 L760,420 L920,420"/>
  <text class="small" x="925" y="415">9 — unknown</text>
  <text class="tiny" x="925" y="431">1.79 V measured [C3]</text>

  <!-- note and legend -->
  <text class="tiny" x="600" y="606" text-anchor="middle">Not to scale. Line-art reconstruction from community descriptions [C3][C4]; D+/D−/GND positions match Photograph 1.</text>
  <rect x="300" y="620" width="600" height="40" rx="6" fill="#fffdf7" stroke="#c9c2b4"/>
  <circle class="pad-ground" cx="320" cy="640" r="8"/>
  <text class="tiny" x="334" y="644">GND</text>
  <circle class="pad-usb" cx="420" cy="640" r="8"/>
  <text class="tiny" x="434" y="644">USB (claim)</text>
  <circle class="pad-power" cx="540" cy="640" r="8"/>
  <text class="tiny" x="554" y="644">power — do not connect</text>
  <circle class="pad-unknown" cx="750" cy="640" r="8"/>
  <text class="tiny" x="764" y="644">unknown</text>
</svg>

**Figure 1 (provisional).** Base-side pad map reconstructed from the community description. The numbering is the investigator's convention, not an official pinout. Only pads 5, 7, and 8 have an install-corroborated role, and Photograph 1 supports their relative positions; pad 6 is a measured power rail; pads 1 and 2 are a UART claim; the rest are unknown. The diagram is still a reconstruction and will be retired when the full shot list in §8.5 is filled.

### 8.3 ASCII orientation sketch

For readers who cannot render the SVG, or who want a plain-text reference for a lab notebook:

```text
                    FLEX SIDE (silkscreen, top edge)
          +------------------------------------------------+
          |                                                |
          |                      (A)                       |
          |                   round pad                    |
          |                                                |
          |              +------+------+------+            |
          |              |  1   |  2   |  3   |            |
          |              +------+------+------+            |
          |              |  4   |  5   |  6   |            |
          |              +------+------+------+            |
          |              |  7   |  8   |  9   |            |
          |              +------+------+------+            |
          |                                    TM52        |
          |                                                |
          |      O                                  O      |
          +------------------------------------------------+
                 large gold screw holes (left / right)

  Pad map (provisional):
    1  RX? (claim)     2  TX? (claim)     3  unknown
    4  unknown         5  GND             6  ~12 V — DO NOT CONNECT
    7  USB D+ (claim)  8  USB D− (claim)  9  unknown
    A  unknown         TM52  unknown

  Orientation: the matrix sits in a recess behind the rubber foot.
  Numbering is the investigator's convention, not an official pinout.
  Positions of 5, 7, and 8 match Photograph 1. Not to scale.
```

### 8.4 Machine-readable pad and connector table

The table is the reference. "Documented" means a public source describes the feature, not that Amazon documents it. "Inferred" means this write-up drew a conclusion. "Unknown" means the evidence is absent or too weak. Every row's status begins with one of the three required classes — `documented`, `inferred`, or `unknown` — followed by a qualifier naming the source or the gap.

`J9-n` uses the investigator's numbering; all J9 rows are base side with `FLEX SIDE` at the top. Other board sides are given where relevant.

| ID | Component or feature | Location | Voltage / logic | Polarity | Required pad, jumper, switch, or solder bridge | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **J9-1** | Test pad 1 | 3 × 3 matrix, top-left | ~1.79 V measured; 1.8 V logic inferred | Unknown | UART RX candidate; use a 1.8 V-level adapter; no VCC | **Documented (community claim); function unverified** | [C3][I] |
| **J9-2** | Test pad 2 | 3 × 3 matrix, top-centre | ~1.79 V measured; 1.8 V logic inferred | Unknown | UART TX candidate; use a 1.8 V-level adapter; no VCC | **Documented (community claim); function unverified** | [C3][I] |
| **J9-3** | Test pad 3 | 3 × 3 matrix, top-right | ~0.02 V measured | Unknown | None known | **Unknown** | [C3] |
| **J9-4** | Test pad 4 | 3 × 3 matrix, middle-left | 0 V measured | Unknown | None known | **Unknown** | [C3] |
| **J9-5** | Test pad 5 | 3 × 3 matrix, centre | 0 V; continuity to shell/DC outer contact | Ground | Solder GND wire; common reference for USB and UART | **Documented (community, continuity); corroborated by install and Photograph 1** | [C3][C4][OR] |
| **J9-6** | Test pad 6 | 3 × 3 matrix, middle-right | ~12.09 V measured | Power rail; polarity not established | **Do not connect**; keep the stock adapter; no 5 V | **Documented (measurement); power role inferred** | [C3][I] |
| **J9-7** | Test pad 7 | 3 × 3 matrix, bottom-left (corner left of D−) | 0 V idle; USB signalling | USB D+ (claim) | Solder D+ wire; leave +5 V disconnected; insulate | **Documented (community + owner install); position matches Photograph 1** | [C3][C4][OR] |
| **J9-8** | Test pad 8 | 3 × 3 matrix, bottom-centre (below GND) | 0 V idle; USB signalling | USB D− (claim) | Solder D− wire; leave +5 V disconnected; insulate | **Documented (community + owner install); position matches Photograph 1** | [C3][C4][OR] |
| **J9-9** | Test pad 9 | 3 × 3 matrix, bottom-right | ~1.79 V measured | Unknown | None known | **Unknown** | [C3] |
| **A** | Round pad above the matrix | Above the 3 × 3 grid | No continuity to ground | Unknown | None known | **Unknown** | [C3] |
| **TM52** | Nearby test point | Near the matrix | No continuity to ground | Unknown | None known | **Unknown** | [C3] |
| **SW-ACTION** | Action button (circle) | Centre of the top surface | N/A | N/A | Hold at power-on to enter fastboot | **Documented (community + owner)** | [C4][OR] |
| **SW-VOL+** | Volume-up button | Top surface, `+` button | N/A | N/A | Hold at power-on to enter slot B recovery after install | **Documented (community + owner)** | [C4][OR] |
| **SW-VOL−** | Volume-down button | Top surface, `−` button | N/A | N/A | None for the route | **Documented (repair/community)** | [C1][C4] |
| **J-MIC** | Microphone ribbon connector | Under the CPU PCB after the case splits | N/A | N/A | Unclip the plastic retainer and slide the ribbon out before lifting | **Documented (repair guide)** | [C1] |
| **J-SPK** | Speaker terminals | Speaker housing | N/A | Polarity not established | Pull the two speaker cables off after the T5 screws | **Documented (repair guide); polarity unknown** | [C2] |
| **ANT1 / ANT2** | PCB antennas | Two PCB antennas per community notes | N/A | N/A | No connector documented; do not flex or detach | **Documented (community); connector unknown** | [C4] |
| **J-PWR** | DC power jack | Case edge | 12 V, 1.25 A, 15 W adapter per teardown; community notes say "15 V"; pin 6 measured ~12.09 V | Polarity not established | Keep the stock adapter; do not power the board from the pads | **Documented (teardown + official 15 W); polarity unknown; voltage conflict** | [C5][C4][C3][O1] |
| **U1** | MediaTek MT8519BAAV SoC | Centre of the CPU PCB | N/A | N/A | None | **Documented (teardown)** | [C5] |
| **U4** | Micron NW942 NAND | Near the SoC | N/A | N/A | None; no eMMC, no GPT | **Documented (teardown + community)** | [C5][C4] |
| **SILK-FLEX** | `FLEX SIDE` silkscreen | Top edge of the board as printed | N/A | N/A | Use as the orientation reference in every photograph | **Documented (community and Photograph 1)** | [C4] |
| **MOUNT-L / MOUNT-R** | Large gold screw holes | Left and right of the matrix | N/A | N/A | Mounting points; not electrical | **Documented (community and Photograph 1)** | [C4] |

**Reading the table safely.** The only pads with a corroborated functional role are 5 (ground), 7 (USB D+), and 8 (USB D−). The UART claim for 1 and 2 is a single community assertion with no console capture. Pad 6 is a measured power rail: do not connect a logic adapter, a USB breakout's +5 V, or a meter in continuity mode to it while powered. Pads 3, 4, 9, A, and TM52 have no established function. A reader who needs UART should treat the pinout as a hypothesis to test with a scope and a 1.8 V-level adapter, not as a wiring instruction.

### 8.5 Photographs: provided, and outstanding

The shot list is the minimum: one shot provided, eleven outstanding; status chips are not source labels.

| # | Shot | Purpose | Status |
| --- | --- | --- | --- |
| 1 | **J9 area, base side, with magnified inset.** | Show the pad field, the J9 silkscreen, the screw holes, and the data-pad positions. | 〔provided〕 Photograph 1, with the provenance caveat in §8.1. It covers the J9 corner, not the whole PCB. |
| 2 | **Board overview, base side.** | The whole CPU PCB with the rubber foot removed; `FLEX SIDE` visible; matrix, screw holes, pad A, and TM52 in frame. | 〔outstanding〕 |
| 3 | **Board overview, component side.** | SoC, NAND, shielding, antenna connections, board labels; straight-on with a ruler. | 〔outstanding〕 |
| 4 | **Macro of pad A and TM52.** | Same lighting and scale as shot 1; note the absence of ground continuity if re-measured. | 〔outstanding〕 |
| 5 | **Macro of the microphone ribbon and retainer.** | Before and after unclipping; the ribbon's fold and the retainer's orientation. | 〔outstanding〕 |
| 6 | **Macro of the speaker terminals.** | Both spade connectors, wire colours, terminal orientation. | 〔outstanding〕 |
| 7 | **Power jack and adapter label.** | Jack, adapter markings, polarity symbol if present; no serial number in frame. | 〔outstanding〕 |
| 8 | **Antenna assemblies.** | Both PCB antennas, their mounting, and any connector or solder point. | 〔outstanding〕 |
| 9 | **Screw map.** | The four T8 1.25 cm case screws, four T6 0.75 cm CPU-PCB screws, four T8 1 cm housing screws, and four T5 1 cm speaker screws, each group in place before removal. | 〔outstanding〕 |
| 10 | **Case halves and LED diffuser.** | Lower case with diffuser, upper case with board, ribbon path between them. | 〔outstanding〕 |
| 11 | **Board revision and label.** | Silkscreen revision, QR code, or label identifying the board; redact serials, MACs, and account data. | 〔outstanding〕 |
| 12 | **UART capture setup.** | 1.8 V-level adapter, ground reference, probe points, no VCC connection, adapter's voltage setting. | 〔outstanding〕 |

A photograph without a scale and an orientation marker is a nice picture, not a reference; one with a serial number in frame is a privacy incident. Both are avoidable, and a photograph that records its provenance — who took it, of which unit — is worth more than a prettier one that does not.

### 8.6 Probing safety notes

- 🧭 **Never connect +5 V to the data pads.** The device runs from its own adapter; the USB wires are data and ground only. A 5 V rail on a data pad can damage the SoC **[C4]**.
- ⚠️ **Pad 6 measured approximately 12.09 V.** No logic analyser, 5 V USB-UART adapter, or low-impedance probe; no continuity mode on a powered board.
- **The 1.79 V pads suggest 1.8 V logic** — an inference, not a datasheet. Use a 1.8 V-level adapter or level shifter; 3.3 V may damage the input.
- **Use a high-impedance meter and a proper ground reference.** The community measurements used the copper mounting ring and the DC jack's outer contact as ground **[C3]**. Verify your own reference before trusting a reading.
- **Work unpowered for continuity:** unplug, let the rail discharge, and measure resistance only when the board is unpowered.
- **Do not bridge adjacent pads:** thin wire, flux, a magnifier, and a continuity check before powering.
- **Strain-relieve the wires.** Route them out through the recess, tape or glue them, and put the screws back before moving the unit. A wire that pulls on a pad will lift it.
- **Stop on heat, smell, or discoloration.** A hot component or a discoloured pad is a hardware fault, not a firmware problem.

---

## 11. Disassembly sequences

Disassembly is where the project stops being a software exercise. The case is held by screws under an adhesive rubber foot, the board is tethered by a microphone ribbon, and the pad matrix is a set of gold surfaces rather than a connector with a datasheet. The sequence below reaches the board and the pads with the fewest irreversible steps. It is based on the iFixit repair guides for the case and CPU PCB, the community description of the pad recess, and the owner's install notes **[C1][C2][C4][OR]**.

Evidence mix: 〔community〕 repair guides · 〔owner〕 install notes · 〔inferred〕 bench practice · 〔unknown〕 adhesive and torque.

### 11.1 Tools and bench 🧰

| Tool | Purpose and notes | Status |
| --- | --- | --- |
| T8 Torx driver | Four 1.25 cm case screws under the rubber foot; four 1 cm housing screws if going further; a security Torx may be needed (iFixit lists TR8) | [C1][C2] |
| T6 Torx driver | Four 0.75 cm CPU-PCB screws; the board is not free until these are removed | [C1] |
| T5 Torx driver | Four 1 cm speaker screws; only if removing the speaker | [C2] |
| Spudger / thin pry tool | Rubber foot, case split, ribbon; plastic where possible, since metal can gouge the case | [C1] |
| ESD mat and wrist strap | Static control; the board is a bare PCB once open | [I] |
| Iron, flux, 26–30 AWG wire | USB pads; low temperature, short dwell, no bridges | [C4] |
| Magnifier or microscope | Pad inspection and solder joints; a phone close-up is not enough | [I] |
| Multimeter with fine probes | Continuity and voltage; high-impedance, no continuity mode while powered | [C3][I] |
| Scale and camera | Photographic record: millimetre scale, orientation marker, redacted identifiers | [I] |
| Screw tray or labelled tape | Fastener organization; four groups, and mixing them is a reassembly hazard | [I] |
| Isopropyl alcohol and swabs | Adhesive cleanup; test on a hidden area first | [I] |
| Replacement adhesive | Rubber foot reseal; the original may not survive, and the replacement spec is unknown | [U] |

On heat: the repair guides document no heat step for the rubber foot, and this write-up does not invent one. Gentle prying with a spudger is the documented approach **[C1]**. If the adhesive is stubborn, a controlled warm-air pass may help, but the safe temperature and the risk to the plastic are unknown **[U]**. No open flame, no heat gun.

### 11.2 Ordered disassembly sequence

| Step | Action | Tool | Source status | Risk / stop condition |
| --- | --- | --- | --- | --- |
| **1** | Power off, unplug, let rails discharge; photograph the intact unit from all sides. | Camera | [I] safety; [C1] | Stop if hot, smelling, or damaged. |
| **2** | Place it upside down on a soft, ESD-safe surface; locate the rubber footing. | ESD mat | [C1] | Do not pry against fabric or diffuser. |
| **3** | Peel the adhesive-backed footing evenly, keeping it clean and flat for reuse. | Spudger | [C1] | If it tears, work from another edge; a replacement may be needed. |
| **4** | Remove the four T8 1.25 cm screws; keep them separate. | T8 | [C1] | Do not force a seized screw. |
| **5** | Split the case into upper and lower halves. The lower case holds the LED diffuser; the upper case holds the board and the rest of the internals. | Spudger / hands | [C1] | The microphone ribbon connects the halves. Stop before pulling the halves apart. |
| **6** | Inspect the microphone ribbon. It runs between the switch PCB and the CPU PCB. Do not tear it. | Visual | [C1] | A torn ribbon is a microphone failure; replacement is not documented here. |
| **7** | Remove the four T6 0.75 cm Torx screws that hold the CPU PCB. | T6 | [C1] | Support the board; do not let it hang from the ribbon. |
| **8** | Unclip the plastic retainer on the CPU PCB and slide the ribbon cable out. This reveals the speaker's metal housing. | Spudger / fingernail | [C1] | Do not pull the ribbon by the wires; release the retainer first. |
| **9** | Lift the CPU PCB enough to access the base-side pad matrix in the recess behind the rubber foot. Do not detach the board fully unless you need the speaker. | Hands / spudger | [C4] | The board may still be tethered; check for any remaining cable before lifting. |
| **10** | Clean the pad area with isopropyl alcohol and inspect for corrosion, solder-resist damage, or previous work. Photograph the matrix with a scale. | Swab, camera | [I] standard practice | If a pad is lifted or bridged, stop. |
| **11** | Optional, for speaker access: remove the four T8 1 cm screws around the metal housing, lift the top case, remove the four T5 1 cm speaker screws, and pull the two speaker cables off. | T8, T5 | [C2] | The speaker housing is metal; do not short it against the board. |
| **12** | Inspect the two PCB antennas and their mounting. Do not flex, detach, or probe them unless you have a replacement plan. | Visual | [C4] | Antenna damage can degrade Wi-Fi/Bluetooth; the connector type is unknown. |
| **13** | For reassembly, reverse the sequence: ribbon in the retainer, CPU PCB screws, case halves, T8 case screws, rubber foot. Test before the final adhesive press. | All | [C1] | Torque values and adhesive specs are unknown; snug, not overtight. |

### 11.3 Connector and cable disconnection order

Order matters because a cable can be torn by a board that moves before the cable is released.

1. **Microphone ribbon first.** After the case splits, release the plastic retainer and slide the ribbon out before lifting the CPU PCB **[C1]**. It is the most fragile connection in the sequence.
2. **Speaker cables second.** Only if removing the speaker: remove the T5 screws, then pull the two spade connectors straight off **[C2]**. Pull the connector, not the wire.
3. **Antennas last, and preferably never.** The community notes describe two PCB antennas but no connector **[C4]**. If soldered, desoldering them is a separate repair skill; if press-fit, the connector type is undocumented. Leave them alone unless you have a replacement.
4. **Power jack.** The adapter is external. There is no internal power connector to disconnect in the documented sequence; the board is powered through the case's DC jack. Do not attempt to power the board from the pads.

### 11.4 Hidden fasteners, adhesive, and clips

- **Rubber foot adhesive.** Adhesive-backed, covering the four T8 case screws **[C1]**; the only documented hidden-fastener cover. Reuse may work if the adhesive survives; replacement adhesive is not specified **[U]**.
- **Plastic ribbon retainer.** A clip on the CPU PCB holds the microphone ribbon **[C1]**. It is a clip, not a screw; prying the wrong way can crack it.
- **Case clips and diffuser.** The halves may have plastic clips beyond the screws, but the repair guide does not enumerate them **[C1][U]**. The lower case holds the LED diffuser, easy to scratch during the split **[C1]**.
- **Screw groups.** Four T8 1.25 cm case screws, four T6 0.75 cm CPU-PCB screws, four T8 1 cm housing screws, and four T5 1 cm speaker screws **[C1][C2]**. Keep them separate; a longer screw forced into a shorter hole can damage the board or case.
- **No documented hidden screws under the label.** If a half does not separate after the documented screws, stop and look for a clip or adhesive rather than forcing it **[U]**.

### 11.5 Risks to the board, ribbon, microphones, and antennas

| Risk | What happens | Prevention | Recovery |
| --- | --- | --- | --- |
| **Lifted test pad** | The gold pad separates from the PCB; the USB or UART connection is lost | Low-temperature soldering, thin wire, minimal dwell, strain relief | Repair needs a fine-tip rework station and a schematic; not documented here |
| **Bridged pads** | A solder bridge shorts two signals or a signal to power | Magnifier inspection, continuity check between adjacent pads, flux cleanup | Remove the bridge with solder wick; re-check before powering |
| **Torn microphone ribbon** | One or more microphones stop working; the assistant may not hear the wake word | Release the retainer before lifting the board; support the board | Ribbon replacement is not documented here; treat it as a parts-level repair |
| **Damaged LED diffuser** | The light ring looks uneven or dark | Do not pry against the lower case; lift the diffuser evenly | Cosmetic/functional repair; parts availability unknown |
| **Antenna damage** | Wi-Fi/Bluetooth range or stability degrades | Do not flex or detach the PCB antennas | Antenna replacement/connector type unknown |
| **Stripped screw** | The case or board cannot be secured | Correct bit size, firm downward pressure, no power tools | Extraction is a separate repair skill; avoid |
| **ESD damage** | Latent or immediate failure of an IC | ESD mat, wrist strap, avoid touching pins | Not recoverable by software |
| **Adhesive failure** | The rubber foot does not stay on | Clean surfaces, replacement adhesive, even pressure | Cosmetic, but it can expose the screws |

### 11.6 Reassembly

Reassembly is the reverse of the sequence, with three cautions:

- **Test before the final press.** After the ribbon is re-seated and the CPU PCB is screwed down, connect power and confirm the device boots, the microphones work, the ring is live, and the buttons respond. Do not press the rubber foot into place until the electrical checks pass.
- **Do not overtighten.** Torque values are not documented. Snug the screws in a cross pattern; stop if the plastic starts to deform.
- **Route the USB wires before closing.** If you soldered the leads, route them out through the recess, strain-relieve them, and make sure the case does not pinch them. A wire pinched between the case halves can short or break.

Reassembly checklist:

- [ ] Ribbon seated in the retainer, retainer clipped.
- [ ] CPU PCB screws in the correct holes, snug.
- [ ] Case halves aligned, no cable pinched.
- [ ] T8 case screws in the correct holes, snug.
- [ ] USB wires strain-relieved and insulated.
- [ ] Power-on test: boot, ring, microphones, buttons.
- [ ] Rubber foot reattached with fresh adhesive if needed.

---

## 12. Flashing sequences

Flashing is where the procedure becomes irreversible in practice. Up to here, a mistake costs time; from here, it can cost a device. The storage is NAND with UBI volumes, the bootloader is a FIT-verified U-Boot, and the USB path is a set of gold pads. The commands below are a sequence of gates, not a script to paste blindly. Where a detail is unknown or unverified, the text says so.

Evidence mix: 〔owner〕 transcript · 〔community〕 route · 〔unknown〕 preloader protocol.

### 12.1 Required tooling

| Tool / interface | Role | Status |
| --- | --- | --- |
| Linux x86-64 host | Build, hash, and drive the install | [C4][OR] |
| `adb` and `fastboot` | Device enumeration and recovery shell | [C4][OR] |
| `cdc_acm` kernel driver | Opens the preloader's USB serial interface | [OR] |
| udev rules for `0e8d:2000`, `1949:0660/0668`, `18d1:d001` | Device permissions | [OR] |
| Python 3.10+ and build inputs | Assemble/verify the bundle; the community route quotes ~50 GB | [C4][C7] |
| T8, T6, T5 Torx drivers | Case, CPU PCB, speaker | [C1][C2] |
| Soldering iron, flux, 26–30 AWG wire, USB breakout | USB data/ground connection | [C4] |
| Power control | Catching the preloader window | [OR][C4] |
| `sha256sum` | Every image, every readback | [OR] |
| A verified backup and a recovery plan | The only way back | [OR][C4] |

### 12.2 Image preparation

1. **Acquire and verify the stock OTA** as described in §4; no unpinned image.
2. **Extract and hash** every image, and check sizes against the manifest — an unexpected size is a warning, not a rounding error.
3. **Build or obtain the bundle** (loader, recovery, boot, system images, and manifest). The owner's builder checks the image set, hashes, sizes, magic bytes, and the stock A boot image against the installer's format contract **[C7]**.
4. **Confirm the recovery image.** The installer should reject a mismatched or damaged recovery before the system is repacked **[C7]**.
5. **Record the bundle hash**, the reference for install and recovery, and keep the stock images: if the bundle is wrong they are the fallback, and if the backup is wrong they are the only other path.

### 12.3 Serial and UART setup

There are two different "serial" things here, and conflating them is a common error.

| Interface | What it is | How to use it | Status |
| --- | --- | --- | --- |
| **Preloader USB serial** | A USB CDC-ACM device exposed by the preloader, vendor/product ID `0E8D:2000` | Host loads `cdc_acm`; the installer opens the port and uploads the loader during the power-on window | [C4][OR] |
| **J9 UART** | A claimed 2-wire UART on pads 1 (RX?) and 2 (TX?) | A 1.8 V-level USB-UART adapter, ground on pad 5, a known baud rate | [C3][U] |

The preloader's "serial" is not the J9 UART; it is a USB device that presents a serial interface. The owner's notes call the BL2 upload path serial because the host opens a serial port, not because the J9 pads are involved **[OR]**. The install works without ever connecting a UART adapter to pads 1 and 2, and a UART adapter there does not replace the preloader route.

**Preloader setup.** Confirm `cdc_acm`; the owner's notes describe a host where the module was missing and the listener had no port to open, and loading the matching module fixed it **[OR]**. Install the udev rules and confirm group permissions (the owner uses `plugdev`, and a login session created before the group change can still fail the supplementary-group check) **[OR]**. Connect data and ground only. Start the listener before power-on, watch for `0E8D:2000` in `lsusb`, and if the port appears but the upload fails, re-check the loader and wiring rather than power-cycling a suspected bridge.

**J9 UART.** No verified procedure exists: the pin claim is community-sourced, the baud rate unknown, and no console capture published **[C3][U]**. If you attempt it, use a 1.8 V-level adapter, ground on pad 5, and a scope to confirm the signal before connecting a receiver. Treat it as an experiment, not a recovery path.

### 12.4 JTAG setup

**Unknown / unverified.** No public source identifies a JTAG header, an IDCODE, a pinout, or a working procedure for this device **[U]**. The J9 pads are not established as JTAG. Do not assume a cluster of pads near the SoC is a JTAG header; a wrong assumption can short a power rail. A JTAG recovery would require, at minimum, a confirmed TAP, a known voltage, a known pinout, and a toolchain that supports the SoC. None are documented here.

### 12.5 Boot select configuration

| Boot mode | How to select it | What appears | Status |
| --- | --- | --- | --- |
| **Normal boot** | Power on without holding a button | The stored boot chain; slot A normally | [C4][OR] |
| **Fastboot** | Hold the action button (the circle) while powering on | `fastboot devices` shows the USB serial | [C4][OR] |
| **Slot B recovery** | Hold Volume Up (`+`) while powering on, after the recovery is installed | The recovery environment enumerates over adb | [C4][OR] |
| **Preloader window** | Power on while the host listener is open | `0E8D:2000` USB serial device for roughly 45–50 seconds | [C4][OR] |
| **Test-point boot strap** | Not documented | Not documented | [U] |

The button-based modes are the documented boot selection. There is no verified test-point strap. If a forum post claims one, treat it as a hypothesis until it is measured and reproduced.

### 12.6 NAND and UBI access method

The device exposes no eMMC block device and no GPT. The route writes UBI volumes from the recovery environment and uses raw-MTD tools for the `brhgptlk` partitions **[C4][OR]**.

| Target | Access method | Tool | Verification | Status |
| --- | --- | --- | --- | --- |
| `system_a` | UBI volume write | Recovery/installer | Readback + SHA-256 | [OR] |
| `boot_a`, `boot_b` | UBI volume write | Recovery/installer | Readback + SHA-256 | [OR] |
| `uboot_a`, `uboot_b` | UBI volume write | Recovery/installer | Readback + SHA-256 | [OR] |
| `misc` | UBI volume write / backup | Recovery/installer | Readback + SHA-256 | [OR] |
| `tee1`, `tee2`, `scp_a/b`, `mcupm_a/b` | Protected-volume write during the 8349 upgrade | Recovery/installer | Readback + SHA-256 | [OR] |
| `brhgptlk_0..3` | Raw MTD write, not UBI | `dump_image` / `flash_image` from recovery | Dump back and compare the image's own 249,856 bytes | [OR] |

**Do not use a generic wipe, format, or ZIP-flash menu on this NAND.** The community notes are explicit that generic recovery operations are unsafe on this layout **[C4][OR]**. The correct operation is a targeted write to a named volume, followed by a readback and a hash comparison.

### 12.7 Command sequence

The sequence is the install in executable order, with placeholders for paths, serials, and project-specific binaries. "Observed" commands appear in the owner's transcript or notes; "standard" commands are ordinary host tools; "shape only" is the installer's invocation shape, not a promise that the flags are current.

```sh
# 0. Host checks (standard)
uname -m                      # expect x86_64
lsusb                         # look for 0e8d:2000 during the preloader window
sha256sum <ota-file>          # compare with the pinned hash

# 1. Solder the USB leads (bench step; no command)
#    GND -> pad 5 (centre)
#    D-  -> pad 8 (below GND)
#    D+  -> pad 7 (corner left of D-)
#    Leave +5 V disconnected and insulated.

# 2. Fastboot identity (observed)
#    Hold the action button while powering on.
fastboot devices               # expect the unit's USB serial

# 3. Preloader cycle 1 (observed shape)
#    Start the installer so it is listening before power-on.
<installer> unlock --device cannoli \
  --bundle <bundle-dir> \
  --serial <usb-serial> \
  --backup <backup-dir>
# The installer prints its own prompts. Follow them; do not paste a serial
# from this document.

# 4. Recovery and backup (observed output; commands are installer-driven)
adb devices                    # expect the recovery device
# The installer backs up system_a, boot_a, uboot_a, boot_b, uboot_b, misc
# and verifies each hash.

# 5. Slot A write (observed output; installer-driven)
#    system_a, boot_a, uboot_a are written and read back.
#    Stop on the first mismatch.

# 6. Preloader cycle 2 (observed shape)
#    The installer loads the slot A selection and verifies the RAM fastboot
#    identity again.

# 7. Verification (standard)
adb devices
adb shell id                   # expect a uid 0 identity
adb shell getenforce           # expect Enforcing
adb shell getprop ro.product.device   # expect cannoli

# 8. Ring fix, only if the ring is dark on a launch-BL2 unit (observed)
#    From recovery, per partition 0..3:
#    adb push brhgptlk_N.img /tmp/brhgptlk_N.img
#    adb shell "dump_image brhgptlk_N /tmp/before_N"
#    adb pull /tmp/before_N <backup>/brhgptlk_N-launch.bin
#    adb shell "flash_image brhgptlk_N /tmp/brhgptlk_N.img"
#    adb shell "dump_image brhgptlk_N /tmp/after_N"
#    Compare the first 249856 bytes; stop on mismatch.
```

Three cautions about the block:

- **The installer's exact syntax is project-specific.** The shape matches the owner's transcript, but the binary, flags, and output can change; check the project documentation at the revision you use.
- **The serial is an identifier.** Do not publish it, paste it into a public log, or commit it; §12.8 omits it.
- **The `brhgptlk` block is raw MTD, not UBI.** Only the image's own 249,856 bytes are hashed; `flash_image` zero-fills the rest of the erase block, so a full-partition hash will not match, and that is expected **[OR]**.

### 12.8 Expected console output

The owner's transcript contains the following messages, with the installer name, serial, paths, and project-specific identifiers removed. This is observed output from one install, not a guaranteed template **[OR]**.

```text
Loading <loader> into RAM
Listener ready. Connect Echo power now.

✅ RAM fastboot identity verified

Waiting for slot B recovery
Checking firmware prerequisites and recovery slot B
Backing up system_a to the host

✅ system_a backup verified

Backing up boot_a to the host

✅ boot_a backup verified

Backing up uboot_a to the host

✅ uboot_a backup verified

Backing up boot_b to the host

✅ boot_b backup verified

Backing up uboot_b to the host

✅ uboot_b backup verified

Backing up misc to the host

✅ misc backup verified
✅ Writing and verifying system_a
✅ Writing and verifying boot_a
✅ Writing and verifying uboot_a

Loading <loader-a> into RAM
Listener ready. Connect Echo power now.

✅ RAM fastboot identity verified
✅ Rooted on slot A; hold Volume Up at power-on for recovery
```

What to read in that transcript:

- **"RAM fastboot identity verified"** means the loader runs from RAM and the host is talking to the right device; if it is absent, nothing was written.
- **"Checking firmware prerequisites"** is the gate that fails on factory-fresh units; a failure here is informational, not a brick.
- **"Backing up ... verified"** matters most: a backup line without verification is not a backup.
- **"Writing and verifying ..."** is the write gate; a check mark without a readback hash is weaker than it looks.
- **"Rooted on slot A"** is the install's success message, not a security audit; verify §7.5.

The transcript is an observed excerpt, not a template. The installer's name, USB serial, paths, and the recovery environment's project name have been removed or generalized; `<loader>` and `<loader-a>` are placeholders. Compare the gates and the readback verification, not the exact wording.

### 12.9 Timeouts and failure handling

| Symptom | Likely cause | Action | Stop condition |
| --- | --- | --- | --- |
| No preloader device in the window | Late listener; `cdc_acm` missing; wrong cable or pads; no power cycle | Re-check driver and wiring; listen before power-on; retry | Two hosts and cables fail |
| Preloader appears, upload fails | Wrong loader; protocol mismatch; permissions | Re-check loader and udev; retry once | Repeated failure with a verified loader |
| Fastboot does not enumerate | Loader did not jump; marginal wiring | Re-seat and retry; do not re-solder while powered | The loader never runs |
| Prerequisite gate fails | Launch firmware, not 8349 | Complete the 8349 upgrade, then rerun | The upgrade itself fails |
| Backup hash mismatch | Bad cable, read, or image | Re-read; if it still mismatches, stop | The backup cannot be verified |
| Readback mismatch | Bad image, bad NAND block, power instability | Stop; restore from backup; do not write the next volume | The same volume fails twice |
| Boot loop after write | Verity, policy, or boot image mismatch | Restore slot A; re-derive the image | No boot after a verified restore |
| Ring dark after successful boot | Launch BL2 starves the 8349 SCP | Apply the `brhgptlk` fix with backups | A readback mismatch in the ring fix |
| OTA starts after install | OTA autostart not disabled | Re-apply suppression; keep the unit offline | The unit updates past 8349 |

### 12.10 Partition selection and write order

| Order | Volume | Source | Why this order | Verification |
| --- | --- | --- | --- | --- |
| 1 | `boot_b` (recovery) | Recovery image from the bundle | Gives a recovery environment before slot A is touched | Readback + SHA-256; recovery enumerates |
| 2 | `system_a` | Rooted system image | The largest write; do it while the recovery is known good | Readback + SHA-256 |
| 3 | `boot_a` | Rooted kernel FIT | The boot path for slot A | Readback + SHA-256 |
| 4 | `uboot_a` | Patched U-Boot FIT | The loader that boots slot A | Readback + SHA-256 |
| 5 | `misc` | Backup/restore as needed | Boot-control state; handle with care | Readback + SHA-256 |
| 6 | `brhgptlk_0..3` | 8349 raw-MTD images, only for the ring fix | Raw MTD, separate tool, separate verification | Compare the image's 249,856 bytes |

### 12.11 Erase and format steps

**There are no generic erase or format steps in this procedure.** Do not run `fastboot -w`, a recovery "wipe data/factory reset," a "format system," or a ZIP flash on this NAND **[C4][OR]**. The installer writes named volumes; the raw-MTD ring fix uses `flash_image` on a named partition. If a guide tells you to wipe or format, it is not this guide, and the NAND layout may not survive it.

> [!CAUTION]
> No wipe, no format, no ZIP flash. On this NAND layout those operations destroy boot-control state and can leave both slots unreachable. Write named volumes and verify them.

### 12.12 Verification steps

- **Hash every image before writing and every readback after.** A write is not verified until the device returns the same bytes.
- **Verify the backup by re-reading it.** A backup file that has never been re-read is a hope.
- **Verify boot indicators and the recovery path.** `adb devices`, `adb shell id`, `getenforce`, `ro.product.device`, ring, mute, volume; then boot slot B, catch the preloader window, restore a non-critical volume.
- **Repeat cold boots.** Power-cycle at least twice with USB disconnected before declaring success, and record the transcript, hashes, photos, and build identifiers.

### 12.13 Boot behaviour and what to do if the device does not boot

**Expected first boot.** Slot A boots, the ring lights, USB adb enumerates, and Home Assistant can discover the ESPHome device. The first boot may take longer than normal; do not power-cycle during it unless the §13.2 tree says to.

**If it does not boot:** check enumeration before touching anything (`lsusb` for `0e8d:2000`, `fastboot devices` with the action button, Volume Up for recovery); use the outermost working layer (preloader, then slot B, then slot A restore); restore rather than improvise; and record the exact enumeration behaviour and the last successful step.

### 12.14 What remains unknown in the flashing procedure

The preloader's authentication behaviour is unknown **[U]**; the exact D7/D5 protocol is not reproduced **[C4][U]**; the J9 UART parameters are unverified **[C3][U]**; no JTAG procedure exists **[U]**; the retail board-revision mapping is unknown **[C4][U]**; and a complete stock restore is not documented, because the backup is partial and the eFuse is one-way **[OR][U]**.

---

## 13. Recovery procedure

A recovery procedure is a promise that a mistake is survivable. The promise is only as good as its outermost layer. On this device, the outermost software layer is the preloader's USB serial window; the next is the slot B recovery environment; the innermost is the host backup. If all three fail, the honest answer is that the remaining options are hardware-level and undocumented.

Evidence mix: 〔community〕 unbrick route · 〔owner〕 assets · 〔inferred〕 layer model · 〔unknown〕 JTAG/stock restore.

### 13.1 Bricked-device symptoms

"Bricked" is not a diagnosis. The table separates the layers so the recovery action matches the failure.

| Symptom | What still works | Most likely layer | First action |
| --- | --- | --- | --- |
| No LED, sound, USB, or heat | Nothing observable | Power adapter, cable, or hardware | Try known-good adapter and cable; if still nothing, stop |
| USB appears briefly, then disappears | Preloader enumerates | Preloader/boot chain | Catch the `0E8D:2000` window with a listener already running |
| Fastboot enumerates with the action button | Preloader and loader | Boot chain / slot A | Use fastboot/recovery to inspect and restore |
| Volume Up reaches recovery | Slot B recovery | Slot A system/boot | Back up, restore slot A, verify |
| Boots, `adb devices` empty | Kernel and system partly | adb configuration or USB | Check adb settings; try a known-good cable/host |
| Boots, ring dark | Kernel and system; SCP/LED manager | `brhgptlk`/SCP | Apply the raw-MTD ring fix on a launch-BL2 unit |
| Boots, Home Assistant cannot discover it | Network/payload | Payload or Wi-Fi | Check Wi-Fi, ESPHome service, HA adoption |
| Boot loop | Bootloader/kernel | Boot image, verity, policy | Restore slot A; do not keep power-cycling |
| Intercom call stays non-idle | Device and payload up | Payload/session | End Drop In on both, verify idle, restart |

The last row matters: not every "the device is broken" report is a flash failure. The publication's stale-session guidance is payload-level recovery, not a reflash **[C9][OR]**. Treating a stale call as a brick invites unnecessary writes.

### 13.2 Recovery decision tree

```text
Device does not behave
│
├─ Is the adapter/cable known good?
│   ├─ No → replace, retest. Stop if still dead.
│   └─ Yes ↓
│
├─ Does lsusb show 0e8d:2000 during the power-on window?
│   ├─ Yes → PRELOADER ROUTE
│   │        load loader into RAM → fastboot/recovery
│   │        → backup/restore → verify → cold boot
│   └─ No ↓
│
├─ Does the action button at power-on show fastboot?
│   ├─ Yes → FASTBOOT ROUTE
│   │        inspect volumes → restore slot A / reflash
│   └─ No ↓
│
├─ Does Volume Up at power-on reach recovery (adb shows recovery)?
│   ├─ Yes → RECOVERY ROUTE
│   │        backup → restore slot A → ring fix if needed
│   └─ No ↓
│
├─ Does the device boot but fail a service?
│   ├─ No adb → check adb config/cable/host; try another host
│   ├─ No ring → check BL2/SCP; apply brhgptlk fix with backups
│   ├─ No HA → check Wi-Fi, payload, adoption
│   └─ Boot loop → restore slot A; verify boot image and policy
│
└─ None of the above
    → Document enumeration behavior on two hosts/cables
    → UART recovery: unknown / unverified
    → JTAG recovery: unknown / unverified
    → Treat as hardware or undocumented preloader failure
```

The tree is ordered by the outermost working layer: preloader first because it depends least on the written system, fastboot and recovery next because they depend on a loader or recovery image that may itself be broken, service checks last because they assume the device boots.

**Boot-select reset.** The documented boot-select controls are the action button (fastboot), Volume Up (slot B recovery after the install), and the preloader window. The `misc` volume is associated with boot control, but its exact contents and a safe reset procedure are not documented **[OR][U]**. Do not write `misc` speculatively; a bad boot-control write can make both slots unreachable. If a boot selection is stuck, the preloader route is the safer reset, not a blind `misc` write.

### 13.3 Preloader recovery

**What it recovers.** A device whose slot A, slot B, or boot selection is broken, as long as the preloader enumerates and accepts the uploaded loader. This is the community route's unbrick path: preloader → RAM loader → fastboot/recovery → slot B → slot A restore **[C4][OR]**. It is not a vendor service procedure.

**Procedure.** Power off and unplug; confirm the USB leads are intact and unbridged, with no +5 V; start the listener before power-on, with `cdc_acm` loaded; watch for `0E8D:2000` (roughly 45–50 seconds) **[C4][OR]**; upload and jump to the loader using the project's installer, never an invented byte sequence; confirm the RAM fastboot identity; boot recovery, verify `adb devices`, inspect before writing; restore only the known-bad volumes; verify each readback; reboot and validate with §13.8.

**What can go wrong.** The listener misses the window, the host lacks the driver, the wiring is marginal, the loader is wrong for the build, or the preloader rejects the jump. Each leaves the device unchanged if nothing was written. If the preloader stops enumerating after a failed attempt, treat it as a hardware or preloader-level failure and stop.

### 13.4 Slot B recovery

**What it recovers.** A device whose slot A system, boot, or U-Boot is corrupt but whose slot B recovery is intact. It is also the environment for the `brhgptlk` ring fix **[C4][OR]**.

**Procedure.** Power off, hold Volume Up while powering on, and confirm `adb devices` shows recovery. Back up any volume you are about to change; if the backup cannot be verified, stop. Restore `system_a`, `boot_a`, or `uboot_a` from the verified backup or bundle. For the ring fix, process `brhgptlk_0..3` one at a time: dump the launch copy, flash the 8349 image, dump it back, and compare the image's own 249,856 bytes, stopping on a mismatch **[OR]**. Reboot and validate. No generic wipe, format, or ZIP-flash menu on this NAND **[C4][OR]**.

**What can go wrong.** A corrupt recovery, a bad backup, a readback mismatch, or a wrong ring partition. A readback mismatch is a stop condition, not a retry signal; the launch copy is the way back for the ring partitions, so keep it.

### 13.5 UART recovery

**Status: unknown / unverified.** The UART claim is community-sourced, the pins are claimed but not confirmed by a console capture, and the baud rate is unknown **[C3][U]**. No published procedure exists for using UART to recover this device.

**What would make it a recovery path:**

- A confirmed pinout for TX, RX, and ground, verified with a scope.
- A confirmed logic level (1.8 V is inferred from the ~1.79 V readings) and a level shifter.
- A confirmed baud rate and console configuration.
- Confirmed boot-stage output, including whether the preloader or U-Boot prints anything useful.
- A confirmed command interface, if any, and a way to interrupt boot.
- A second unit to test on, because a wrong guess can damage the only device.

Until those exist, UART is a research interface, not a recovery interface. Do not plan an unbrick around it.

### 13.6 JTAG recovery

**Status: unknown / unverified.** No public source identifies a JTAG header, an IDCODE, a pinout, or a toolchain for this device **[U]**. The J9 pads are not established as JTAG. A JTAG recovery would require a confirmed test access port, a known voltage, a known pinout, and a debugger that supports the MT8519. None are documented here.

The absence of a documented JTAG path is not proof that JTAG is disabled. It is proof that this write-up cannot offer a JTAG recovery procedure. A reader with the equipment and the board should treat the search as a separate research project, not a step in this chain.

### 13.7 Re-flashing and stock restore

**Slot A restore.** The owner's notes say slot A alone can be restored from the host backup with the bundle and the unit's serial **[C4][OR]**. This is the most practical recovery for a bad system, boot, or U-Boot write. Verify the backup and bundle before writing.

**Ring fix.** On a launch-BL2 unit, the 8349 SCP firmware may not start, leaving the ring dark. The fix is a raw-MTD write of `brhgptlk_0..3` from the 8349 OTA, with a launch-copy backup and a readback comparison for each partition **[OR]**. This is a repair, not a stock restore.

**Full stock restore: unknown / not documented.** The backup covers `system_a`, `boot_a`, `uboot_a`, `boot_b`, `uboot_b`, and `misc`, but not the original slot B images or boot selection **[C4][OR]**, and the anti-rollback eFuse may prevent a downgrade **[OR]**. A user-interface "factory reset" resets user data, not the boot chain.

> [!WARNING]
> Do not promise a complete stock restore you cannot deliver. The evidence supports a slot A restore, a ring repair, and a preloader unbrick. It does not support returning the boot chain to its factory state.

**What about the vendor's recovery image?** No standalone recovery image or download page for this model was found in Amazon's public support material **[O4][U]**. The community route brings its own recovery. If you did not bring one, you do not have one.

### 13.8 Validation and stability

Recovery is not complete when the device boots once. It is complete when the device boots repeatedly, the restored volumes verify, and the service-level checks pass.

| Check | How | Pass condition | Status |
| --- | --- | --- | --- |
| Cold boot 1 | Power off, unplug, wait, power on | Boots to slot A without intervention | [OR] |
| Cold boot 2 | Repeat | Same result | [OR] |
| USB adb | `adb devices` | Device enumerates | [OR] |
| Privileged shell | `adb shell id` | uid 0 | [OR] |
| SELinux | `adb shell getenforce` | `Enforcing` | [OR] |
| Product identity | `adb shell getprop ro.product.device` | `cannoli` | [C4] |
| Ring | Visual | Live, not dark | [OR] |
| Mute button | Physical | Mutes/unmutes | [O1] for the control; [OR] for the unit |
| Volume | Physical | Responds | [OR] |
| Recovery | Volume Up at power-on | Recovery enumerates | [C4][OR] |
| Backup re-read | Hash the backup files | Match the manifest | [OR] |
| Home Assistant | ESPHome discovery | Device appears and can be adopted | [C9][OR] |

No formal reliability benchmark exists for this device or route; the owner's two units and community reports are the evidence, and "stable" means "survives repeated cold boots and the listed checks," not "passed a soak test."

### 13.9 Recovery checklist

- [ ] Symptom classified by layer (power, preloader, fastboot, recovery, system, payload).
- [ ] Adapter and cable known good.
- [ ] USB wiring intact; no +5 V; no bridge.
- [ ] Preloader window attempted with a listener already running.
- [ ] `cdc_acm` loaded; udev permissions correct.
- [ ] Recovery environment reachable.
- [ ] Backup verified before any write.
- [ ] Only the known-bad volume written.
- [ ] Readback hash matches.
- [ ] Ring fix applied one partition at a time, with launch copies.
- [ ] Cold boot repeated at least twice.
- [ ] Service checks pass.
- [ ] Failure and recovery recorded for the next reviewer.

### 13.10 What to record

A recovery record should answer: what was the last known good state (build, slot, hashes); what changed immediately before the failure; which layer still enumerates; what was written, in what order, with what verification; what was restored, from which backup, with what hashes; and what remains unknown or unrecoverable. That record is more valuable than a photo of a working LED ring — it is the difference between a recovery and a lucky reboot.

---

## 14. Red-team validation checklist

The checklist is written to be used, not admired. Each item has a pass condition and an evidence label. An item that cannot be verified is marked unknown, not skipped.

### 14.1 Identity and provenance

- [ ] **Model confirmed.** Echo Dot (5th generation), C2N6L4, `cannoli`; label/FCC/product page agree. **[O5][O1][C4]**
- [ ] **Board revision noted.** Photograph the silkscreen/label; record any revision marking. **[C4][U]**
- [ ] **Stock build confirmed.** 8349, or the documented upgrade path completed. **[C4][OR]**
- [ ] **Firmware source recorded.** Retrieval time, mirror, expected hash. **[OR]**
- [ ] **OTA hash verified.** Full SHA-256 match, not a prefix. **[OR]**
- [ ] **Every image hashed.** Boot, uboot, system, tee, scp, mcupm, brhgptlk. **[OR]**
- [ ] **Manifest stored offline.** Hashes and sizes; no serials/MACs. **[OR][I]**
- [ ] **Custom firmware generic only.** No URL, repo, release, or image link in the document. **[I]**

### 14.2 Board and wiring

- [ ] **Board photographed.** Base side, component side, matrix macro, pad A/TM52, ribbon, speaker, power jack — the provided J9 shot covers only part of the first item. **[I][OR]**
- [ ] **Orientation reference recorded.** `FLEX SIDE` visible; scale in frame. **[C4]**
- [ ] **Board photograph labelled.** Pads, connectors, orientation, and status classes marked on the image. **[I]**
- [ ] **Pad functions marked.** Documented, inferred, unknown, per the §8 table. **[C3][C4][I]**
- [ ] **Wiring diagram followed.** GND pad 5, D− pad 8, D+ pad 7; +5 V disconnected and insulated. **[C4][OR]**
- [ ] **Continuity checked.** Intended pad, no bridge to adjacent pads. **[I]**
- [ ] **UART claim treated as a hypothesis.** 1.8 V-level adapter, no VCC, no reliance for recovery. **[C3][U]**
- [ ] **Pad 6 treated as power.** No logic adapter, no 5 V, no continuity mode while powered. **[C3]**

### 14.3 Flashing

- [ ] **Boot mode documented.** Action button → fastboot; Volume Up → recovery; preloader window. **[C4][OR]**
- [ ] **USB serial recorded, not published.** **[OR]**
- [ ] **Backup created and verified.** `system_a`, `boot_a`, `uboot_a`, `boot_b`, `uboot_b`, `misc`. **[OR]**
- [ ] **Recovery written first.** Slot B recovery verified before slot A. **[OR]**
- [ ] **Slot A write order recorded.** `system_a`, `boot_a`, `uboot_a`. **[OR]**
- [ ] **Every write read back.** Hash match; stop on mismatch. **[OR]**
- [ ] **No generic wipe/format/ZIP** — only named-volume writes. **[C4][OR]**
- [ ] **Command sequence recorded.** Installer shape, flags, and output. **[OR]**
- [ ] **Expected output captured**, with serials and paths removed. **[OR]**

### 14.4 Recovery

- [ ] **Recovery path tested.** Preloader, slot B, slot A restore. **[OR]**
- [ ] **Cold boot repeated.** At least twice, with USB disconnected. **[I]**
- [ ] **Root adb verified.** `adb devices`, `adb shell id`. **[OR]**
- [ ] **SELinux verified.** `getenforce` plus the root-domain behaviour. **[OR][C7]**
- [ ] **OTA autostart verified.** Disabled, as documented by the build. **[C7][OR]**
- [ ] **Ring verified.** Live; or the `brhgptlk` fix applied with launch copies. **[OR]**
- [ ] **Mute and volume verified.** Physical controls work. **[O1][OR]**
- [ ] **Home Assistant adoption verified.** ESPHome discovery and adoption. **[C9][OR]**

### 14.5 Security and honesty

- [ ] **Bypass explained.** Which check, which mechanism, which residual risk. **[O6][C4][OR]**
- [ ] **Anti-rollback disclosed.** eFuse one-way; no downgrade promise. **[OR]**
- [ ] **Signature-pass paradox disclosed.** Signed bytes can verify over patched code. **[O6][C4]**
- [ ] **Unknowns listed.** UART, JTAG, preloader auth, board revision, full restore. **[U]**
- [ ] **Conflicts disclosed.** 12 V vs 15 V; T8/T6/T5; J9 claims; commit title vs owner report. **[C3][C5][O8]**
- [ ] **Owner-reported facts labelled.** Intercom findings not inflated into test results. **[C9][OR]**
- [ ] **Privacy redaction.** No serials, MACs, tokens, account data, or room details. **[C9][OR]**
- [ ] **Legal/terms acknowledged.** Official terms and warranty consequences stated. **[O2][O3]**
- [ ] **No GitHub writes.** No commit, push, PR, issue, comment, or release. **[I]**

### 14.6 Stop conditions

Stop the validation, and do not sign off, if any of the following is true:

- A hash mismatch is unexplained.
- A write was not read back.
- The backup has never been restored or re-read.
- The recovery path has never been exercised.
- The device boots only once.
- A pad is lifted, bridged, or heat-damaged.
- The preloader no longer enumerates.
- The anti-rollback state is unknown and the plan depends on a downgrade.
- The document contains a custom-firmware URL or a direct download reference.
- An owner-reported finding has been presented as a test result.

---

## 15. Source handling and citations

A citation is a promise about where a claim came from, not a promise that the claim is true. The register below gives each source an ID, a type, a link where one is permitted, what it supports, and what it cannot support. The rest of the section shows the labels at work, records the contradictions, and explains what the publication's git history changes about the reading.

### 15.1 Source register

| ID | Source | Type | Link | What it supports | What it cannot support |
| --- | --- | --- | --- | --- | --- |
| **O1** | Amazon product page, Echo Dot (5th generation, 2022 release) | Official | [amazon.co.uk/dp/B09B9615X2](https://www.amazon.co.uk/dp/B09B9615X2) | Model positioning, mic-off button, wake-word/streaming privacy features, Wi-Fi/Bluetooth, 15 W adapter class | Boot chain, pinout, flashing, recovery, board layout |
| **O2** | Alexa Terms of Use | Official | [amazon.com/gp/help/customer/display.html?nodeId=201809740](https://www.amazon.com/gp/help/customer/display.html?nodeId=201809740) | Software definition; reverse-engineering and circumvention restrictions | Technical procedure; whether a specific personal modification is lawful |
| **O3** | Alexa and Amazon Devices Acceptable Use Policy | Official | [amazon.com/gp/help/customer/display.html?nodeId=TTFAPMmEqemeDWZaWf](https://www.amazon.com/gp/help/customer/display.html?nodeId=TTFAPMmEqemeDWZaWf) | "No Circumvention" clause; security and intended-functionality restrictions | Technical detail; legal advice |
| **O4** | Alexa Device Software Versions | Official | [amazon.com/gp/help/customer/display.html?nodeId=GMB5FVUB6REAVTXY](https://www.amazon.com/gp/help/customer/display.html?nodeId=GMB5FVUB6REAVTXY) | Automatic updates while connected; per-device version listing | A downloadable image, checksum, recovery image, or bootloader procedure |
| **O5** | FCC ID `2A4DH-0821` filing (model C2N6L4) | Official regulatory filing, third-party mirror | [fccid.io/2A4DH-0821](https://fccid.io/2A4DH-0821) | Model identity; internal/external photo exhibits; confidentiality of schematics, BOM, software-security description | A service manual, pinout, firmware, or repair procedure |
| **O6** | NVD, CVE-2026-46728 | Official vulnerability record | [nvd.nist.gov/vuln/detail/CVE-2026-46728](https://nvd.nist.gov/vuln/detail/CVE-2026-46728) | U-Boot before 2026.04 allows FIT signature bypass because `hashed-nodes` is omitted from a hash | Device-specific exploitation; whether this unit is vulnerable; a full exploit |
| **O7** | Debian u-boot patch for CVE-2026-46728 | Upstream/distro patch | [sources.debian.org/.../CVE-2026-46728-3.patch](https://sources.debian.org/src/u-boot/2025.01-3%2Bdeb13u1/debian/patches/CVE-2026-46728-3.patch) | The intended fix: rebuild the signed-node list instead of trusting `hashed-nodes` | A device-specific test; proof that Amazon backported it |
| **O8** | Publication git history, `DreamMakers2/AmazonEcho5-Intercom` | Official repository metadata (full clone/dossier) | [github.com/DreamMakers2/AmazonEcho5-Intercom](https://github.com/DreamMakers2/AmazonEcho5-Intercom) | Five commits, hashes, timestamps, file evolution, tip `333bfd0` | Hardware behaviour; test results; the owner's unpublished notes |
| **C1** | iFixit, Echo Dot 5th Generation Motherboard Replacement | Community repair guide | [ifixit.com/.../168416](https://www.ifixit.com/Guide/Amazon+Echo+Dot+5th+Generation+Motherboard+Replacement/168416) | Rubber foot, four T8 1.25 cm case screws, case split, microphone ribbon, four T6 0.75 cm CPU-PCB screws, retainer | Board revision mapping; torque; adhesive spec; electrical function |
| **C2** | iFixit, Echo Dot 5th Generation Speaker Replacement | Community repair guide | [ifixit.com/.../168415](https://www.ifixit.com/Guide/Amazon+Echo+Dot+5th+Generation+Speaker+Replacement/168415) | Four T8 1 cm housing screws; four T5 1 cm speaker screws; two speaker cables; speaker access | Pinout; boot chain; flashing |
| **C3** | Home Assistant community thread, "De-Amazonizing an Echo Dot 5th Generation..." | Community forum thread | [community.home-assistant.io/t/.../726094](https://community.home-assistant.io/t/de-amazonizing-an-echo-dot-5th-generation-for-use-as-a-wyoming-satellite-and-multiroom-speaker-in-home-assistant/726094) | J9 3 × 3 description; voltage/resistance measurements (self-flagged AI-generated, low confidence); UART and USB pin claims; one success report | A verified pinout; a UART console capture; controlled reproduction; a security proof |
| **C4** | Community device notes for `cannoli` (Echo Dot 5) | Community project documentation | URL withheld under §16; retrieved 2026-12-06 | Boot-chain table; NAND/UBI volume set; USB pad mapping; 3 × 3 matrix; board-revision configs; route description | Vendor authority; independent replication; a schematic substitute; a UART console |
| **C5** | Pallav Aggarwal, "Inside the Amazon Echo Dot (5 Gen): A Complete Teardown" | Independent teardown | [pallavaggarwal.in/.../amazon-echo-dot-5gen-teardown](https://pallavaggarwal.in/2023/11/07/amazon-echo-dot-5gen-teardown/) | MT8519BAAV; NW942 NAND; 12 V, 1.25 A, 15 W adapter; board photographs, including the teardown image credited in Photograph 1 | Pinout; boot chain; firmware; recovery |
| **C6** | Owner's local install runbook (`docs/install/cannoli-2x-runbook.md`) | Owner-reported, unpublished | Local workspace only | Install sequence; host prerequisites; both units installed 2026-11-28; eFuse burn; ring fix; root adb; SELinux state | Independent verification; a vendor procedure; a public citation |
| **C7** | Owner's local builder notes (`tools/...`, unpublished) | Owner-reported, unpublished | Local workspace only | Stock repack; image set; signature/verity/policy patches; keyless adb; OTA autostart off; validation notes | A vendor procedure; a public citation; independent test |
| **C8** | Owner's local install transcripts (`logs/...`) | Owner-reported, unpublished | Local workspace only | Observed installer output; backup/write/verify sequence; two power cycles; success message | A guaranteed output; a test report; a public citation |
| **C9** | Publication `README.md`, `docs/hardware-retrospective.md`, `docs/settings.md`, `docs/troubleshooting.md`, `automations/echo_intercom.yaml` | Owner-reported, published | [github.com/DreamMakers2/AmazonEcho5-Intercom](https://github.com/DreamMakers2/AmazonEcho5-Intercom) | Intercom use case; owner-reported findings; experimental status; settings; stale-session guidance; voice hang-up; Pryon burst; retrospective scope | Hardware preparation; pinout; flashing; recovery; independent reliability data |
| **C10** | ACM WiSec 2021, "Amazon Echo Dot or the reverberating secrets of IoT devices" | Academic/community research, older Echo Dot generation | [dl.acm.org/doi/10.1145/3448300.3467820](https://dl.acm.org/doi/10.1145/3448300.3467820) | Older Echo Dot flash retained data after factory reset; a resale/data-remanence caution | 5th-generation behaviour; a secure-erase procedure; a guarantee for this model |

**A note on C4.** The community device notes are the richest public description of this device's boot chain and pad matrix. They are also a project document, not a vendor manual. The document does not link to them because §16 forbids repository and release links to the custom firmware; it cites them by description and retrieval date. Where the same facts appear in C3, the forum thread is the public link. Where they do not, the claim is marked community-sourced and unlinked — a deliberate limit on reproducibility: a reader who wants the original must find the project through its own chain of custody, not through a URL here.

**A note on O5.** The FCC filing is an official regulatory record, but its schematics, block diagrams, BOM, and software-security description are confidential metadata in the mirror; the internal photographs are public exhibits. A regulatory photograph can confirm a board's identity, not which pad is UART.

**A note on O8.** The history dossier was prepared from a full clone. Commit hashes, timestamps, and file evolution are authoritative repository metadata; the dossier's prose summaries are secondary, used here only for the provenance chronology.

### 15.2 Claim labels in practice

The labels are easiest to understand through examples. Ten claims from this document, and why each has its label:

| Claim | Label | Why |
| --- | --- | --- |
| "The Echo Dot 5 has a microphone-off button that electronically disconnects the microphones." | **[O1]** | Amazon's product page states it. A manufacturer claim about a feature, not an independent test. |
| "The SoC is a MediaTek MT8519BAAV and the NAND is a Micron NW942." | **[C5]** | A teardown photograph and parts identification. Credible, but not a vendor datasheet or board schematic. |
| "The USB signals are on pads 5 (GND), 7 (D+), and 8 (D−)." | **[C3][C4][OR]** | A community measurement, a community device note, and an owner install that used the mapping. Corroborated, still not official. |
| "The pinned 8349 OTA SHA-256 is `a55e7223...f5996d9`." | **[OR]** | The owner's local preparer and build notes. A real hash in the local material, not a vendor-published checksum. |
| "The preloader accepts a D7 upload / D5 jump to `0x200000`." | **[C4]** | The community device notes. The owner's transcript shows the result (RAM fastboot identity verified), but the protocol bytes are not independently documented. |
| "The preloader authenticates the uploaded loader." | **[U]** | No source establishes it. The route works, but whether the preloader verifies the image is unknown. |
| "The ~1.79 V pads are 1.8 V logic." | **[I]** | Inferred from the measured voltage. The actual logic threshold and tolerance are not in a datasheet. |
| "Call initiation worked using only the wake word." | **[C9][OR]** | The publication's owner-reported finding on two devices in one household. Not a reliability benchmark. |
| "The signature bypass works on every Echo Dot 5." | **Not supported** | The evidence is two units and a specific build. A different board revision, U-Boot build, or fixed bootloader may fail. The correct claim is "documented on this build, on these units." |
| "The device uses eMMC." | **False / not supported** | The community notes and the owner's backup metadata describe NAND with UBI volumes, not eMMC/GPT. The correction is itself community/owner-sourced. |

The last row is a reminder that a red-team document must be willing to correct its own framing. A generic guide may call this "flash/eMMC storage"; this device's storage is NAND with UBI. The document uses the correct term and labels the correction.

### 15.3 Conflicts and contradictions

A contradiction is a reason to show both sources and explain the resolution, not a reason to omit one. The material conflicts:

| # | Conflict | Sources | Resolution used here | Effect on the procedure |
| --- | --- | --- | --- | --- |
| 1 | **Power rail: 12 V vs 15 V.** A teardown reports 12 V, 1.25 A, 15 W; the community notes and Photograph 1 say "15 V"; pad 6 measured ~12.09 V. | [C5][C4][C3] | Treat the adapter as **12 V nominal, 15 W class** for safety; do not power the pads; measure your own unit. The "15 V" wording is likely a confusion with 15 W, but that is an inference. | Reinforces "data and ground only"; pad 6 is do-not-connect. |
| 2 | **Screw sizes: T8/T6/T5 vs a generic "T5."** iFixit uses T8 1.25 cm and T6 0.75 cm for the board, T8 1 cm and T5 1 cm for the speaker; a low-quality summary says "four T5." | [C1][C2] | Use the iFixit sizes. | Wrong bit strips screws; wrong group confuses reassembly. |
| 3 | **J9 protocol: "no UART/USB/JTAG identified" vs claimed pin roles.** The measurement post identifies no protocol; later comments assert UART and USB pins. | [C3] | USB mapping corroborated by the community notes and the owner install; UART is a single claim without a console capture. | USB usable with caution; UART is a hypothesis, not a recovery path. |
| 4 | **"Hardware-tested" commit title vs owner-reported status.** | [O8][C9] | A title is not a test report; the publication's status paragraph governs. | Findings stay owner-reported; no measured success rate is claimed. |
| 5 | **Publication silence vs local preparation notes.** The retrospective excludes pinout, disassembly, installation, and recovery; the local copy contains a runbook, builder notes, logs, and backups. | [C9][C6][C7][C8] | A scope decision, not a factual contradiction; the local notes are unpublished and labelled **[OR]**. | Preparation can be described without pretending the publication tested it. |
| 6 | **"Root" vs "phone-style app root."** The route uses a patched boot chain, rooted stock image, keyless adb, and permissive root domain. | [C7][OR][C4] | Define root as uid 0 adb plus boot-chain and recovery privileges. | Verification focuses on shell, SELinux, and persistence. |
| 7 | **"Custom firmware" vs application-layer payload.** The path keeps the stock kernel, audio mixer, wake-word engine, and DSP. | [C4][C9] | Call it a community firmware/service path; distinguish boot chain from payload. | Do not expect a kernel replacement or a cloud-free device. |
| 8 | **Anti-rollback vs "restore to stock."** A backup exists, but the eFuse is one-way. | [OR][C4] | Disclose the one-way eFuse; describe slot A restore, not a downgrade. | Recovery must not depend on returning to launch firmware. |
| 9 | **Official version string vs community build.** Amazon lists an official version; the route pins Fire OS 6.5.7.5/8349 and community build `2026.11.26.214508`. | [O4][C4][C9] | Different layers: official OS vs community payload. Record both. | A mismatch is not automatically a failure. |
| 10 | **Two-unit sample vs board revisions.** Per-board FIT configs imply variation; the owner's evidence is two units. | [C4][OR] | Verify board revision; do not generalize the pad map or install result. | A second revision is a reproducibility requirement. |
| 11 | **Factory reset vs secure erase.** Older Echo Dots retained data after reset; 5th-gen behaviour is unknown. | [C10][U] | Warn that factory reset is not a proven secure erase here. | Resale advice includes the uncertainty, not a false guarantee. |

The power-rail conflict has immediate safety consequences. The procedure resolves it conservatively: **do not power the board from the pads, and do not connect a logic adapter to pad 6.** The community "15 V" wording is not used as a wiring instruction, and the teardown's 12 V/1.25 A/15 W adapter is treated as the safer nominal description. A reader with a meter should measure their own unit before trusting any number in a forum post.

### 15.4 Publication history and what it changes

The dossier records five commits in one evening, from **18:02:47** to **20:02:44** on **2026-12-06** **[O8]**. The final commit, `333bfd0`, adds the hardware retrospective, rewrites the README with experimental and consent framing, and adds the decorative SVG badge; the automation file is byte-identical from its first commit to the tip **[O8]**.

What this changes: the publication is a documentation artifact assembled quickly, not a lab notebook, and its caution is a recent editorial choice. The retrospective's silence on preparation is a scope decision **[C9]**, while the owner's local notes contain exactly that material, dated eight days earlier **[C6][C7][C8]**. The "hardware-tested" commit title is a title, not a test report; the publication's status paragraph governs **[O8][C9]**. The local material is outside the publication and outside git, and its provenance is a filesystem timestamp.

What this does **not** change: the hardware facts still need independent verification, the community route still needs a second lab, and the owner-reported intercom findings still cannot be promoted to a benchmark. Five commits in two hours do not make a boot chain reproducible.

### 15.5 What a citation is not

A citation is not a certificate. A forum post is not a factory manual; a signature pass is not an integrity measurement (CVE-2026-46728 is the proof); a hash match is not provenance; a successful boot is not a security evaluation; an owner report is not a benchmark; a teardown photograph is not a schematic, and it does not settle which unit it shows unless the provenance is recorded; a project's "hardware-tested" claim is not an independent lab; and a legal term is not a technical control.

---

## 16. Custom-firmware URL restriction

This document references the community or custom firmware **generically only**. It contains **no direct URL, download link, repository link, release link, or image link** to custom firmware, and it does not reproduce the download URLs from the community project's installation documentation. The community device notes in the source register are cited without a URL for the same reason.

The links that do appear point to official manufacturer or platform documentation (Amazon product, terms, software-version page), an official regulatory filing mirror (FCC ID `2A4DH-0821`), an official vulnerability record (NVD), an upstream distribution patch, community repair guides (iFixit), a community forum thread (Home Assistant), an independent teardown, and the publication itself. Those are citations to sources, not distribution instructions.

> [!IMPORTANT]
> The only image embedded in this document is the owner-supplied board photograph at `docs/images/echo-dot-j9-technical.png`. It is not firmware, not a release artifact, and not a download pointer.

The rule exists for three reasons. **A link is not a chain of custody:** a URL can point to a different artifact tomorrow, while a stable project reference and a hash cannot. **A guide should not become a distribution channel:** a write-up can explain a technique without becoming the place where a reader downloads an untrusted image. **Reproducibility depends on provenance:** the reader should obtain the firmware through the project's documented release process, verify its hashes, and record the revision. This document gives the questions to ask, not a binary to trust. If a future revision needs to point at the project, it should use a stable reference and a recorded revision, not a direct download link.

---

## 17. Writing style and output format

The document uses headings, tables, lists, checklists, and fenced command blocks so that a skimming reader can still tell a fact from a hypothesis.

**Labels.** `[O#]` official, `[C#]` community-sourced, `[OR]` owner-reported, `[I]` inferred, `[U]` unknown/unverified. A label covers the claim it is attached to; a table's status column carries the label for its row; §15.1 resolves the numbers. Section-level 〔chips〕 are a scanning aid, never a substitute for the label.

**Words and numbers.** "Documented" means a public or owner source describes the feature, not that Amazon documents it; "inferred" means this write-up drew a conclusion; "unknown" means the evidence is absent or too weak; "unverified" means a claim exists but has not been checked. Voltages are measured values with a source tag, not nominal specs; sizes are bytes from the owner's manifest; times are approximate where the source is.

**Pin numbering and orientation.** The 1–9 numbering is the investigator's convention, not an official Amazon pinout **[C3]**; the only number on the board is `J9`. The board is described with `FLEX SIDE` at the top, and every photograph in the shot list should carry the same orientation marker and a scale.

**Commands.** "Observed" means used in the owner's transcript or notes, with identifiers removed; "standard" means ordinary host tools; "shape only" means the installer's invocation shape with placeholders, because the exact binary, flags, and output are project-specific. No console output here is invented.

**Safety, accessibility, citations.** "Do not connect" is a hard instruction, "stop" is a gate, and "unknown" is not "probably fine." The diagram has an SVG `<title>` and `<desc>` plus an ASCII fallback; the photograph has a text caption rather than relying on the image alone. Inline labels point to §15.1, links are Markdown links to the cited page, and no claim uses "it is known" or "research shows" without a label.

**What this document is not.** Not a vendor service manual, a turnkey exploit, a reliability benchmark, or a legal opinion. It is an educational field guide that tries to be precise about what it knows, what it infers, and what it cannot establish.

---

## Open questions and unknowns

The following questions are unresolved; each carries its source status and the evidence that would resolve it. A question is a boundary the document refuses to hide, not a defect.

| # | Open question | Status | What would resolve it |
| --- | --- | --- | --- |
| 1 | **What are the J9 UART parameters?** Baud, logic level, parity, console behaviour, and whether the port prints during boot. | **[C3][U]** — one community claim (pin 2 TX, pin 1 RX) with no console capture; 1.8 V logic inferred from ~1.79 V readings. | A scope capture on pads 1/2 with a 1.8 V adapter, a baud sweep, and a boot log, repeated on a second unit. |
| 2 | **What are pads 3, 4, 9, A, and TM52?** | **[U]** — measured voltages (3: ~0.02 V; 4: 0 V; 9: ~1.79 V; A/TM52: no continuity to ground) but no function. | Unpowered continuity and powered scope measurements with a schematic or known-good reference; no VCC. |
| 3 | **Is JTAG present and enabled?** | **[U]** — no header, IDCODE, pinout, or toolchain documented. | Board inspection for a TAP, boundary-scan attempts on candidates, and a SoC reference; separate research. |
| 4 | **Does the preloader authenticate the uploaded loader?** | **[U]** — the route works, but whether the preloader verifies the image is not established. | Protocol analysis, error injection with an invalid loader, and comparison across preloader versions. |
| 5 | **Does the CVE-2026-46728 bypass reproduce on other board revisions and U-Boot builds?** | **[C4][I]** — community notes and two owner units; no independent lab or revision survey. | A test matrix across revisions and builds, with offline signature verification and a boot test each. |
| 6 | **Is a complete stock restore possible?** | **[OR][U]** — the backup covers slot A system/boot/U-Boot, slot B boot/U-Boot, and `misc`; original slot B images, boot selection, and downgrade are not preserved. | Preserve original slot B/misc before modification; a documented eFuse test; a vendor recovery image if one exists. |
| 7 | **Which retail board revisions exist, and how do they differ?** | **[C4][U]** — per-board FIT configs imply variation; the retail mapping is unknown. | A teardown survey with photos, silkscreen revisions, pad layouts, and a FIT config inventory. |
| 8 | **What device identity and attestation does the stock firmware use?** | **[U]** — no public documentation of key provisioning, attestation, or remote identity for this model. | Firmware analysis, provisioning documentation, and controlled remote observation; legal and ethical constraints apply. |
| 9 | **Does a factory reset securely erase user data on the 5th generation?** | **[U]** for this model; **[C10]** for older Echo Dots, where research found remanence. | A controlled acquisition experiment with known data, factory reset, and flash readback; follow privacy law and consent. |
| 10 | **What is the exact cloud/local audio split in the community path?** | **[C9][OR][U]** — the publication declines to claim all audio stays off Amazon; wake-word engine and firmware path are outside it. | Network capture on a lab VLAN, service logs, and a data-flow analysis; do not publish private audio. |
| 11 | **What causes the voice hang-up failures?** | **[C9][OR]** — owner-reported; one recorded case is consistent with the far-end speech guard, but not every failure is explained. | Fresh sanitized logs from both devices during failed and successful hang-ups; separate missed keyword, detected-but-ignored keyword, and failure to release the call. |
| 12 | **What causes the 647-line Pryon decoder restart burst?** | **[C9][OR]** — observed warning; no causal link to hang-up failures. | Recurrence data with firmware version, audio conditions, and a sanitized log; upstream analysis. |
| 13 | **How stable is the modified device over weeks and across updates?** | **[OR][U]** — two units, short observation window; no soak test; OTA autostart disabled. | A longitudinal test with repeated cold boots, update attempts, service restarts, and a recovery drill; record every change. |
| 14 | **Is a personal modification lawful under the applicable terms?** | **[O2][O3][U]** — the terms restrict reverse engineering and circumvention; whether a specific personal use is permitted is a legal question. | Legal advice in the relevant jurisdiction; a terms-of-use analysis; do not treat this document as legal counsel. |
| 15 | **Can root override the hardware microphone-off button?** | **[U]** — the button is described as electronically disconnecting the microphones **[O1]**; root controls software paths, not necessarily the hardware disconnect. | A hardware/software test on a rooted unit, with the button pressed, the microphone path instrumented, and the result independently verified. |
| 16 | **What is the exact preloader window timing?** | **[C4][OR]** — "roughly 45–50 seconds" in the owner/community notes; not measured across units. | A timed measurement on multiple units and host controllers; record the distribution, not a single number. |
| 17 | **Is the "15 V" community wording a confusion with 15 W?** | **[C3][C4][C5][I]** — the teardown says 12 V/1.25 A/15 W; the community notes and Photograph 1's overlay say "15 V"; pad 6 measured ~12.09 V. | Read the adapter label on multiple units; measure the rail; document the model/marking. The safe instruction (do not power the pads) does not depend on the answer. |
| 18 | **Can the community route be rebuilt independently from source?** | **[C4][C7][U]** — the owner's build used pinned inputs and a local toolchain; no independent rebuild is published here. | A second builder with a fresh host, the same pinned inputs, a recorded toolchain, and a byte-for-byte comparison of the outputs (where deterministic). |
| 19 | **Is the root shell keyless on every build/unit?** | **[C7][OR]** — the local build documents keyless USB adb; a different build may differ. | Per-build verification of the adb authentication configuration and a policy review; do not assume keyless by default. |
| 20 | **What is the full contents and role of `misc`?** | **[OR][U]** — the owner's backup captures 258,048 bytes; the exact boot-control contents are not published. | A documented `misc` decode, a slot-selection experiment, and a restore test; do not write it casually. |

The list is long because the device is not a dev board: a dev board ships with a schematic, a pinout, and a recovery manual; this device ships with a product page, a privacy button, and an automatic update service. The unknowns are the price of the missing documentation, and writing them down is cheaper than pretending they are not there.

---

## Reproducibility notes

A second reviewer should be able to reproduce the **chain**, not just the conclusion. That means independent artifacts, independent hardware, independent evidence, and a willingness to falsify the claims. The notes below are the minimum.

### What a second reviewer needs

**Independence.** A second household and unit, ideally a different board revision; an independently obtained OTA verified against the published pin; an independently built or verified bundle; a second host (different distribution and USB controller); and a second pair of eyes on the board.

**Equipment.** T8/T6/T5 Torx drivers, spudger, ESD mat and strap, fine-tip iron, flux, 26–30 AWG wire, USB breakout, multimeter, scope or logic analyser, 1.8 V-level USB-UART adapter, camera with a millimetre scale, and a Linux x86-64 host with `adb`, `fastboot`, `cdc_acm`, Python 3.10+, `sha256sum`, and roughly 50 GB free.

**Authorization and ethics.** Written authorization if the device is not yours; a plan for private data (Wi-Fi credentials, account tokens, identifiers, audio-related data) that keeps it off the public internet and out of any real household account; and a responsible-disclosure plan if the work finds a vendor security issue.

### Evidence to capture

1. **Identity:** model, codename, board revision, build, kernel, U-Boot, community build, ESPHome version; photograph labels, redact serials/MACs.
2. **Provenance:** OTA source, retrieval time, full SHA-256, extraction record, per-image hashes, bundle hash.
3. **Board and wiring:** base and component sides, matrix macro, pad A/TM52, ribbon, speaker, power jack, antenna, screw map, orientation marker, scale; pad-to-wire mapping, continuity, bridge check, strain relief, insulated +5 V.
4. **Enumeration and transcript:** `lsusb` before/during/after the window, `fastboot devices`, `adb devices` in recovery and OS; installer output with identifiers removed, every gate and check mark.
5. **Hashes and boot:** backup hashes before and after re-read, readback hashes for every written volume; cold boot 1 and 2, ring, mute, volume, `adb shell id`, `getenforce`, `ro.product.device`.
6. **Recovery and payload:** preloader re-entry, slot B recovery, restore of a non-critical volume and cold boot after; Home Assistant adoption, intercom behavior, owner-reported findings and failure modes with sanitized logs.

### Test matrix

| Test | Purpose | Minimum sample | Pass condition | Status |
| --- | --- | --- | --- | --- |
| **Cold-boot stability** | Does rooted slot A survive repeated power cycles? | 2 units × 5 boots | Boots every time, no intervention | [OR] |
| **Preloader timing** | How wide is the window, and does it vary by host? | 2 units × 2 hosts × 3 tries | Window measured; no missed-window brick | [OR][C4] |
| **Missed-window recovery** | Does a missed window leave the device untouched? | 2 units × 3 misses | No writes; retry succeeds | [OR] |
| **Interrupted write** | What happens if power is lost during a write? | 1 unit, non-critical volume | Recoverable via preloader; no loss beyond the target | [I] — destructive, authorized only |
| **Corrupt backup** | Does the workflow detect a bad backup? | 1 host, deliberately corrupted copy | Hash mismatch detected; no write attempted | [I] |
| **Ring fix** | Does the raw-MTD `brhgptlk` procedure restore the ring? | 1 launch-BL2 unit | Ring live; readback matches the image's 249,856 bytes | [OR] |
| **CVE fix check** | Is the target U-Boot vulnerable or fixed? | 2 builds | Version/fix status documented; bypass result matches | [O6][C4] |
| **UART capture** | Do J9 pads 1/2 produce a console? | 1 unit, 1.8 V adapter, baud sweep | A readable boot log, or a documented negative result | [C3][U] |
| **JTAG survey** | Is a TAP present? | 1 unit, boundary-scan attempt | IDCODE or a documented absence | [U] |
| **Board revision comparison** | Do pad layouts and boot configs differ? | 2 revisions if available | Differences documented; diagram retired or updated | [U] |
| **Data remanence** | Does factory reset erase user data? | 1 used unit, known data, consent | Readback shows erased or residual data | [C10][U] |
| **Cloud/local audio** | What leaves the device? | 1 lab VLAN, sanitized capture | Data flow documented; no private audio published | [C9][U] |
| **Intercom reliability** | Is the owner-reported behaviour reproducible? | 2 households, both directions | Findings recorded; no claim beyond the sample | [C9][OR] |

### What would falsify the claims

A good write-up names the observations that would prove it wrong. The following would force a revision:

- **The CVE bypass fails on a second unit with the same build.** Then the claim is unit-specific or depends on an unstated condition, not a general property of the build.
- **The J9 UART claim produces no console at any standard baud with a verified 1.8 V adapter.** Then the claim is unsupported and should be removed from the recovery path.
- **The preloader rejects the uploaded loader on a second unit.** Then the route depends on a preloader variant or a hidden condition, and the "no exploit needed" description is incomplete.
- **The eFuse behaviour differs** (for example, a downgrade is possible). Then the anti-rollback analysis and the recovery expectations change.
- **A complete stock restore is demonstrated.** Then the unknown becomes a documented path, and the risk assessment improves.
- **A board revision has a different pad layout.** Then the §8 diagram is revision-specific, not general, and the photo shot list must be repeated per revision.
- **A second household cannot reproduce the intercom behaviour.** Then the findings stay a single-household case study, and the publication's caution is vindicated.
- **A signature check passes over patched code on a fixed bootloader.** Then the fix is incomplete and the analysis needs a new revision.

### How to update this document

If a second reviewer confirms or refutes a claim, update the document in place, with a dated change note and a new evidence label. Do not silently promote an **[OR]** finding to **[O]** because it was repeated; do not silently delete a **[C]** claim because it was inconvenient. The value of the document is the trail, not the confidence.

The minimum update set:

1. Complete the §8 shot list; retire the provisional diagram where the photographs supersede it, and keep the ASCII fallback and the table.
2. Add the second reviewer's hashes and transcripts; mark the first reviewer's evidence as historical.
3. Resolve or narrow the §15.3 conflicts, especially the power rail, the J9 UART claim, and the board revision.
4. Update the evidence cut-off and the source register; add any new official or community source with its label.
5. Re-run the §14 checklist and record any item that remains unknown.
6. Re-check §16: no custom-firmware URL, download link, repository link, release link, or image link.

### A closing note on ownership

The epigraph says that a device which cannot be understood is never truly owned, and that one which cannot be repaired is obsolete before it has failed. This document cannot make the Echo Dot fully understandable. It can make it more legible: here is the boot chain, here is the signature boundary, here is the pad, here is the backup, here is the recovery tree, here is what is still unknown. That is a map with blank spaces, which is the only kind of map that is honest.

The device is still a microphone in a house. The intercom still opens a room without an accept prompt. The wake-word engine is still Amazon's. The root shell still reads the Wi-Fi password. None of that is erased by a successful flash. What changes is that the owner can see the chain, name the permissions, and decide which ones to keep. That is not the same as trust. It is the beginning of knowing what to trust.
