# Tool-by-tool reference

Each tool in the archive, what it does, where it sat in the flashing chain, and
how it was actually used. Read `README.md` first for the overview; this is the
detail.

The chain, one line: **connect the drive → unlock it → read its firmware and key
→ spoof the key onto iXtreme → write it back → burn discs correctly → verify.**

---

## JungleFlasher  ·  `JungleFlasher v0.1.92 (304)/`, `v0.1.94 (320)/`
**Role: the core. Steps 2, 3 and 4 of the chain (unlock, spoof, write).**

The Windows GUI that ran the whole drive-flashing operation. You selected your
SATA port or probe, unlocked the drive into vendor mode, read the stock firmware,
and JungleFlasher pulled out the key and inquiry string. Then you loaded a
matching iXtreme target, hit "spoof source to target" so it grafted your key and
identity into the modified image, and wrote it back with an ATA/outro reset.

It supported the full drive matrix: Hitachi-LG, BenQ, Samsung, and the various
LiteOn revisions, each with its own unlock quirks. Both included betas ship with a
`Documentation/` folder containing the official tutorial PDF, the firmware mod
notes, and Kai Schtrom's PortIO writeup. Two versions are kept because behavior
differed by drive and people pinned specific builds that worked for their setup.

Pairs with: the probe drivers (`x360usbpro2_drivers/`), the iXtreme firmware
(`LTPlus-46-2.0.bin`), and `79Unlock CD/` for locked Hitachi drives.

---

## iXtreme LT+ firmware  ·  `LTPlus-46-2.0.bin`
**Role: the payload you write to the drive. Step 3.**

This is the modified drive firmware itself, iXtreme LT+ 2.0 built for a LiteOn
0046 drive. "LT" is Lite-Touch: firmware designed to behave as close to stock as
possible so the console's checks could not tell it had been modified, while still
reading burned backups. You never flash this raw; you spoof your own drive's key
into it first inside JungleFlasher, then write the result. c4eva's work.

---

## iXtreme Burner MAX  ·  `Latest iXtreme Burner Max/`, `BurnerMAX v0.15/`, `iXtreme Burner Max Memorex And Verbatim/`
**Role: unlock the PC burner to write XGD3 discs. Step 5.**

After 2011, games shipped in the **XGD3** format, which stores more data than a
standard DVD+R DL disc is meant to hold. A normal burner cannot lay down that
topology. BurnerMAX is the payload and firmware set that unlocked Lite-On iHAS
burners to write the extra sectors.

- `Latest iXtreme Burner Max/` holds BurnerMAX firmware for every iHAS model
  (124B-AL0S, 224B-GL0A, 324B-AL1B, 424B-GL1A, 524B-AL2A, 624B-GL29). You picked
  the one matching your exact burner.
- `iXtreme Burner Max Memorex And Verbatim/` adds the EEPROM and Flash utilities
  for backing up and writing the burner, plus ready media-specific firmware.

Pairs with: MCSE (to tune the media strategy) and ImgBurn (to actually burn).

---

## MediaCodeSpeedEdit (MCSE)  ·  `MediaCodeSpeedEdit/`
**Role: retune the burner's firmware to a specific blank disc. Step 5.**

C0deKing's tool for editing an optical burner's firmware at the level of
individual media codes. Every batch of blank DVD+R DL has a manufacturer code (for
example `RITEK-S04-066`), and the burner keeps a table of write strategies and
allowed speeds per code. MCSE let you load the firmware, find the entry for your
media, and force a known-good strategy and a safe 2.4x speed.

This is what made cheaper media usable. Instead of buying expensive Verbatim, you
could take a Memorex disc, identify its media code, and copy a reliable strategy
onto it. At volume that was real money saved with no drop in burn quality.

Pairs with: DVD Identifier (to read the media code) and the iHAS firmware you are
editing.

---

## DVD Identifier  ·  `Installers (DVD Identifier + MCSE)/`
**Role: read the exact media code off a blank disc. Step 5, before MCSE.**

Freeware. You put a blank disc in the burner, hit Identify, and it told you the
manufacturer ID, media type ID and product revision. Those three values are the
key you match inside MCSE. Small tool, but you could not tune media without it.

---

## 79Unlock  ·  `79Unlock CD/`
**Role: unlock locked Hitachi v79 drives. A prerequisite to step 2 on those drives.**

Early consoles shipped Hitachi-LG drives. Firmware version 79 locked the drive so
it would not enter vendor mode the normal way. 79Unlock is a bootable CD image
(`Image.bin` / `.cue` / `.cdt`) that talked to the drive at a lower level and
unlocked it so JungleFlasher could then read and flash it. Burn the image, boot
it, unlock, then move to JungleFlasher.

---

## X360USB PRO / CK3i drivers  ·  `x360usbpro2_drivers/`
**Role: hardware bridge and unlock timing. Step 1.**

Drivers and INF/CAT files for the Maximus / Team Xecuter X360USB PRO v2 and the
CK3i probe. These hardware devices connected the drive to the PC and handled the
delicate unlock timing that was hard to hit on a bare SATA port, especially for
LiteOn drives. Includes the libusb driver stack the tools relied on.

---

## X360USB HDD Hacker  ·  `X360USB USB HDD HACKER TOOL/`
**Role: prepare a laptop HDD to work as a 360 hard drive. Storage side.**

The Xbox 360 expected its hard drives to carry a specific security sector. This
tool prepared larger, cheaper laptop drives so the console would accept them,
generating the security data the drive needed.

---

## Party Buffalo  ·  `Party Buffalo.exe`
**Role: browse and extract the console's FATX storage. Storage side.**

A drive explorer for the Xbox 360's FATX filesystem. You could open a 360 hard
drive or memory unit, browse saves and content, and pull files off. Descended from
the earlier Xplorer360 tooling.

---

## iHAS burner firmware  ·  `iHas Burner 2.4 Modified Firmware/`, `iHas424-B Firmware/`
**Role: stock and modified firmware for the workhorse burners. Step 5.**

Firmware images for the Lite-On iHAS burners, the drives everyone used for
burning. Kept alongside BurnerMAX so you always had the original to revert to and
the modified builds to flash.

---

## ImgBurn  (not redistributed here)
**Role: the actual disc burn. Step 5, the final write.**

LIGHTNING UK!'s burner, and the last tool in the chain. It exposed the exact
controls that mattered: the per-game **layer break** (where the disc switches from
layer 0 to layer 1, different for every game and critical to get right), write
speed pinned to 2.4x, and OPC disabled for a consistent burn. Out of respect for
its author it is not bundled here; get it from
[imgburn.com](https://www.imgburn.com/). My full ImgBurn configuration walkthrough
is in `docs/tutorial-ihas-memorex.md`.

---

## abgx360  (not redistributed here)
**Role: verify and repair the image before burning. Step 5, before the write.**

Checked an Xbox 360 image's stealth partitions (SS, DMI, PFI, video) against a
verified database and patched them so a burned disc would pass the console's
checks. The guidance at the time, and mine, was to run every backup through it
twice before burning. The original site was abgx.net.

---

## The original tutorials  ·  `docs/`
**Role: how a real person actually ran all of the above.**

Cleaned, readable versions of the guides I wrote and used at the time:

- `docs/tutorial-ihas-memorex.md` — the full Memorex burning setup, from building
  a media-specific firmware with MCSE, to backing up and flashing the burner, to
  the exact ImgBurn configuration. The single most complete document here.
- `docs/tutorial-benq-key-transfer.md` — extracting a BenQ drive's key and moving
  it onto a new drive.
- `docs/tutorial-jungleflasher-benq.md` — the short BenQ flashing sequence in
  JungleFlasher.
