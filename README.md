# Xbox 360 Flashing Toolkit — a preservation archive (2011–2013)

> A complete, working snapshot of the DVD-drive flashing toolchain that a small
> corner of the Xbox 360 modding scene actually used, kept safe for over fifteen
> years and finally shared for the people who want to understand how it worked.
>
> Preserved and annotated by **Acid Alchamy**. Every tool here was built by
> people far smarter than any one of us, and the whole point of this archive is
> to remember them and explain the craft.

---

## What this is

Between roughly 2007 and 2013 there was a genuinely beautiful problem to solve.
The Xbox 360's optical drive did not trust you. It checked every disc against a
set of hidden "stealth" signatures, and it kept its own identity locked behind a
vendor-only mode. If you wanted the console to read a disc you had burned
yourself, from a game you already owned, you had to teach the *drive itself* to
say yes.

That could not be done in software on the console. It was done on a PC bench,
with a soldering iron nearby, by reading the raw firmware off the drive's own
flash chip, extracting the drive's unique cryptographic key, injecting that key
into a modified firmware image, and writing it back. Get one step wrong and you
had a paperweight. Get it right and you had a machine that would happily boot a
backup of the disc sitting three feet away on the shelf.

This repository is the actual toolbox that made that possible, exactly as it was
used, plus the tutorials I wrote at the time and the original firmware I modified
by hand. It is an archive, not a product. Nothing here is new. Everything here is
history worth keeping.

### Why keep it, and why share it now

These tools were abandonware a decade ago. The forums that hosted them (c4eva's
threads, the JungleFlasher boards, the old homebrew sites) are mostly gone or
rotting. Mirrors vanish. When the last copy of a tool disappears, the knowledge
of *how a whole generation of hardware actually worked* goes with it. That is
worth stopping.

The craft was in understanding the hardware: the flash layouts, the unlock
methods, and the write strategies of optical media down to the individual media
code. This archive keeps that craft, and the people who worked it out, on the
record.

---

## The toolchain, start to finish

Here is the whole chain, in the order you actually walked it. Almost every tool
in this archive slots into one of these steps.

### 1. Connect the drive to a PC

The 360's DVD drive is a SATA device, but it will not talk normally until it is
unlocked into vendor mode. Depending on the drive and its firmware version you
needed one of:

- A plain SATA port on a supported chipset (VIA and certain Intel/nVidia
  controllers behaved best for the low-level unlock tricks).
- **X360USB PRO / CK3 Probe III** hardware, which handled the connection and the
  tricky unlock timing for you. Drivers for these live in
  `x360usbpro2_drivers/` and `X360USB USB HDD HACKER TOOL/`.

### 2. Unlock the drive and read its firmware

This is where **JungleFlasher** does the heavy lifting (`JungleFlasher v0.1.92`
and `v0.1.94` here). It knew every drive family and every unlock method:

- **Hitachi-LG (GDR-3120L / 3129L)** — the earliest drives. Versions 46, 47, 58,
  59, 78, 79. The locked **v79** drives needed the **79Unlock** bootable CD in
  `79Unlock CD/` before JungleFlasher could touch them.
- **BenQ (VAD6038)** — the friendliest to work with. One "BenQ Unlock" click and
  you could read the key. My own guide for this is
  `Flashing Old Key new Drive (BenQ).txt` and `JungleFlash BenQ TuT.txt`.
- **Samsung (TS-H943)** — the MS25/MS28 drives.
- **LiteOn (DG-16D2S / D4S / D5S)** — the hardest and most common in later
  consoles. These are why the hardware probes and c4eva's later firmware
  existed at all.

Reading the firmware gives you two things that matter: the drive's **unique DVD
key** and its **inquiry string**. The key is what makes each dump personal and
secret (see "What is intentionally NOT here").

### 3. Build the modified (iXtreme) firmware

The stock firmware you just read is spoofed onto a modified **iXtreme** target so
the drive keeps its own identity but gains the ability to read backups.
`LTPlus-46-2.0.bin` here is **iXtreme LT+ 2.0** for a LiteOn 0046 drive, one of
c4eva's releases. In JungleFlasher this is the "spoof source to target" step: you
load your stock dump as the source, load the matching iXtreme image as the
target, and JungleFlasher grafts your key and identity into it.

### 4. Write it back

Flash the spoofed image to the drive, run the ATA/outro reset, and the drive
reboots as a modified drive that still looks stock to the console but now reads
what you burn.

### 5. Burn discs the console will actually accept

Reading backups is only half the battle. The disc has to be burned correctly,
and after 2011 that got much harder because Microsoft moved to the **XGD3**
format, which packs more data than a normal DVD+R DL disc is supposed to hold.
Burning XGD3 needed its own sub-toolchain:

- **A capable burner.** The Lite-On **iHAS** B-series (124B / 224B / 324B / 424B
  / 524B / 624B) could be pushed to write the extra "MAX" topology. Firmware for
  every model is in `Latest iXtreme Burner Max/`.
- **BurnerMAX.** `BurnerMAX v0.15/` and `iXtreme Burner Max Memorex And Verbatim/`
  hold the payload and utilities that unlocked the burner to write full XGD3.
- **MediaCodeSpeedEdit (MCSE).** In `MediaCodeSpeedEdit/`. This let you rewrite
  the burner's firmware so it used the correct *write strategy and speed for one
  specific media code*. This is the trick that let cheaper Memorex DVD+R DL burn
  as cleanly as expensive Verbatim, which saved a lot of money at volume.
- **DVD Identifier.** In `Installers (DVD Identifier + MCSE)/`. Reads the exact
  manufacturer ID, media type and revision off a blank disc so you know which
  write strategy to match in MCSE.
- **ImgBurn.** LIGHTNING UK!'s legendary burner, used with a hand-set **layer
  break** per game and with OPC disabled for consistency.
- **abgx360.** Verifies and patches the stealth files (SS, DMI, PFI, video) on an
  Xbox 360 image and checks it against the verified database before you waste a
  disc.

### 6. Explore and manage the console's storage

- **Party Buffalo** (`Party Buffalo.exe`) — a FATX drive explorer for browsing
  and extracting content from Xbox 360 hard drives and memory units.
- **X360USB HDD Hacker** (`X360USB USB HDD HACKER TOOL/`) — prepared larger
  laptop drives to work as 360 hard drives by generating the drive security
  sector the console expects.

---

## What is in this archive

| Folder / file | What it is | Whose work |
| --- | --- | --- |
| `JungleFlasher v0.1.92 (304)` / `v0.1.94 (320)` | The flagship drive-flashing GUI, two betas, with docs | Team Jungle |
| `LTPlus-46-2.0.bin` | iXtreme LT+ 2.0 firmware (LiteOn 0046) | c4eva / Team Xecuter |
| `Latest iXtreme Burner Max/` | BurnerMAX firmware for every iHAS model | Team Jungle / c4eva |
| `BurnerMAX v0.15/` | BurnerMAX payload tool | Team Jungle |
| `iXtreme Burner Max Memorex And Verbatim/` | Burner payload + EEPROM/Flash utilities + media firmware | scene + Lite-On |
| `MediaCodeSpeedEdit/` | Optical-drive write-strategy editor | C0deKing |
| `Installers (DVD Identifier + MCSE)/` | DVD Identifier + MCSE installers | freeware / C0deKing |
| `79Unlock CD/` | Bootable image to unlock Hitachi v79 drives | Team Jungle + scene |
| `Party Buffalo.exe` | Xbox 360 FATX drive explorer | scene |
| `X360USB USB HDD HACKER TOOL/` | 360 HDD preparation tool + drivers | scene |
| `x360usbpro2_drivers/` | Drivers for the X360USB PRO v2 / CK3i probe | Maximus / Team Xecuter |
| `iHas Burner 2.4 Modified Firmware/`, `iHas424-B Firmware/` | iHAS burner firmware | Lite-On + scene |
| `iHAS-424B-...-MEMOREX..bin` | iHAS 424B firmware retuned for Memorex media | **Acid Alchamy (original)** |
| `[TuT] How to Setup iHas Burner for Memorex.txt` | My full Memorex burning guide | **Acid Alchamy (original)** |
| `Flashing Old Key new Drive (BenQ).txt`, `JungleFlash BenQ TuT.txt` | My BenQ key-transfer guides | **Acid Alchamy (original)** |
| `Xbox Forum Pictures/`, `Hitachi Ripping Diagnostics/` | Period screenshots from the guides | **Acid Alchamy** |
| `docs/` | Cleaned, readable versions of the tutorials above | **Acid Alchamy** |

See **[CREDITS.md](CREDITS.md)** for the people and teams behind these tools, and
**[TOOLS.md](TOOLS.md)** for a deeper per-tool reference.

---

## Related

- Blog write-up, the full story of how this all worked:
  [acidalchamy.com/blog/preserving-the-xbox-360-flashing-craft](https://acidalchamy.com/blog/preserving-the-xbox-360-flashing-craft)
- The Xbox 360 project page:
  [acidalchamy.com/projects/xbox-360-flashing](https://acidalchamy.com/projects/xbox-360-flashing/)
- Original modder: [github.com/AcidAlchamy](https://github.com/AcidAlchamy)
