<a href="https://himpool.com"><img src="assets/himpool.png" alt="Himpool" width="140" align="right"></a>

# ⚡ HPminer

[![Latest version 1.41](assets/latest.svg)](https://github.com/warlocksingh/hp/releases/latest)
[![0% dev fee on Himpool](assets/fee.svg)](#-coins-and-dev-fee)
[![HiveOS and Linux](assets/systems.svg)](#-hiveos)
[![Total downloads](assets/downloads.svg)](https://github.com/warlocksingh/hp/releases)

⛏️ NVIDIA GPU miner by [Himpool](https://himpool.com) for **HiveOS** and **Linux**. ✅ **No dev fee on Himpool.**

[🐝 HiveOS](#-hiveos) · [🐧 Linux](#-linux) · [🪙 Coins and fee](#-coins-and-dev-fee) · [🚀 Speed](#-speed-on-swanomaly) · [🖥️ Screen](#%EF%B8%8F-the-screen) · [🔧 Options](#-options) · [🩹 Problems](#-problems) · [❓ Questions](#-questions)

## 🐝 HiveOS

1. Make a wallet for SWNM and copy your `swnm1...` address.
2. In HiveOS open **Flight Sheets**, choose the coin and wallet, and choose **Custom** as the miner.
3. Press **Setup Miner Config** and fill in:

| Field | Value |
|---|---|
| Miner name | `hpminer1.41` |
| Installation URL | `https://github.com/warlocksingh/hp/releases/download/1.41/hpminer1.41.tar.gz` |
| Hash algorithm | leave empty |
| Wallet and worker template | your `swnm1...` address |
| Pool URL | `https://eu.himpool.com:1594` |
| Extra config | `--backend cuda` |

4. Save it and start the flight sheet. Type `miner` in the rig's shell to see the screen.

The miner name must match the file name, version included. To update, change the version in the miner name and in the URL.

Himpool servers: `eu`, `in`, `ca` and `ru`, for example `https://in.himpool.com:1594`. Use the nearest.

## 🐧 Linux

```
wget https://github.com/warlocksingh/hp/releases/download/1.41/hpminer1.41.tar.gz
tar xzf hpminer1.41.tar.gz && cd hpminer1.41
./hpminer --algo swnm --backend cuda --pool https://eu.himpool.com:1594 --wallet swnm1YOURADDRESS --worker rig1
```

Check the download with `sha256sum` against the `.sha256` file next to it.

## 🪙 Coins and dev fee

| Coin | Algorithm | Cards | Dev fee on Himpool | Dev fee on other pools |
|---|---|---|---|---|
| Swanomaly (SWNM) | swanomaly | RTX 30, 40 and 50 series | **0%** | 1% |
| Pearl (PRL) | pearlhash | RTX 30, 40 and 50 series | **0%** | 0% |

The dev fee is one minute of mining in every 100. The miner's screen shows the fee and says when that minute starts and ends.

Tested on the RTX 3060 Ti and RTX 5060 Ti. The other cards are built for but not tested yet: your numbers are welcome in [Issues](https://github.com/warlocksingh/hp/issues).

## 🚀 Speed on Swanomaly

The chain changes the model with every block, and each model has its own speed. A jump in your hashrate is normal. Measured with HPminer 1.41, driver 595.91:

| Model | RTX 3060 Ti (100 W limit) | RTX 5060 Ti (150 W limit) | RTX 5060 Ti since our first release |
|---|---|---|---|
| SWX-04 | 124 - 133 MH/s | 208 MH/s | 2.8x |
| PHY-12 | 21.0 - 22.2 MH/s | 36.9 MH/s | 20x |
| FIN-01 | 10.2 - 10.8 MH/s | 16.3 MH/s | 3.1x |
| SWX-01 | 7.75 - 9.09 MH/s | 20.4 MH/s | 9.4x |
| SPA-06 | 3.28 - 3.81 MH/s | 7.90 MH/s | 11.6x |
| ATM-04 | 1.53 - 1.62 MH/s | 2.73 MH/s | 10x |

The RTX 3060 Ti column is the range over five cards. One hash is one full simulation run, and every share is checked again on the CPU before it is sent.

## 🖥️ The screen

| Line | What it tells you |
|---|---|
| ⚓ Pool | server, connection, answer time, last share |
| ⛳ Work | block, share difficulty, network difficulty, expected time per share and per block |
| ✨ Luck | your shares and blocks against what the maths expects |
| ⏩ Model | the model that is running, in its own colour |
| ⏰ Times | how long each model has run since the start, and its average speed |
| Table | speed, target, shares, temperature, power, power limit and efficiency of each card |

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
| HiveOS does not install the miner | the miner name must be exactly `hpminer1.41`, and the URL must have the same version twice |
| `idle` on a card | the self-test failed or there is no work yet; look at the lines above the table |
| squares instead of icons | set `HP_ICONS=never` |
| speed drops suddenly | the model changed: look at the Model line and the speed table above |
| no shares for a few minutes | normal on slow models; see `a share per` on the Work line |

## ❓ Questions

**What does the dev fee do?** On Himpool nothing: it is 0%. On other pools the miner mines one minute in every 100 for its developer, and the screen says when. Pearl has no fee.

**What is the card report?** So that we can make HPminer faster on more cards, it tells Himpool its version, the system, the driver version, and for each card the name, power limit, clocks, and mean speed and power per model. No serial number, no computer name, nothing about other pools. It is sent every 15 minutes on Himpool; on other pools only during the dev fee minute. `--report off` ends it.

**AMD cards?** Not supported. HPminer is for NVIDIA RTX cards.

**Windows?** There is a [test build](https://github.com/warlocksingh/hp/releases/tag/1.41-windows-test) for SWNM with a guide inside. We have not run it on a Windows PC yet, so please tell us in [Issues](https://github.com/warlocksingh/hp/issues) how it goes.

## 📄 License

HPminer is closed source. It is free to download and use for mining; copying, forking, re-uploading, modifying and reverse engineering are not allowed ([HPminer Proprietary License 1.1](LICENSE)). Third-party licenses are inside each package under `notices/`.
