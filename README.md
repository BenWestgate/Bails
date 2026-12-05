# <picture><source media="(prefers-color-scheme: dark)" srcset="docs/balls-dark.png"><img alt="Balls: Bitcoin anonymous live low-profile system" src="docs/balls.png"></picture>

# CipherStick (formerly known as "Bails")

CipherStick is the most private way to transact and store bitcoin. It ensures your money is protected from surveillance, censorship, and confiscation, leaving no trace of your Bitcoin use on the computer or the Internet. Combining Bitcoin Core and Tails, CipherStick offers strong anonymity for transactions and secure encrypted storage.

## Bitcoin Core on Tails

Bitcoin Core and Tails are relied upon by millions to safeguard their online privacy and security, particularly in sensitive and high-risk situations. This repository provides a script to install Bitcoin Core on Tails.

The legacy Codex32 wallet create/restore flow has been removed. The **codex32** application installs CipherStick's pinned `python-codex32` GUI into Persistent Storage on first use. Start Bitcoin Core, open **codex32**, choose **Restore my wallet**, enter the required shares, and verify the recovered master fingerprint against your separately stored wallet record before Bitcoin Core is changed. If the record is unavailable, the GUI shows the recovered fingerprint and requires an explicit warning acknowledgement before restore.

Bitcoin Core connects to the Bitcoin network to download and validate blocks and transactions, featuring a user-friendly interface and built-in wallet.
- [Bitcoin Core :: About](https://bitcoincore.org/en/about/)


Tails is a portable operating system that defends against surveillance and censorship, exclusively utilizing the Tor anonymity network.
- [Tails - How Tails works](https://tails.net/about/index.en.html)


## Why use Bitcoin Core?

### Full Validation

Bitcoin Core ensures the validity of every block and transaction, this protects you from counterfieting and **prevents miners and banks from seizing control of Bitcoin**.

[Learn about full validation](https://bitcoin.org/en/bitcoin-core/features/validation)

### Excellent Privacy

Bitcoin Core provides **exclusive privacy features**, making it challenging for anyone to link your transactions to you.

[Discover the privacy advantages](https://bitcoin.org/en/bitcoin-core/features/privacy)

# How to Install

## You need
- **1 USB stick** or memory card, 32 GB minimum
    - If you need a USB stick, see our [recommended USB sticks](https://github.com/BenWestgate/Bails/blob/master/docs/FAQ.md#what-type-of-flash-drive-should-i-get) for top speed
- **3 GB of RAM** computer made in the last 15 years
    - If you need a computer, see our [recommended computers](https://github.com/BenWestgate/Bails/blob/master/docs/FAQ.md#i-dont-have-a-computer-what-type-should-i-get) to save money
- **A smartphone** to follow the instructions
- **Pen or pencil**
- **Couple pieces of paper**
- **Hard surface** to write on
- **1 hour in total** 1.8 GB to download, ½ hour to install Tails, ¼ hour to setup CipherStick

## Your steps

First, open these instructions on another device. 

![image](https://user-images.githubusercontent.com/73506583/203773811-b157925d-404f-4b91-bd86-6d2e6b454a59.png)

In the next steps, you will shut down the computer. To be able to follow the rest of the instructions afterwards, you can either:
- Scan this QR code on your smartphone or tablet:    
   ![image](https://github.com/BenWestgate/Bails/assets/73506583/72496200-fa4f-4ce3-94de-06cc88296e73)
- Print these instructions on paper.
- Take note of the URL of this page:
   ```
   https://github.com/benwestgate/bails#install-steps
   ```

### Install steps

1. [Install Tails](https://tails.net/install/index.en.html) to a USB stick or memory card (minimum 32 GB of capacity).
   - If you know someone you trust who uses CipherStick already, you can [install by cloning](https://github.com/BenWestgate/Bails/tree/master#cipherstick-is-shareware) their CipherStick.
1. [Start Tails](https://tails.net/doc/first_steps/start/index.en.html).
   - At the [Welcome Screen](https://tails.net/doc/first_steps/welcome_screen/index.en.html), ignore "Create Persistent Storage" and click "Start Tails".
     - CipherStick will help you set up Persistent Storage later.
   - If you installed by cloning from another CipherStick, enter your temporary [Persistent Storage](https://tails.net/doc/first_steps/welcome_screen/index.en.html#index3h1) passphrase, click "Unlock Encryption", and then click "Start Tails".
1. [Connect to a local network](https://tails.net/doc/anonymous_internet/networkmanager/index.en.html#index1h1).
1. [Connect to Tor](https://tails.net/doc/anonymous_internet/tor/index.en.html) when the _Tor Connection_ window appears.
   - If you cloned CipherStick, skip to step 7.
1. Open a terminal. Choose **Applications** ▸ **Utilities** ▸ **Terminal**.
1.  Type or Paste the following in Terminal, then press Enter:
    ```bash
    git clone https://github.com/benwestgate/bails&&bails/b
    ```
1. Follow the instructions on Screen.
1. You're Done!
   - [Share your feedback, questions and suggestions](https://github.com/BenWestgate/Bails/issues/new) to make CipherStick even better!

### After setup

These guides are also in **CipherStick** ▸ **Help** ▸ **Guides**.

1. [Make a CryoStick](docs/CRYOSTICK.md#make-a-cryostick) to create your wallet and sign offline, and [practise on signet](docs/CRYOSTICK.md#practise-on-signet).
1. [Back up](docs/FAQ.md#how-do-i-make-a-backup-cipherstick) after the first sync and [keep backups safe](docs/FAQ.md#how-should-i-handle-my-backup-cipherstick).
1. [Check a receiving address](docs/BITCOIN_QR.md#check-a-receiving-address) and [test a spend](docs/BITCOIN_QR.md#test-a-spend-before-large-deposits) before large deposits.
1. [Leave it unattended safely](docs/FAQ.md#what-should-i-do-before-leaving-cipherstick-or-cryostick-unattended) and [keep it updated](docs/FAQ.md#how-do-i-update-cipherstick).
   
### CipherStick is [shareware](https://en.wikipedia.org/wiki/Samizdat).

- To share this free open-source software with family and friends, choose **Applications** ▸ **Office** ▸ **CipherStick** ▸ **Clone**.

#### Why clone CipherSticks?

- Sharing hand-to-hand prevents censorship and surveillance.
- Cloning CipherStick saves them considerable setup time and boosts your backup resillience. A win-win situation!

# Support resources

For support and discussion join our [telegram channel](https://t.me/bails_support).

For more reading checkout our [Frequently Asked Questions](docs/FAQ.md).

To contact Ben Westgate by email `benwestgate@protonmail.com`.

## Advantages and Disadvantages

For a discussion on the pros and cons of using CipherStick, refer to the [detailed document](docs/Advantages_and_Disadvantages.md). It describes the unique features and limitations of the CipherStick platform.

## Source Code Headers

Every file containing source code must include copyright and license
information. This includes any JS/CSS files that you might be serving out to
browsers. (This is to help well-intentioned people avoid accidental copying that
doesn't comply with the license.)

MIT header:

    Copyright (c) 2025 Ben Westgate
    
    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:
    
    The above copyright notice and this permission notice shall be included in
    all copies or substantial portions of the Software.
    
    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
    THE SOFTWARE.
