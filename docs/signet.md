# Practise on signet

Read this before you use real bitcoin. It works on a CipherStick alone
or with a CryoStick.

Signet coins are free and worthless, so try the whole flow there first.
Bitcoin Core keeps signet wallets apart from your real ones.

1. On each stick open
   **Bitcoin Core (signet)** from the **Applications** menu.
   Mainnet can keep synchronizing while you practise.
2. On the CryoStick, open **codex32** and create a signing wallet. Choose
   signet if codex32 asks which network to use. Then
   [move the watch-only wallet](offline-signing.md#move-the-watch-only-wallet-to-your-cipherstick)
   to the CipherStick.
3. In Tor Browser, get coins for a **Receive** address from a signet
   faucet, such as <https://signetfaucet.com>. Then
   [send some](bitcoin-qr.md#move-a-transaction-for-signing).

On an older installation, edit Persistent Storage's
`dotfiles/.bitcoin/bitcoin.conf` before its first `[main]` line: delete
`rpcport=17600` and add `server=1` and `proxy=127.0.0.1:9050`. Then
restart Bitcoin Core (signet).

Close **Bitcoin Core (signet)** when you are done practising. Mainnet can continue running.
