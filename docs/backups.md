# Backups

Read this after setup, before you deposit more than you can afford to
lose. It covers backup CipherSticks and codex32 shares.

## Choose a backup USB stick

1. Equal size to your primary CipherStick helps avoid pruning.
2. A fast write speed makes backing up faster.
3. Industrial SD cards and may retain data longer than "MLC" or "TLC" USB sticks.
4. Your backup USBs won't need fast read performance and can be cheaper models.

## Make a backup CipherStick

Get a USB stick at least the same size  as your current CipherStick then:

1. Close Bitcoin Core (Ctrl+Q)
2. Wait for it to shutdown safely
3. Applications > Tails Cloner
4. Check "Clone the Current Persistent Storage"
5. Select your target USB stick (or SD card)
6. You will be prompted for a passphrase
  - We recommend using the same one as the current Persistent Storage so that it is easier to remember
  - You could use an off-site codex32 share as the passphrase if you're worried about forgetting your passphrase
    - Just don't store that share in the same place as the backup USB stick!! 
7. The device will be turned into an exact copy of your current CipherStick.
8. Test it if you'd like, then store it some place cool and safe from tampering.

If you want to use a smaller USB stick for the backup you may have to prune your current block chain data first so that it will fit. You can find this setting in Bitcoin Core > Options.
![image](https://github.com/BenWestgate/Bails/assets/73506583/0eca8bfb-1ea5-466c-bdb2-929936c7347e)

## Store your backup CipherStick

1. Keep it under lock and key and/or hidden and ideally in a tamper evident way.
   - If someone skilled tampers with your CipherStick _**and** you use it without noticing_ they could monitor your activity or steal your bitcoins.
   - This is true of all Bitcoin wallet hardware, I am just honest, unlike some marketers.
2. Keep it cool, high temperatures can cause premature data loss.
3. Make your backup CipherStick look different from your current CipherStick.
4. We recommend using the same passphrase as your current Tails so it is easier to remember.
5. Update or create a new backup CipherStick at least every 6 months, more often without A/C.
6. You can use a third USB stick to create a new backup CipherStick to quickly replace an off-site backup CipherStick.

## Restore from codex32 shares

No. Codex32 shares can be entered in any order until the recovery threshold is reached. The removed legacy CipherStick wallet flow is no longer the supported restoration interface.
