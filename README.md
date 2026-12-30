<a href="https://himpool.com"><img src="assets/himpool.png" alt="Himpool" width="140" align="right"></a>

# ⚡ HPminer

[![Latest version 1.44](assets/latest.svg)](https://github.com/warlocksingh/hp/releases/latest)
[![Dev fee: SWNM 1%, Pearl 0%](assets/fee.svg)](#-coins-and-dev-fee)
[![HiveOS and Linux](assets/systems.svg)](#-hiveos)
[![Total downloads](assets/downloads.svg)](https://github.com/warlocksingh/hp/releases)

⛏️ NVIDIA GPU miner by [Himpool](https://himpool.com) for **HiveOS** and **Linux**. Dev fee: Swanomaly 1%, Pearl 0%.

[🐝 HiveOS](#-hiveos) · [🐧 Linux](#-linux) · [🪙 Coins and fee](#-coins-and-dev-fee) · [🚀 Speed](#-speed-on-swanomaly) · [🖥️ Screen](#%EF%B8%8F-the-screen) · [🔧 Options](#-options) · [🩹 Problems](#-problems) · [❓ Questions](#-questions)

## 🐝 HiveOS

1. Make a wallet for SWNM and copy your `swnm1...` address.
2. In HiveOS open **Flight Sheets**, choose the coin and wallet, and choose **Custom** as the miner.
3. Press **Setup Miner Config** and fill in:

| Field | Value |
|---|---|
| Miner name | `hpminer1.44` |
| Installation URL | `https://github.com/warlocksingh/hp/releases/download/1.44/hpminer1.44.tar.gz` |
| Hash algorithm | leave empty |
| Wallet and worker template | your `swnm1...` address |
| Pool URL | `https://eu.himpool.com:1594` |
| Extra config | `--backend cuda` |

4. Save it and start the flight sheet. Type `miner` in the rig's shell to see the screen.

The miner name must match the file name, version included. To update, change the version in the miner name and in the URL.

Himpool servers: `eu`, `in`, `ca` and `ru`, for example `https://in.himpool.com:1594`. Use the nearest.

## 🐧 Linux

```
wget https://github.com/warlocksingh/hp/releases/download/1.44/hpminer1.44.tar.gz
tar xzf hpminer1.44.tar.gz && cd hpminer1.44
./hpminer --algo swnm --backend cuda --pool https://eu.himpool.com:1594 --wallet swnm1YOURADDRESS --worker rig1
```

Check the download with `sha256sum` against the `.sha256` file next to it.

## 🪙 Coins and dev fee

| Coin | Algorithm | Cards | Dev fee |
|---|---|---|---|
| Swanomaly (SWNM) | swanomaly | RTX 30, 40 and 50 series | 1% on every pool, Himpool included |
| Pearl (PRL) | pearlhash | RTX 30, 40 and 50 series | **0%** |

The dev fee is one minute of mining in every 100. The miner's screen shows the fee and says when that minute starts and ends.

We test every version on the RTX 3060 Ti and RTX 5060 Ti. Miners also run it on the other cards in the table below.

## 🚀 Speed on Swanomaly

The chain changes the model with every block, and each model has its own speed. A jump in your hashrate is normal. All numbers are MH/s per card, and the power is what the cards were set to.

| Card (power limit) | SWX-04 | PHY-12 | FIN-01 | SWX-01 | SPA-06 | ATM-04 |
|---|---|---|---|---|---|---|
| **RTX 5090** (575 W) | 975 | 156 | 72 | 68 | 33 | 11.8 |
| **RTX 5070 Ti** (270 - 280 W) | 458 | 77 | 34.6 | 41 | 17.1 | 5.8 |
| **RTX 5060 Ti** (150 W) ⭐ | 223 | 41.1 | 17.4 | 21.5 | 8.2 | 2.9 |
| **RTX 4090** (350 - 450 W) | 817 | 126 | 54 | 54 | 27 | 9.1 |
| **RTX 4070 Ti SUPER** (285 W) | 396 | 58 | 26.9 | 32 | 14.0 | 4.4 |
| **RTX 4070 Ti** (165 W) | 357 | 56 | 24.4 | 26 | 11.5 | 4.0 |
| **RTX 4070 SUPER** (165 - 220 W) | 336 | 49 | 22.8 | 28 | 11.9 | 3.7 |
| **RTX 4060 Ti** (150 - 165 W) | 231 | 35 | 15.8 | 18.8 | 7.8 | 2.6 |
| **RTX 3060 Ti** (100 W) ⭐ | 134 | 24.0 | 11.0 | 8.9 | 4.7 | 1.7 |
| **CMP 90HX** (180 W) | 191 | 30 | 14.3 | 11.6 | 5.2 | 2.2 |

⭐ Measured by us with HPminer 1.43 and a core clock offset (RTX 3060 Ti +150, mean of five cards; RTX 5060 Ti +250). The other rows are what cards of miners on Himpool reported with 1.39 to 1.41, the middle value of all cards of that type. Their clocks and settings differ, so take them as a guide. The later gains on SPA-06 and PHY-12 are not in those rows. HPminer 1.44 adds up to +51% on SWX-04 and +78% on SWX-01 for RTX 30 cards with a low memory clock; that is not in these rows.

One hash is one full simulation run, and every share is checked again on the CPU before it is sent.

## ⚙️ Overclock settings for Swanomaly

These are the settings we use on our own cards. In HiveOS, open the OC tab of your rig for NVIDIA:

| Card | Core clock offset | Locked core clock | Memory | Power limit |
|---|---|---|---|---|
| **RTX 3060 Ti** | +150 | none | stock | 100 W |
| **RTX 5060 Ti**, best balance | +250 | **2700** | stock | 150 W |
| **RTX 5060 Ti**, most hashrate | +250 | none | stock | 150 W |
| **RTX 5060 Ti**, least power | +250 | 2500 | stock | 150 W |

What the lock does on the RTX 5060 Ti, average over all models:

| Locked core clock | Speed | Power | Hashes per watt |
|---|---|---|---|
| none | 100% | 148 W | 100% |
| **2700** | 91% | 113 W | **+20%** |
| 2500 | 84% | 91 W | +36% |

- On the RTX 3060 Ti a lock did not pay off: at 1600 MHz it cost 3% speed for 2% less power.
- Leave the memory clock at stock. The low memory clock used for Pearl (810 MHz) makes SWX-04 about 40% and SWX-01 about 85% slower on the RTX 3060 Ti.
- Every card is different. If the miner stops with a GPU error, lower the core offset. On two of our RTX 3060 Ti, +250 was too much.
- We have not tested settings for other cards. Tell us in [Issues](https://github.com/warlocksingh/hp/issues) what works for yours.

HPminer never changes your clocks, voltage, power limit or fans.

## 🖥️ The screen

| Line | What it tells you |
|---|---|
| ⚓ Pool | server, connection, answer time, last share |
| ⛳ Work | block, share difficulty, network difficulty, expected time per share and per block |
| ✨ Luck | your shares and blocks against what the maths expects |
| ⏩ Model | the model that is running, in its own colour |
| Cards table | speed, target, shares, temperature, power, power limit and efficiency of each card |
| ⏰ Models table | for each model: average hashrate, average time per turn, turns, total time and share of the time |

`Target` is the best steady speed the card has reached on the running model. `%Tgt` well below 95% means that something slows the card down.

## 🔧 Options

| Option | What it does |
|---|---|
| `--devices 0,1,2` | use only these cards |
| `--worker rig1` | the name shown on the pool |
| `--report off` | send no card report (see Questions) |
| `HP_ICONS=never` | (environment) no icons, for terminals that cannot show them |
| `NO_COLOR=1` | (environment) no colours |

Measure your cards without a pool: `engines/hpminer-swnm --bench`. Check that they compute correctly: `engines/hpminer-swnm --self-test`.

## 🩹 Problems

| What you see | What to do |
|---|---|
| HiveOS does not install the miner | the miner name must be exactly `hpminer1.44`, and the URL must have the same version twice |
| `idle` on a card | the self-test failed or there is no work yet; look at the lines above the table |
| squares instead of icons | set `HP_ICONS=never` |
| speed drops suddenly | the model changed: look at the Model line and the speed table above |
| no shares for a few minutes | normal on slow models; see `a share per` on the Work line |

## ❓ Questions

**What does the dev fee do?** On Swanomaly the miner mines one minute in every 100 for its developer, on every pool, Himpool included, and the screen says when. Since 1.44; until 1.43 Himpool was free. Pearl has no fee.

**What is the card report?** So that we can make HPminer faster on more cards, it tells Himpool its version, the system, the driver version, and for each card the name, power limit, clocks, and mean speed and power per model. No serial number, no computer name, nothing about other pools. It is sent every 15 minutes on Himpool; on other pools only during the dev fee minute. `--report off` ends it.

**AMD cards?** Not supported. HPminer is for NVIDIA RTX cards.

**Windows?** There is a [test build](https://github.com/warlocksingh/hp/releases/tag/1.44-windows-test) for SWNM with a guide inside. We have not run it on a Windows PC yet, so please tell us in [Issues](https://github.com/warlocksingh/hp/issues) how it goes.

## 📄 License

HPminer is closed source. It is free to download and use for mining; copying, forking, re-uploading, modifying and reverse engineering are not allowed ([HPminer Proprietary License 1.1](LICENSE)). Third-party licenses are inside each package under `notices/`.
