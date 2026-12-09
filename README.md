# Scruple for Umbrel (x86_64)

Self-hosted Scruple (XSL) node, wallet and solo miner for [Umbrel](https://umbrel.com) —
the same container image that ships in the [StartOS package](https://github.com/TurkeyNostr/scruple-startos),
published to `ghcr.io/turkeynostr/scruple`.

**x86_64 only** (Umbrel Home, umbrelOS on mini-PCs). RandomX mining wants real CPU and RAM (~2 GB
on top of node + GUI); Raspberry Pi users are not supported.

## First run

1. Install the app. Open its web page — you get a **first-time setup form**.
2. Choose your own username and password (nothing is auto-generated). Saving restarts the app
   and the wallet GUI appears.
3. Use the GUI: create a new wallet or recover from a 24-word phrase, send, receive, mine.
4. **Back up your seed phrase on paper.** Umbrel has no per-app backup system — the seed phrase
   is the only way to recover a wallet.

## LAN mining gateway

Miners on your network can point at this device on port **18339**:

```
scruple mine --continuous --rpc <umbrel-ip>:18339 --to <your-xsl-address> --threads 2
```

The gateway is an allowlist RPC proxy: it forwards only block-template traffic, injects the
node's `.cookie` server-side, and never hands your RPC credentials to miners. It ships **off**;
enable it via the `SCRUPLE_LAN_POOL` environment variable in the compose file.

## Pool mining

None is configured and none is recommended by this package. The GUI's own mining settings are
upstream Scruple's; whatever you point them at is your choice.

## Repository layout

- `umbrel-app.yml` — app manifest (manifestVersion 1)
- `docker-compose.yml` — single service, data in `${APP_DATA_DIR}/data`
- `icon.svg` — copied from the upstream/package repo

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
