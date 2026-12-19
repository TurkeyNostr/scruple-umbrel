<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./scruple-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./scruple-logo.svg" />
    <img alt="Scruple (XSL / ℈) on Umbrel" src="./scruple-logo.svg" width="320" />
  </picture>
</p>

<p align="center">
  <strong>Self-hosted Scruple full node, encrypted wallet, and browser-streamed desktop GUI — as an Umbrel app.</strong>
</p>

<p align="center">
  <a href="https://github.com/TurkeyNostr/scruple-startos/actions/workflows/docker-publish.yml"><img src="https://github.com/TurkeyNostr/scruple-startos/actions/workflows/docker-publish.yml/badge.svg" alt="Image Status" /></a>
  <a href="https://github.com/TurkeyNostr/scruple-startos/pkgs/container/scruple"><img src="https://img.shields.io/badge/image-ghcr.io%2Fturkeynostr%2Fscruple-2496ED.svg" alt="Image: ghcr.io" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT" /></a>
  <a href="https://github.com/scruple-money/scruple"><img src="https://img.shields.io/badge/upstream-pinned%20commit-78A47B.svg" alt="Pinned upstream" /></a>
  <img src="https://img.shields.io/badge/arch-x86__64-critical.svg" alt="x86_64 only" />
</p>

<p align="center">
  <a href="https://github.com/scruple-money/scruple">Upstream</a> ·
  <a href="https://scruple.money">Website</a> ·
  <a href="https://scruple.money/whitepaper/">Whitepaper</a> ·
  <a href="https://github.com/TurkeyNostr/scruple-startos">StartOS version</a> ·
  <a href="#lan-mining">LAN Mining</a>
</p>

---

- **App:** single container (`ghcr.io/turkeynostr/scruple`) · `x86_64` only — Umbrel Home and umbrelOS on mini-PCs (RandomX mining wants real CPU and RAM; Raspberry Pi is not supported)
- **Upstream:** [scruple-money/scruple](https://github.com/scruple-money/scruple) built from a **pinned commit** — never a moving HEAD; bumps reviewed per-diff
- **Network:** `mainnet` (single-network data directory)
- **Wallet:** always encrypted (Argon2id + ChaCha20-Poly1305) — the package refuses unencrypted wallet creation

---

## Architecture

The same container image that ships in the [StartOS package](https://github.com/TurkeyNostr/scruple-startos), running:

1. `scruple-gui` under KasmVNC + openbox — the real desktop wallet GUI (embedded full node + wallet + RandomX miner), streamed to your browser through Umbrel's Tor and LAN interfaces. The web session is password-protected from its very first boot — **a strong random password is generated on first start** and printed to the app's service log — and syncs the clipboard in both directions.
2. A **LAN mining gateway** (`:18339`) — an allowlisted JSON-RPC proxy so other machines on your network can mine against this node with the stock upstream headless miner (see [LAN Mining](#lan-mining)). The gateway port is **not published by default** — enable LAN mining by setting `SCRUPLE_LAN_POOL: "1"` and uncommenting the `18339` port mapping in the compose file, then restarting the app

Node RPC stays cookie-authenticated on loopback (`127.0.0.1:18332`); the cookie and the encrypted wallet live on the app's data volume and never leave the device.

## Installation & First Run

```bash
# Plain Docker (any host, no umbreld):
docker compose -f compose.bare.yml up -d
# web UI: http://127.0.0.1:6901 — login is generated on first start,
# printed to the log: docker compose -f compose.bare.yml logs -f | grep '[setup] generated'
```

`compose.bare.yml` is self-contained (loopback-only web port, data in `./data`, no
umbreld-provided variables). The `scruple/docker-compose.yml` is NOT usable on a
plain host: it depends on umbreld-injected `APP_DATA_DIR` / `APP_SCRUPLE_IP` and
the umbreld web-UI reverse proxy.

**Or install it as a proper app:** this repo is a complete Umbrel **community app store** (root `umbrel-app-store.yml` + `scruple/` app package). In umbrelOS: *Settings → App Store → Add Store* and enter:

```
https://github.com/TurkeyNostr/scruple-umbrel
```

"Scruple App Store" then appears alongside the official store — install and update Scruple like any first-party app, no review queue, updates ship whenever we push a new manifest version here.

1. Open the app's web page and log in — the username is `scruple` (or your `SCRUPLE_WEBUI_USER`) and the password is the **strong random value generated on first start**, printed to the app's service log (app menu → Logs; look for the `[setup] generated web UI login` line). To choose your own password instead, set the `SCRUPLE_WEBUI_PASS` environment variable before first start
2. In the GUI: *Create New Wallet* (shows the 24-word recovery phrase exactly once — write it down) or *Import 24-Word Phrase*, then set a passphrase to encrypt it at rest
3. **Back up your seed phrase on paper.** Umbrel has no per-app backup system — **the mnemonic is the only real backup**

## LAN Mining

Turn every idle machine on your LAN into a miner pointed at your Umbrel box — fully local, no shares, no fees, no third party, no patched binaries:

```bash
# 1. In the compose file: set SCRUPLE_LAN_POOL=1 AND uncomment the 18339
#    port mapping, then restart the app (both ship OFF/unpublished)
# 2. On any machine on your network (stock upstream CLI):
scruple mine \
  --continuous \
  --rpc <umbrel-ip>:18339 \
  --to <xsl1-address> \
  --threads 8 \
  --full-mem
```

The gateway is an **allowlist proxy**: LAN miners may only call `info`, `get_block_template`, and `submit_block`. The node's `.cookie` is injected server-side and never handed out. Each miner pulls its own block template (its own coinbase — miners never collide) and found blocks pay out **straight to the `--to` address you give each machine**. Full-memory mode needs ~2 GB RAM per mining machine; drop `--full-mem` on small devices (~256 MB).

The GUI's own mining settings beyond this gateway are upstream Scruple's; this package configures none of them and recommends none.

## Health Checks

The app reports ready when the KasmVNC web interface (`:6901`) answers. The web login is generated on first start and printed to the service log; there is no setup form and no unauthenticated window.

## Backups & Restore

Umbrel does not back up app volumes. Your wallets live entirely in the app's data directory, encrypted at rest — but **the mnemonic is the only real backup**. A lost device or a deleted app means restore-from-seed-phrase, nothing else.

## Limitations & Differences

- Scruple is brand-new, unaudited alpha software. The crypto-critical dependencies (`sqisign-rs`, `randomx-rs`) have no known audits; SQIsign is a NIST Round-3 candidate, not a finalized standard. One DNS seed, one author, near-zero peer network.
- Treat it as experimental. Coffee-money amounts only.
- The GUI is streamed (a desktop in a browser tab), not a native web app — expect VNC-like feel and bandwidth usage.
- No app-store backup integration (unlike the [StartOS version](https://github.com/TurkeyNostr/scruple-startos)); the seed phrase is your only safety net.
- x86_64 only. The aarch64 build is not viable yet (Rust/C++ crypto bindings need a native cross-compile; QEMU-emulated builds segfault).

## Repository layout

- `umbrel-app.yml` — app manifest (manifestVersion 1)
- `docker-compose.yml` — single service, data in `${APP_DATA_DIR}/data`
- `icon.svg`, `scruple-logo*.svg` — from the upstream/package repo

## Pinning

Before publishing a store, pin the compose image by digest:

```
docker manifest inspect ghcr.io/turkeynostr/scruple:latest
# in docker-compose.yml:
image: ghcr.io/turkeynostr/scruple:v0.1.0@sha256:<digest>
```

## Distribution (third-party store)

Umbrel users install this by adding a third-party store URL in
**Settings → App Store**. Publish this repo, then share the store URL from
the Umbrel dashboard once the store is registered.

## Acknowledgements

This package stands on the work of others — thank you:

- **[Scruple](https://github.com/scruple-money/scruple)** — the coin, the node, the CLI, and the desktop GUI this package wraps. All heavy lifting is theirs.
- **[RandomX](https://github.com/tevador/RandomX)** (tevador) — the proof-of-work; used via `randomx-rs` bindings over its C++ implementation.
- **[SQIsign](https://github.com/PQClean/sqisign)** — the NIST post-quantum signature scheme; used via the `sqisign-rs` bindings.
- **[KasmVNC](https://github.com/kasmtech/KasmVNC)** — the X server and websocket streaming client that put the GUI in your browser (clipboard sync, session auth).
- **[Umbrel](https://umbrel.com)** — the umbrelOS platform this app targets.
- **[Debian](https://www.debian.org/)** and the **Rust** ecosystem — the base image and toolchain.

## License

[MIT](./LICENSE), matching upstream Scruple — © 2026 Scruple Developers. This repository only adds the Umbrel packaging layer.
