# HPminer

[![Downloads](https://img.shields.io/github/downloads/warlocksingh/hp/total?label=downloads)](https://github.com/warlocksingh/hp/releases)
[![Latest release](https://img.shields.io/github/v/release/warlocksingh/hp?label=latest)](https://github.com/warlocksingh/hp/releases/latest)
[![Downloads of the latest release](https://img.shields.io/github/downloads/warlocksingh/hp/latest/total?label=downloads%20of%20latest)](https://github.com/warlocksingh/hp/releases/latest)

NVIDIA GPU miner by [Himpool](https://himpool.com) for Linux and HiveOS. Dev fee 0%.

| Coin | Algorithm | Cards |
|---|---|---|
| Swanomaly (SWNM) | swanomaly | RTX 30, 40 and 50 series |
| Pearl (PRL) | pearlhash | RTX 30, 40 and 50 series |

Tested on the RTX 3060 Ti and RTX 5060 Ti. The other cards are built for but not tested yet.

## HiveOS

Add a flight sheet with a custom miner. This is the setup for SWNM; use the version you want from [Releases](https://github.com/warlocksingh/hp/releases).

| Field | Value |
|---|---|
| Miner name | `hpminer1.33` |
| Installation URL | `https://github.com/warlocksingh/hp/releases/download/1.33/hpminer1.33.tar.gz` |
| Hash algorithm | leave empty |
| Wallet and worker template | your `swnm1...` address |
| Pool URL | `https://eu.himpool.com:1594` |
| Extra config | `--backend cuda` |

To use only some cards, add `--devices 0,1,2` to the extra config.

## Linux

```
tar xzf hpminer1.33.tar.gz && cd hpminer1.33
./hpminer --algo swnm --backend cuda --pool https://eu.himpool.com:1594 --wallet swnm1YOURADDRESS --worker rig1
```

Check the download with the `.sha256` file next to it.

## License

HPminer is closed source. It is free to download and use for mining; copying, forking, re-uploading, modifying and reverse engineering are not allowed ([HPminer Proprietary License 1.1](LICENSE)). Third-party licenses are inside each package under `notices/`.
