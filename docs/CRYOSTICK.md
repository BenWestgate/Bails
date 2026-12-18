# CryoStick: an offline signing USB stick

A CryoStick is a copy of your CipherStick that never goes online. You
create your wallet on it and sign with it. Your CipherStick keeps a
watch-only copy of the wallet, so it can show your balance and receive,
but it cannot spend.

This adapts Bitcoin Core's [offline signing
tutorial](https://github.com/bitcoin/bitcoin/blob/master/doc/offline-signing-tutorial.md).
Files cross between the computers as QR codes instead of on a USB stick,
the offline computer runs a copy of your CipherStick, and the signing
wallet is filled from your codex32 backup.

| | CipherStick | CryoStick |
|---|---|---|
| Network | Online, over Tor | Never online |
| Desktop | Tails blue | Red |
| Launcher icon | Orange and purple | Ice blue and navy |
| Wallet | Watch-only | Signing wallet, created with codex32 |

## Make a CryoStick

1. Set up a CipherStick as usual, but don't create a wallet yet.
2. After Bitcoin Core installs, CipherStick asks **Make a CryoStick?**
   Choose **Make CryoStick** and back it up to a second USB stick in Tails
   Cloner. If you chose **Not Now**, open **CipherStick** > **Backup**
   later, before you create a wallet.
3. Mark the copy and the offline computer, for example with tape, so you
   never mix them up.
4. Disable networking on the offline computer in its BIOS, or remove the
   Wi-Fi card.
5. Start Tails from the copy. In the Welcome Screen, unlock your Persistent
   Storage first, then choose **+** (Additional Settings) > **Offline Mode**.
   If the CipherStick saved its Welcome Screen settings, unlocking restores
   them and turns Offline Mode off again. Do not set an Administration Password.
6. CipherStick sees that Offline Mode was selected and asks
   **Make a CryoStick?** Choose **Make CryoStick**.
7. If the **Welcome Screen** feature of the Persistent Storage is not
   enabled, CryoStick opens Persistent Storage and waits for you to turn it on.
8. If CryoStick finds physical network hardware, shut down and disable or
   remove it. **Continue Anyway** makes the USB stick a CryoStick despite
   the hardware warning.
9. The desktop turns red and the launcher shows the CryoStick icon. Open
   **codex32** and create your signing wallet. To keep it in memory only,
   follow [Keep the signing wallet in memory only](#keep-the-signing-wallet-in-memory-only)
   instead.

CryoStick hides Tails' Network applications, not CipherStick's apps.
The Internet menu disappears; find **Bitcoin Core (signet)** under **Office**.
Signet is not added to the dock favorites.

Always start Tails in **Offline Mode** and keep networking disabled or removed.
CryoStick checks after login, so it cannot protect you before then.

If CryoStick warns that it must shut down, unplug any network cable and let it
shut down. Closing the warning will not stop this. If the computer stays on,
turn it off. Next time, unlock your Persistent Storage, then select **Offline
Mode** in the Welcome Screen.

CryoStick also checks at every login that the **Welcome Screen** Persistent
Storage feature is enabled. If it is not, CryoStick opens Persistent Storage
and waits until you enable it, so Offline Mode is saved for future starts.

If Linux exposes a physical network interface while Offline Mode is active,
CryoStick warns you to shut down and disable or remove the hardware, while still
allowing you to continue the current session if you choose.

If physical surveillance is a concern, we recommend using a laptop on
battery power when handling recovery secrets or signing offline.
A connected power cable is a potential side channel, even when the battery
is not charging. Unplugging it removes that connection, not every side
channel. Battery operation is optional.

Every device you plug in is more hardware to trust. Use a wired keyboard
and mouse, never Bluetooth: a compromised keyboard can log the secrets you
type. An old laptop needs neither, and is easier to keep tamper-evident.
Paint its case screws with glitter nail polish, photograph the pattern,
and keep the laptop in a safe or a tamper-evident bag between uses. If the
pattern has changed, someone may have opened it.

## Move the watch-only wallet to your CipherStick

With Bitcoin Core open, choose **CipherStick** > **Bitcoin QR**.
See [Bitcoin QR](BITCOIN_QR.md) to transfer a watch-only wallet, check receiving
addresses, and move transactions for signing. The guide also explains file
transfer using encrypted removable storage when a webcam is unavailable or a
QR is too large.

## Practise on signet

Signet coins are free and worthless, so try the whole flow there first.
Bitcoin Core keeps signet wallets apart from your real ones.

1. On each stick open
   **Bitcoin Core (signet)** from the **Applications** menu.
   Mainnet can keep synchronizing while you practise.
2. On the CryoStick, open **codex32** and create a signing wallet. Choose
   signet if codex32 asks which network to use. Then
   [move the watch-only wallet](#move-the-watch-only-wallet-to-your-cipherstick)
   to the CipherStick.
3. In Tor Browser, get coins for a **Receive** address from a signet
   faucet, such as <https://signetfaucet.com>. Then
   [send some](BITCOIN_QR.md#move-a-transaction-for-signing).

On an older installation, edit Persistent Storage's
`dotfiles/.bitcoin/bitcoin.conf` before its first `[main]` line: delete
`rpcport=17600` and add `server=1` and `proxy=127.0.0.1:9050`. Then
restart Bitcoin Core (signet).

Close **Bitcoin Core (signet)** when you are done practising. Mainnet can continue running.

## Keep the signing wallet in memory only

Bitcoin Core normally saves wallets in your Persistent Storage. If you
would rather keep nothing about the signing wallet on the CryoStick, give
it a name that starts with `/tmp/`. Tails keeps `/tmp` in the computer's
memory and erases it when you shut down. Decide before you create the
wallet: a wallet already saved in Persistent Storage stays there.

1. In Bitcoin Core, choose **File** > **Create Wallet**. Name it, for
   example, `/tmp/signing`. Tick **Encrypt Wallet** and
   **Make Blank Wallet**, click **Create** and choose a passphrase.
2. Open **codex32** and choose the wallet `/tmp/signing` to fill it from
   your codex32 backup.
3. Sign as usual.
4. Before you shut down, choose **File** > **Close Wallet**.

The wallet is gone after every shutdown, so repeat steps 1 and 2 each
time you need to sign. Only the wallet's name is saved in Persistent
Storage, and **Close Wallet** removes it.

If you forget to close the wallet, Bitcoin Core shows
"Skipping -wallet path that doesn't exist" at its next start. Click
**OK**: codex32 can't reach Bitcoin Core until you do. To stop the
message, create a wallet with the same name again and close it.

## Update a CryoStick

Only update a CryoStick when a release fixes something that matters
offline, such as signing, codex32 or a Tails security problem. Every
update puts new code on the computer that holds your keys.

An update is only as safe as the CipherStick it comes from.

On a CryoStick, **Settings** > **Update CryoStick** shows these steps.
You need a spare USB stick named `TRANSFER`. Keep it with you until you
finish.

Before you start, make a backup CryoStick if you don't have one: on the
CryoStick, choose **Apps** > **Tails** > **Tails Cloner**, select
**Clone the current Persistent Storage** and clone to a new stick. The
backup stays on the old version, so if the update stops you signing,
use the backup.

1. On the CipherStick, install any Tails upgrade it offers, so the
   CryoStick gets the latest Tails in step 3. Then use **Update
   CipherStick** and **Update Bitcoin Core**, and open **codex32** once
   so it installs its update.
2. Plug in the transfer stick, open **Console** and copy the updates:

   ```bash
   tar -cf /media/amnesia/TRANSFER/update.tar \
       -C /live/persistence/TailsData_unlocked/dotfiles \
       --exclude=.local/state --exclude=.local/share/bitcoin \
       .local .config/autostart
   ```

3. Start the CipherStick on the offline computer, plug in the CryoStick
   and choose **Apps** > **Tails** > **Tails Cloner**. Leave **Clone the
   current Persistent Storage** unselected, so the CryoStick keeps its
   own, and click **Upgrade**. See [Upgrading by cloning from another
   Tails](https://tails.net/doc/upgrade/clone/).
4. Start the CryoStick, plug in the transfer stick, open **Console** and
   install the updates. `rsync --delete` also removes files the new
   version dropped. If `tar` reports an error, nothing is changed:
   copy the archive again from step 2.

   ```bash
   stop-btc
   mkdir -p /tmp/update
   tar -xf /media/amnesia/TRANSFER/update.tar -C /tmp/update &&
       cd /live/persistence/TailsData_unlocked/dotfiles &&
       rsync -ac --delete --exclude=/state --exclude=/share/bitcoin \
           /tmp/update/.local/ .local/ &&
       rsync -ac --delete /tmp/update/.config/autostart/ .config/autostart/
   ```

5. Restart. CryoStick restores its own launcher name and icon when you
   log in.
6. Once the updated CryoStick has signed a transaction, update the
   backup the same way, from step 3. Then delete `update.tar` from the
   transfer stick.
