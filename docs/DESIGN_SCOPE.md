## Current supported installer scope

The current alpha installs and configures Bitcoin Core on Tails. CryoStick adds an offline signing device:

- Download and verify Bitcoin Core.
- Help configure Tails Persistent Storage for Bitcoin Core.
- Install and configure Bitcoin Core on Tails.
- Provide passphrase memorization assistance.
- Install the pinned `python-codex32` graphical application for codex32 backup and recovery.
- Mark a copied CipherStick as a CryoStick, with a distinct desktop and launcher icon.
- Check Tails **Offline Mode** on every CryoStick login.
- Transfer watch-only wallet data and PSBTs using **Bitcoin QR**.
- Remind you to back up after the first sync.

No general-purpose wallet coordinator is bundled or installed. Bitcoin Core owns wallet creation, watch-only descriptors, PSBT signing and broadcast; `python-codex32` handles codex32 backup and recovery through Core.

The legacy custom wallet and bundled codex32 implementation have been removed. The pinned `python-codex32` application replaces their backup and recovery functions. The current Clone and Backup menu actions remain unfinished work.

## Current CryoStick offline-signing scope

[CryoStick](CRYOSTICK.md) is the offline signer. Its red desktop and launcher set it apart from the online CipherStick.

- At every login it first turns networking and radios off with `nmcli`. If Tails was not started in **Offline Mode**, it then warns, stops Tor Connection Assistant and Bitcoin Core, and shuts down.
- It asks you to turn on the **Welcome Screen** Persistent Storage feature, so Tails remembers Offline Mode, and warns if network hardware is present.
- The signing wallet can stay in Persistent Storage or live in memory under `/tmp/`, which is lost at shutdown.
- [Bitcoin QR](BITCOIN_QR.md) moves watch-only wallets and PSBTs between the sticks and checks receiving addresses. It never signs or broadcasts. [Encrypted removable storage](BITCOIN_QR.md#use-encrypted-removable-storage-instead) works where QR doesn't.

## Clone and backup privacy boundary

The **Clone** and **Backup** menu actions are unfinished (#358). A clone for someone else must not carry your wallets or recovery secrets; a private backup may. Tails Cloner copies Persistent Storage only when **Clone the current Persistent Storage** is selected.

## Legacy MVP scope

The historical MVP included the following goals. Items in this section describe past implementation intent, not current support guarantees:

- Create and restore a codex32 seed backup.
- Create a standard derivation-path wallet from a codex32 seed.
- Encrypt wallet material with a memorized passphrase.

## In progress or planned

- Fresh-Tails handoff with explicit, user-selected data transfer.
- Use AssumeUTXO to shorten time to usefulness.
- Safe Clone and private Backup menu actions.
- Panic-mode and encrypted wallet enhancements.

## Future multisig and inheritance scope

No supported multisig or inheritance coordinator exists today. Potential future work includes:

- coordinating multisig with established external software rather than implementing another coordinator in CipherStick;
- multi-party inheritance policies;
- time-based recovery policies;
- additional independently backed signing devices.

These future designs require separate threat models, tests, and review before they are presented as supported security properties.
