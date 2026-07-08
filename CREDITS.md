# Credits — the people and teams behind these tools

None of this was my work. The tools in this archive were built by developers who
reverse-engineered optical-drive firmware, cryptographic key handling, and disc
mastering formats, mostly for free, mostly anonymously, and mostly on their own
time. This file is here to make sure their names survive alongside the software.

A note on honesty: many scene developers worked under handles or as teams, and
some tools never carried a clear individual byline. Where a specific person is
well established as the author, they are named. Where only a team or a handle is
known, that is what you see, and I have not invented a name to fill a gap.

---

## c4eva

The single most important firmware author in this story. c4eva wrote the
**iXtreme** firmware line, including the **LT** (Lite-Touch) and **LT+** releases
that let modified drives read backups while staying invisible to the console's
checks, and was central to the **Burner MAX** work that made XGD3 burning
possible. For years the phrase "c4eva speaks" preceded every major firmware drop.
The `LTPlus-46-2.0.bin` in this archive is one of these releases. Released in
collaboration with Team Xecuter and Team Jungle.

## Team Jungle

The team behind **JungleFlasher**, the Windows application that turned a genuinely
dangerous low-level flashing process into something a careful person could do at a
desk. JungleFlasher understood every drive family, automated the unlock methods,
handled the key spoofing, and shipped with real documentation (included here under
each version's `Documentation/` folder). Team Jungle also drove the **79Unlock**
method for locked Hitachi drives and much of the **BurnerMAX** tooling.

## Team Xecuter and Maximus

The hardware side. **Team Xecuter** produced and distributed flashing hardware and
collaborated on firmware; **Maximus** produced the **X360USB PRO** and the **CK3 /
CK3i Probe** devices that handled the drive connection and unlock timing, whose
drivers are preserved here in `x360usbpro2_drivers/`.

## C0deKing

Author of **MediaCodeSpeedEdit (MCSE)**, the tool that let you rewrite an optical
burner's firmware to control the write strategy and speed used for a specific
media code. This is the tool that made cheaper media burn reliably, and it was a
quiet hero of the whole process. C0deKing was known more broadly for optical-drive
firmware tooling.

## LIGHTNING UK! — ImgBurn

**ImgBurn**, by LIGHTNING UK!, is not an Xbox tool at all. It is simply the best
free disc-burning application ever made, and it was the burner everyone in this
scene used because it exposed exactly the controls that mattered: layer-break
position, write speed, OPC behavior, and per-drive settings. ImgBurn is not
redistributed inside this archive out of respect for its author's wishes;
download it from the official site at [imgburn.com](https://www.imgburn.com/).

## abgx360

The **abgx360** project produced the verification and stealth-patching tool that
checked an Xbox 360 image against a known-good database and repaired its SS, DMI,
PFI and video partitions before burning. It was the difference between a disc that
worked and a disc that got you flagged. Developed within the Xbox 360 scene; the
project was hosted for years at abgx.net.

## DVD Identifier

A freeware disc-identification utility that reads the manufacturer ID, media type
ID and product revision from a blank disc. Essential for matching the right write
strategy in MCSE. Preserved here as the original freeware installer.

## Party Buffalo

An Xbox 360 FATX drive explorer for browsing and extracting content from 360 hard
drives and memory units, descended from the earlier Xplorer360 work in the scene.

## Redline99 — Xbox Backup Creator

The **Xbox Backup Creator (XBC)** tool, by Redline99, handled reading and writing
Xbox 360 game images and talking to the drive through the flashing hardware. It
was a constant companion to JungleFlasher on the bench, and the tool and its author
earned their place in this story.

## Lite-On

Not a scene team, but worth naming: Lite-On's **iHAS** B-series burners were the
hardware backbone of XGD3 burning. Their flashability is what made the whole
Burner MAX approach possible in the first place.

---

## And everyone else

Every forum member who posted a working key extraction, every person who tested a
firmware beta on their own console and reported back, every guide writer, every
person who answered "which drive do I have" for the hundredth time. This was a
community that taught itself hardware in public. This archive is a small thank-you
to all of it.

## Corrections welcome

If you are one of these authors, or you know an attribution here is wrong or
incomplete, please open an issue. Getting the credit right matters more than
keeping it tidy.
