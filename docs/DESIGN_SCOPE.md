## Current supported installer scope

The current alpha is primarily an installer and configuration layer for a dedicated Tails USB:

- Download and verify Bitcoin Core.
- Help configure Tails Persistent Storage for Bitcoin Core.
- Install and configure Bitcoin Core on Tails.
- Provide passphrase memorization assistance.
- Install the pinned `python-codex32` graphical application for codex32 backup and recovery.

No general-purpose wallet coordinator is bundled or installed. The supported `python-codex32` application is limited to codex32 backup and recovery through Bitcoin Core.

The legacy custom wallet and bundled codex32 implementation have been removed from this repository. Their supported replacement is the pinned `python-codex32` application. The menu runs Tails Cloner as Clone while no wallets or keys are saved in Persistent Storage, and as Backup once they are.

## Legacy MVP scope

The historical MVP included the following goals. Items in this section describe past implementation intent, not current support guarantees:

- Create and restore a codex32 seed backup.
- Create a standard derivation-path wallet from a codex32 seed.
- Encrypt wallet material with a memorized passphrase.

## In progress or planned

- Fresh-Tails handoff with explicit, user-selected data transfer.
- Reminders after initial block download to create a backup.
- Use AssumeUTXO to shorten time to usefulness.
- Watch-only and panic-mode wallet workflows.
- Optional codex32 QR workflows.

## Future offline signing scope

No supported offline-signing implementation exists today. Potential future work includes:

- an amnesic/stateless signer that recovers a signing wallet from codex32 shares and forgets private keys on shutdown;
- descriptor and PSBT transfer across an air gap;
- offline read-only signing devices;
- watch-only wallets for monitoring savings.

## Future multisig and inheritance scope

No supported multisig or inheritance coordinator exists today. Potential future work includes:

- coordinating multisig with established external software rather than implementing another coordinator in CipherStick;
- multi-party inheritance policies;
- time-based recovery policies;
- additional independently backed signing devices.

These future designs require separate threat models, tests, and review before they are presented as supported security properties.
