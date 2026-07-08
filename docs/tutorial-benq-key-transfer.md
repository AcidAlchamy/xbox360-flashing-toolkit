# Extracting a BenQ key and flashing it to a new drive

> Original guide by Acid Alchamy, circa 2012. This covers moving a dead or
> retired BenQ drive's key onto a new BenQ drive, which was how you revived a
> console whose original drive had failed, using a donor drive of the same type.

The BenQ (VAD6038) was the friendliest drive to work with. The key extraction was
one click, which made these transfers straightforward compared to LiteOn.

## Extract the old BenQ drive's key

1. Hook up the original BenQ drive.
2. Go to the **MTK Flash 32** tab.
3. Click **BenQ Unlock**.
4. Click **Read**.
5. Save the `OldKey.bin` file. This file contains your old BenQ's key.

## Set up the new drive with that key

1. Unplug the original drive.
2. Hook up the new BenQ drive.
3. Click **BenQ Unlock**.
4. Go to the **Firmware Tool 32** tab.
5. Open `OldKey.bin` in the Source. This is the file with your old BenQ's key.
6. Open the most recent LT+ firmware that matches your drive revision (for
   example `LTPlus-0442-v3.0`) in the Target.
7. Click **Spoof Source to Target**.
8. Click **Save to File**.
9. Click **Write**.
10. Back on the **MTK Flash 32** tab, click **ATA/Outro Reset**.

Done. The new drive now carries the old drive's identity and reads backups.
