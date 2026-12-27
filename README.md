# HPminer

[![Downloads](https://img.shields.io/github/downloads/warlocksingh/hp/total?label=downloads)](https://github.com/warlocksingh/hp/releases)
[![Latest release](https://img.shields.io/github/v/release/warlocksingh/hp?label=latest)](https://github.com/warlocksingh/hp/releases/latest)
[![Downloads of the latest release](https://img.shields.io/github/downloads/warlocksingh/hp/latest/total?label=downloads%20of%20latest)](https://github.com/warlocksingh/hp/releases/latest)

NVIDIA GPU miner by [Himpool](https://himpool.com) for Linux and HiveOS. No dev fee on Himpool.

| Coin | Algorithm | Cards | Dev fee on Himpool | Dev fee on other pools |
|---|---|---|---|---|
| Swanomaly (SWNM) | swanomaly | RTX 30, 40 and 50 series | **0%** | 1% |
| Pearl (PRL) | pearlhash | RTX 30, 40 and 50 series | **0%** | 0% |

The dev fee is one minute of mining in every 100. The miner's screen shows the fee and says when that minute starts and ends.

Tested on the RTX 3060 Ti and RTX 5060 Ti. The other cards are built for but not tested yet.

## Speed on Swanomaly

The chain changes the model with every block, and each model has its own speed. Measured with HPminer 1.34, driver 595.91:

| Model | RTX 3060 Ti (100 W limit) | RTX 5060 Ti (150 W limit) |
|---|---|---|
| SWX-04 | 38.2 - 40.3 MH/s | 77.6 MH/s |
| PHY-12 | 5.41 - 5.66 MH/s | 9.85 MH/s |
| FIN-01 | 2.98 - 3.15 MH/s | 5.37 MH/s |
| SWX-01 | 1.34 - 1.40 MH/s | 2.20 MH/s |
| SPA-06 | 422 - 440 kH/s | 683 kH/s |
| ATM-04 | 125 - 130 kH/s | 265 kH/s |

The RTX 3060 Ti column is the range over five cards. One hash is one full simulation run. Measure your own card with `engines/hpminer-swnm --bench`.

## HiveOS

Add a flight sheet with a custom miner. This is the setup for SWNM; use the version you want from [Releases](https://github.com/warlocksingh/hp/releases).

| Field | Value |
|---|---|
| Miner name | `hpminer1.34` |
| Installation URL | `https://github.com/warlocksingh/hp/releases/download/1.34/hpminer1.34.tar.gz` |
| Hash algorithm | leave empty |
| Wallet and worker template | your `swnm1...` address |
| Pool URL | `https://eu.himpool.com:1594` |
| Extra config | `--backend cuda` |

To use only some cards, add `--devices 0,1,2` to the extra config.

## Linux

```
tar xzf hpminer1.34.tar.gz && cd hpminer1.34
./hpminer --algo swnm --backend cuda --pool https://eu.himpool.com:1594 --wallet swnm1YOURADDRESS --worker rig1
```

Check the download with the `.sha256` file next to it.

## License

HPminer is closed source. It is free to download and use for mining; copying, forking, re-uploading, modifying and reverse engineering are not allowed ([HPminer Proprietary License 1.1](LICENSE)). Third-party licenses are inside each package under `notices/`.
