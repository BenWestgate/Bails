# Bitcoin QR

Choose **CipherStick** > **Bitcoin QR**.
Keep QR images open until scanned. Close the camera window to cancel;
scanning also stops after three minutes.

## Set up a watch-only wallet

1. On the CryoStick, choose **Export Watch-Only Wallet** and select your
   loaded signing wallet.

2. On the CipherStick, choose **Scan QR** and enter a new wallet name.
   A name starting with `/tmp/` is forgotten at shutdown; see
   [Keep no wallet on either stick](CRYOSTICK.md#keep-no-wallet-on-either-stick).

3. Select the imported wallet in Core. Find addresses and labels under
   **Window** > **Receiving addresses**.

The export contains public descriptors and labels, without private keys.
Each receive and change pair travels as one `<0;1>` descriptor, keeping its
range, next address index and earliest timestamp. If a signet node is running, Bitcoin QR uses signet.
Saved payment requests are not copied; later changes do not synchronize.
If the name already exists, scan again and choose another name.
If import fails, the new wallet may be incomplete. Do not use it until fixed.

## Check a receiving address

On the CryoStick, open your signing wallet and choose **Scan QR**.
Scan the address shown by your online wallet. All open wallets are checked.

An address match only means the wallet recognizes it. It does not prove
that you can spend, or that nobody else has the keys. A watch-only wallet
cannot sign. Verify the spending policy and required keys before sending
funds. For an encrypted wallet, make sure you can unlock it.

## Pay a scanned address

On the CipherStick, choose **Scan QR** and scan the payee's address.
If no open wallet owns it, choose **Pay in Bitcoin Core** to fill the
**Send** tab, with any amount and label from a `bitcoin:` URI.
A CryoStick only checks addresses.

## Move a transaction for signing

1. In Core, prepare the payment and choose **Create Unsigned**, then
   **Copy to Clipboard**.

2. Choose **Send PSBT**, paste the text, and click **OK** to show its QR.

3. On the other computer, choose **Scan QR**, then **Copy PSBT to clipboard**.

4. In Core, select your wallet and choose **File** >
   **Load PSBT from clipboard**. Keep the **Received PSBT** window open
   until the transaction appears, then close it.

5. Check the recipient, amount, change, and fee before signing.

6. Copy the signed PSBT from Core and repeat the transfer back to the
   CipherStick. Review it in Core before broadcasting.

The tool never unlocks, signs, or broadcasts. QR transfers are unencrypted.
Sending uses explicit paste; unrelated clipboard contents are not read.

## Test a spend before large deposits

A matching address shows the wallet can receive, not that you can spend.
Before a large deposit, prove that your codex32 backup and CryoStick can
sign:

1. Receive a small amount and wait for it to confirm.

2. On the CipherStick, choose **Receive** for a new address of the same
   wallet, then send the coins there by
   [moving the transaction for signing](#move-a-transaction-for-signing).
   On the CryoStick, sign with a wallet freshly restored from your
   codex32 shares, such as a
   [memory-only wallet](CRYOSTICK.md#keep-the-signing-wallet-in-memory-only).

3. Check that the transaction confirms and the balance returns, less
   the fee.

If the CryoStick cannot fully sign, even with the wallet unlocked, do
not deposit to it until a test spend succeeds.

Until a funded wallet has sent once, the CipherStick reminds you each time
Bitcoin Core starts, once it has synced.

## Use encrypted removable storage instead

If there is no webcam or a QR is too large, use a separate encrypted USB
stick or microSD card. Unlock it only while needed, then lock and eject it.
Keep the transfer media separate from both system sticks. Do not plug
the CryoStick into the online computer. This avoids exposing either
system's Persistent Storage to the other computer.

Encryption protects a lost transfer stick; it does not make its files
trustworthy. Prefer QR transfers when the data fits in one QR.

For wallets, use Core's **File** > **Export watch-only wallet** on the
CryoStick, then **File** > **Restore Wallet** on the CipherStick.
Transfer only that export, never the signing wallet.

For transactions, save the PSBT in Core and use **File** >
**Load PSBT from file** on the other computer. After signing, return the
signed file, review it, and broadcast in Core.
