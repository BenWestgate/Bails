# Before use
## What is CipherStick?

It's first and foremost easy to use, free, quick to setup and very private.

CipherStick grew from the question:
> How could everyone keep using Bitcoin easily and safely were it banned?

Because projects like **CipherStick** exist and work, the more people who use them, the less likely Bitcoin bans will ever be attempted.

I believe it's extremely secure in relation to the effort it takes to setup and use: you get an isolated security focused free and open-source operating system, strong encryption, Tor, verified signatures, and a Bitcoin Core full node in under an hour. Codex32 backup tooling is maintained separately from CipherStick's removed legacy wallet implementation. And it doesn't need a dedicated PC, just a dedicated USB stick.

Other options with similar privacy and setup time span either: aren't free, are more error prone and/or give weaker security. 

CipherStick does not make the most secure setup possible yet: offline multi-sig airgapped signing. It is meant for regular or occasional, high privacy transacting not storing National Treasures but a cold storage wallet for savings will come after Beta testers give feedback what they want to see next.

CipherStick would be appropriate for up to half a year's expenses. Life savings need multi-signature, offline, airgapped signers.

## How much storage do I need on my test laptop?

You don't need any storage available on your test laptop. You just need a 32+ GB USB stick, the whole thing runs from that USB and leaves your laptop storage untouched.

## How does it run on 32GB USB sticks, I thought the blockchain was 600+ GB?

CipherStick uses [pruning](https://bitcoin.org/en/release/v0.12.0#wallet-pruning) when the USB stick is less than 1 TB. All block chain data will be downloaded and verified but the oldest blocks will be removed so your USB stick does not run out of space. Unless you wish to restore an old wallet, this doesn't matter.

## What is the difference between Codex32, Shamir Secret Sharing and Multisig?

[Andrew Polestra: What is Shamir Secret Sharing and how does it compare to Multisig?](https://youtu.be/jDjEEX0ASxY?si=vooa8JA858EmRME6&t=1209)

## Why not just buy a hardware wallet?

A hardware wallet you cannot open is not automatically safer. Gregory Maxwell [made this point](https://www.reddit.com/r/Bitcoin/comments/1x34e38/comment/pfb1g4c/) about a tampered hardware wallet:

> OTOH, this attack was detected because people could open it up …

A sealed device hides implants from its owner as well as from attackers. Its safety then rests on nobody being able to build a convincing fake, and manufacturers often outsource production. Buying Bitcoin-specific hardware can also leave a record that links you to owning bitcoin.

In [an earlier thread](https://old.reddit.com/r/Bitcoin/comments/jp2fp3/opinion_regarding_security/) he called hardware wallets "opaque, largely unauditable", and said altcoin support pushes them onto weaker cryptographic code that is harder to review. On the supply chain he wrote:

> The badness of the supply chain vulnerability is so severe that I just cannot recommend a hardware wallet except for casual low/moderate value use

He recommends an old laptop that never goes online instead.

CipherStick runs Bitcoin Core on an ordinary laptop you already have. For offline signing, a [CryoStick](CRYOSTICK.md) turns an old laptop into a signer that never connects to a network. CryoStick is still experimental: it cannot yet check receive addresses, so see its [still to do](CRYOSTICK.md#still-to-do) list before trusting it with savings.

For large savings, Maxwell suggests a 2-of-2 multisig wallet. One key is on a tamper-evident hardware wallet, and the other is on an independent open-source signer, such as Bitcoin Core signing PSBTs on an old Linux laptop. Then a compromised device or supply chain cannot spend on its own. CipherStick does not set up this multisig for you yet; see [future multisig scope](DESIGN_SCOPE.md#future-multisig-and-inheritance-scope).

## When I’m installing Tails, I should Create Persistent Storage, right?

**No!** CipherStick will create the Persistent Storage for you. You will miss important steps if you try to set this up yourself before running the `git clone https://github.com/benwestgate/bails&&bails/b` command. If you do this and did not select a long passphrase consisting of 4-7 random words you MUST restart, delete your persistent storage and start over.

## I don't have a USB stick, what one should I get?

CipherStick will work well on most USB sticks if your computer has at least 8 GB of memory. Tails will start and Bitcoin Core will sync and shutdown much faster if the drive has high "IOPS". This performance is not commonly advertised on the package so here are some models that are top performers, using one of these will reduce your startup and initial sync time by 50-90%:

USB sticks with SSD-like performance:
- [Kingston DataTraveler Max Type-C USB](https://amzn.to/3OpMELw)
- [Kingston DataTraveler Max Type-A USB](https://amzn.to/3Yie7DL)
- [PNY PRO Elite V2 USB](https://amzn.to/43QbJ8p)
- [Corsair Flash Voyager GTX USB](https://amzn.to/47joyLm)
- [HP x796w USB](https://amzn.to/3Qq7SeU)
- [Lexar JumpDrive P30 USB](https://amzn.to/3KnHNcz)

Portable SSDs aka USB sticks with SSD-like performance:
- [Transcend ESD310C Portable SSD](https://amzn.to/44U2OUv)
- [Netac Portable SSD Dual Interface](https://amzn.to/3DOD4wR)
- [SSK SSD Solid State Flash Drive](https://amzn.to/3Qpgoer)

If a portable SSD or NVMe stick does not start Tails, choose **Tails (External Hard Disk)** in the boot menu. See [Starting Tails from an external hard disk](https://tails.net/doc/advanced_topics/external_hard_disk/index.en.html).

USB sticks with at least double the typical IOPS performance (may be cheaper)
- [SanDisc Extreme Pro USB](https://amzn.to/3KngiA0)
- [SAMSUNG FIT Plus USB](https://amzn.to/3OjRmdY)
- [SAMSUNG Type-C USB](https://amzn.to/3rTpQfM)
- [SAMSUNG BAR Plus USB](https://amzn.to/45hxyyR)
- [Transcend Jetflash 920 USB](https://amzn.to/3KqNh6z)
- [Transcend Jetflash 930C USB](https://amzn.to/3q8pu4B)

MicroSD memory cards with at least double the typical USB stick's IOPS performance (cheaper)
- [SanDisc Extreme microSD](https://amzn.to/3KraGF7)
- [SAMSUNG PRO Plus microSD](https://amzn.to/3Qn9INK)
- [SAMSUNG EVO Select microSD](https://amzn.to/3Km8sXd)
- [Silicon Power Superior microSD](https://amzn.to/3OHoBZZ)

1 TB of storage is needed to not prune the block chain. This allows your node to fully support the network serving all historical blocks, but it doesn't personally help you unless you have a 10 year old wallet to restore.
With AssumeUTXO, a 64 GB stick syncs in a few hours: in one test over Tor the snapshot downloaded in about 2.5 hours and the node was fully synced about 5.5 hours after setup. A 32 GB stick also tries AssumeUTXO, with only about 1 GB left for blocks; if it doesn't fit, it syncs from 2009, which 8 GB laptops are known to do in under 4 days. Once you are synced, every USB stick and computer will perform well.

## I don't have a computer, what type should I get?

In addition to [Tails' recommendations](https://tails.net/doc/about/requirements/index.en.html), here are some CipherStick specific tips for selecting a computer to buy, buy and return, rent or borrow to complete the initial sync as fast as possible:

1. **New computers may be better if paranoid.** There are more opportunities in the supply chain to compromise a used, renewed, open-box or refurbished computer. But these options are reasonably safe if the seller does not know you intend to use the computer for Bitcoin. Paying with cash is another step to prevent linking your identity to the computer.

2. **Avoid computers with 4 GB of RAM or less**, they will force your USB stick to work much harder, wearing it out prematurely. On 4GB RAM, without one of the "SSD-like" drives above, the background check of the full history runs much slower. 8 GB RAM is better and 16 GB RAM is best.

3. **Choose Windows, MacOS or Linux.** While Chromebooks may work, most have 4 GB of RAM and there are [extra steps](https://www.reddit.com/r/tails/comments/pd56ha/cheap_chromebook_for_tails_setup_guide/) to make them run Tails. It's easier to start Tails from MacOS and Linux and easiest from Windows.

4. **Storage drive type and capacity don't matter.** Tails never uses your computer's storage. You're free to use this computer for other purposes or return it, after removing your CipherStick. CipherStick would even work with a used PC from eBay with no internal disk!

5. **Screen size and resolution don't matter.** With laptops or all-in-one desktops you can save money buying a smaller size and/or lower resolution screen. HD or 720p is plenty of space for Bitcoin Core. Almost any laptop or monitor will suffice.


**Enough already**, just show me a cheap and fast computer to get:
- [Desktops with 16GB RAM](https://amzn.to/3OkLaSR)
- [Laptops with 16GB RAM](https://amzn.to/3YiM2MB)

Once you are synced, nearly any computer will be fast enough to stay caught up as long as you use CipherStick regularly, especially if you have a [recommended USB stick](https://github.com/BenWestgate/Bails/blob/master/docs/FAQ.md#i-dont-have-a-USB-stick-what-one-should-i-get)

## What type of backup USB stick should I get?

1. Equal size to your primary CipherStick helps avoid pruning.
2. A fast write speed makes backing up faster.
3. Industrial SD cards and may retain data longer than "MLC" or "TLC" USB sticks.
4. Your backup USBs won't need fast read performance and can be cheaper models.

# During Setup

## What’s the deal with the "Do you trust this individual?"

In short, if you know who they are, know their GPG fingerprint belongs to them and believe they could have reviewed the Bitcoin Core source code and built it, then you can trust their signature. If you don't trust anyone on the list, ask someone trustworthy who they would trust. Or go back and click "Skip" to let the CipherStick developers choose whose signatures to trust.

## Does it matter what order I enter shares when restoring?
No. Codex32 shares can be entered in any order until the recovery threshold is reached. The removed legacy CipherStick wallet flow is no longer the supported restoration interface.

## How do I make this go faster?
1. Check that your internet bandwidth is not slow. You can't sync faster than you can download and the blockchain is over 700 GB.
2. Check that your USB stick has a sequential write speed > your internet speed. It might be on the box or you can look for benchmarks.
3. If it's neither of those, check if you had bad luck and connected through an unusually slow onion circuit and disconnect that peer.
![image](https://github.com/BenWestgate/Bails/assets/73506583/7d89fbdb-64f6-4d25-93c7-26a900488c5e)
4. USB stick random read speed should be over 10 MB/s (Check [USB Benchmark](http://usb.benchmark.com) 4k random read rankings) if your PC has 8GB of RAM or less.
5. Random write speed should be over 10 MB/s if you have 8 GB of RAM or less. Sequential read speed helps for rescanning wallets but not IBD.
6. Avoid restarting Tails and using lots of bandwidth on other devices until it completes.

NOTE: CipherStick syncs in a few hours instead of days thanks to a feature called [AssumeUTXO](https://bitcoinops.org/en/topics/assumeutxo/). For extra high value transactions you should wait for the background initial block download to sync.

## How reliable is my USB stick?
For reliability, it SHOULD be a new USB stick, not a heavily used one, and it SHOULD be kept cool in use and in storage. More RAM on the PC and a larger USB stick reduce wear: a larger stick prunes less often during the initial sync, and each prune writes the cached chainstate to the stick. Shutting down the node less often also helps. Further, some "Industrial" SD cards have better temperature and data loss resistance in storage than fast/large consumer USB sticks, these could be better for infrequently updated backups.

# After Setup

## What should I do before leaving CipherStick or CryoStick unattended?

For a short absence, lock the Tails screen (Super+L). For longer absences, quit Bitcoin Core, wait for it to close, shut down Tails, and store the USB stick securely. Do not leave Tails running unattended where someone you distrust could tamper with it.

For general security advice, see [Tails documentation](https://tails.net/doc/) and [Security in a Box](http://lxjacvxrozjlxd7pqced7dyefnbityrwqjosuuaqponlg3v7esifrzad.onion/en/) (open in Tor Browser).

## If I wanted to unplug CipherStick and use the computer for another task will the core download just restart where it left off on the next time I log in?
If you shutdown Bitcoin Core safely, waiting for it to exit before shutting down Tails (from the menu in the upper right) it will resume where you left off the next time you start Tails, unlock its Persistent Storage, and connect to Tor.
If you shutdown Tails without exiting Bitcoin Core safely, or by yanking the USB stick out, it is possible to corrupt the blockchain database and lose your progress. Only remove the USB to shutdown Tails in an emergency.

## How do I update CipherStick?
Click **Applications > Favorites > CipherStick > Settings > Update CipherStick**. Make sure you still Trust this repository and it has retained a good reputation before doing so.

## Can I browse the web on my CipherStick?
Treat CipherStick as a single-purpose Bitcoin computer. Use Tor Browser only for what directly comes before a bitcoin transaction, such as opening an invoice or a CipherStick bug report, and avoid it entirely when the wallet holds large amounts. Don't download files or type terminal commands you don't understand.

Every other app you run adds risk, even inside Tails. CipherStick can't uninstall the apps that come with Tails, so the safest habit is simply not to open them.

## Can I use AssumeUTXO to start Bitcoin Core sooner?

Yes, by default. On first install, if the stick has room, CipherStick downloads a UTXO snapshot (about 9.5 GB) over Tor and loads it; Cancel keeps normal sync. **CipherStick > Settings > Load AssumeUTXO Snapshot** downloads one later or loads one you already have. Bitcoin Core rejects any snapshot that doesn't match a hash compiled into the installed release, so the download source doesn't need to be trusted. Core then checks the full history in the background. This needs room for two copies of the chainstate (about 11 GB each) while Core checks the history, so 64 GB sticks are recommended. 32 GB sticks try it with very little room to spare; if it doesn't fit, they sync normally.

CipherStick downloads from Bitcoin Core maintainer Ava Chow, who adds the snapshot hashes to Bitcoin Core, and falls back to the [bitcoin-snapshots.jaonoctus.dev](https://bitcoin-snapshots.jaonoctus.dev) mirror. An interrupted download resumes when you choose the Settings action again. If both fail, normal synchronization continues.

## How can I copy the block chain from a Bitcoin node I already have?
Prefer an AssumeUTXO snapshot (see above) if you only want to start sooner: Bitcoin Core checks it against a hash built into the release, so you do not have to trust where it came from.

Otherwise, copy the _blocks_ and _chainstate_ folders from your Bitcoin [data directory](https://github.com/bitcoin/bitcoin/blob/master/doc/files.md#data-directory-location). If you don't trust this node is not compromised, do NOT do this, wait for CipherStick to synchronize.

**External drive**: Plug it in while Tails is running. Use the _Files_ browser to copy the _chainstate_ and _blocks_ folders to _~/Persistent/.bitcoin_.

**Internal drive**: Read [Accessing the internal hard disk](https://tails.net/doc/advanced_topics/internal_hard_disk/index.en.html) first. You must restart and set an administration password on the Welcome Screen. Then you can access the internal drive in the Files browser to copy the _chainstate_ and _blocks_ folders to _~/Persistent/.bitcoin/_.

## How do I make a backup CipherStick?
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

## How should I handle my backup CipherStick?
1. Keep it under lock and key and/or hidden and ideally in a tamper evident way.
   - If someone skilled tampers with your CipherStick _**and** you use it without noticing_ they could monitor your activity or steal your bitcoins.
   - This is true of all Bitcoin wallet hardware, I am just honest, unlike some marketers.
2. Keep it cool, high temperatures can cause premature data loss.
3. Make your backup CipherStick look different from your current CipherStick.
4. We recommend using the same passphrase as your current Tails so it is easier to remember.
5. Update or create a new backup CipherStick at least every 6 months, more often without A/C.
6. You can use a third USB stick to create a new backup CipherStick to quickly replace an off-site backup CipherStick.
