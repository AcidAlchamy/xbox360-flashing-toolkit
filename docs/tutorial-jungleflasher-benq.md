# Flashing a BenQ drive in JungleFlasher (short version)

> Original quick-reference by Acid Alchamy. The condensed sequence for flashing a
> single BenQ drive in place, once you already have it connected.

1. Go to the **MTK Flash** tab.
2. Set the I/O Port to your SATA CD-ROM (the BenQ).
3. Click **BenQ Unlock**.
4. Flashing Tasks > **Intro / Device ID**.
5. Flashing Tasks > **Read**.
6. **Save the stock BenQ firmware somewhere safe** when prompted (click Yes).
7. Click **Spoof Source to Target**, a few times if needed, until Target = Source.
8. If that is correct, go back to the **MTK Flash** tab.
9. Flashing Tasks > **Write**.
10. Flashing Tasks > **Outro / ATA Reset**.

That is the whole flash. Always keep the stock firmware dump you saved in step 6,
it is your only way back to a clean drive.
