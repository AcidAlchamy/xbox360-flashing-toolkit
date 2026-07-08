# Setting up an iHAS burner for Memorex DVD+R DL

> Original guide by Acid Alchamy, circa 2012, cleaned up from the forum post for
> readability. The voice and the method are unchanged. This is exactly how I
> burned Xbox 360 backups reliably on cheap Memorex media instead of paying for
> Verbatim.

This is how I solved these problems when using Memorex DVD+R DL discs:

- ImgBurn stops burning at 50%
- ImgBurn stops verifying at 50%
- Backups show "Disc Unrecognizable" in the Xbox 360
- Backups get a weird "eye" look on the disc (possible faulty burn)

I personally used an iHAS-525B and an iHAS-424B to burn backups, and I did **not**
use Verbatim. That is the reason those problems used to happen. The first thing
you do when you get an iHAS burner is flash the right firmware so it burns at 2.4x
for your specific media (in my case, Memorex).

Even if you choose 2.4x in ImgBurn, it will default the speed to whatever ImgBurn
prefers for the disc, usually 4x or 8x and up. That is where the burned-through
discs come from.

**Why not just use Verbatim?** Simple, at the time:

- 50 Verbatim DVD+R DL on eBay = about $48
- 50 Memorex DVD+R DL on eBay = about $30

This fix worked for me, my little brother, and two local friends, and none of us
had a single bad burn after doing it. **Always clear your OPC history, this is
super important.**

**Why 2.4x and not faster?** I tried other speeds and they "worked", but not 100%
of the time. Writing slower is much safer, and though it takes longer it is worth
it because you are not burning through discs for no reason.

> Quick tip: always run your backups through abgx360 twice.

## What you need

- ImgBurn ([imgburn.com](https://www.imgburn.com/))
- The latest firmware for your iHAS burner
- DVD Identifier
- MediaCodeSpeedEdit (MCSE)
- EEPROM Utility
- Flash Utility

---

## Part 1 — Make your own media-specific firmware

Open **MediaCodeSpeedEdit**. Where it says "Firmware Rev." click "Load" and load
the firmware that matches your iHAS model (in my case `iHAS-424B-GL1A`). This is
going to be the modified firmware you flash to your drive.

Open **DVD Identifier**. Select your iHAS burner at the top, put the Memorex disc
you want to use into the burner, and click "Identify". You get a dialog with the
disc's information. All you need to remember is:

- Manufacturer ID
- Media Type ID
- Product Revision

In my case:

```
Unique Disc Identifier : [DVD+R-DL:RITEK-S04-066]
Disc & Book Type :       [DVD+R DL] - [DVD+R DL]
Manufacturer Name :      [Ritek Corp.]
Manufacturer ID :        [RITEK]
Media Type ID :          [S04]
Product Revision :       [066]
Recording Speeds :       [2.4x , 3.3x-8x]
```

Bring MCSE back up and match your Manufacturer ID, Media Type ID and Product
Revision from DVD Identifier inside MCSE. Once you have found it (and double
checked it), double click the line with your matching information and a new window
appears. Find the entry that matches your manufacturer ID with the `2.4x` speed,
usually something like `D00-001 2.4x` or `D01-001 2.4x`, it varies slightly, but
it should always be the right manufacturer ID at 2.4x.

Select the correct line, click OK, click Yes. Then click "Save" in MCSE next to
"Firmware Rev.", and Yes, and save it somewhere you will remember.

You have now made your own specialized firmware for your iHAS burner.

---

## Part 2 — Back up the stock firmware and flash the new one

Open **EEPROM Utility**, choose your drive at the top, click "Backup Eeprom", and
save it somewhere you will remember. Close it.

Open **Flash Utility**, choose your drive, click "Read Flash", and save it. This
is your **original stock firmware**, do not lose it, this is how you revert.

Now click "Write Flash", click Yes, and select the firmware you just made in MCSE.
Click Write. When it finishes, close Flash Utility.

**Now restart your computer.**

---

## Part 3 — Configure ImgBurn

Open ImgBurn. Go to Tools > Settings > Write, and uncheck "Perform OPC Before
Write". Everything else on that tab stays default.

Go to the I/O tab, Page 2:

- Buffer Size: `71` or `73` (mine is 71)
- Check "Enable Buffer Recovery"
- Buffer Recovery Thresholds: Main `25%`, Device `50%`
- Average Disk Queue Length: `1.0`

Click OK.

**The layer break matters.** Always check the `.dvd` file that comes with your
backup for the LayerBreak value, for example Borderlands 2 was
`LayerBreak=2133520`. That number has to go into ImgBurn under Tools > Settings >
Write > "Sector Specified" > "Sector In L0". **Layer breaks are different for
every game, always double check this.**

Click "Write Image File to Disc", select your game, set write speed to 2.4x, then
click the cog wheel with the check mark (bottom right of the Settings box). Click
"LITE-ON" and set:

- Force HyperTuning: **DISABLED**
- Online HyperTuning: **DISABLED**
- OverSpeed: **DISABLED**
- SmartBurn: **ENABLED**
- Clear OPC History: set to "Clear" and apply

> **Before every single burn, clear your OPC history.** Second drop-down set to
> "Clear", click Change, it should say "Successful". I cannot stress this enough.
> Before every burn, clear OPC history.

On K-Probe: never used it, never will. After this method I never had a bad burn, a
frozen game, or any problems, so scanning was pointless to me. Do as you like.

## Important notes

- Your drive is now flashed for Memorex specifically.
- You will save a lot of money not buying Verbatim.
- You can always revert to stock with Flash Utility and your saved dump.
- **Always clear OPC history before every burn.**

That is it. Enjoy.
