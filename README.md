# Seklok — self-hosted secrets vault

Seklok is a small, self-hosted secrets vault: encrypted project/environment secrets,
scoped service tokens, an audited control plane, and an agent-first API — in a single
zero-config binary (SQLite, no external dependencies).

> **This repository distributes the Seklok Community edition as prebuilt binaries.**
> The Community edition is **free for personal and non-commercial use** under the
> [Community EULA](./LICENSE-COMMUNITY.md). It is a proprietary compiled binary —
> the source is not published here. Business / commercial use requires a commercial
> license (see below).

## Download

Grab the binary for your platform from the [**latest release**](../../releases/latest):

| Platform | Asset |
|----------|-------|
| Linux x64 | `seklok-<version>-linux-x64` |
| Linux arm64 | `seklok-<version>-linux-arm64` |
| macOS arm64 (Apple Silicon) | `seklok-<version>-darwin-arm64` |
| macOS x64 (Intel) | `seklok-<version>-darwin-x64` |

Verify integrity against `SHA256SUMS`:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

## Run

The binary is self-contained (the runtime is embedded) — no install step:

```bash
chmod +x seklok-<version>-linux-x64
./seklok-<version>-linux-x64          # boots zero-config on SQLite
```

Open the printed URL, register the first user, create a project, and start adding
secrets. Configuration is via `SEKLOK_*` environment variables (HTTP host/port,
DB path, auto-unseal keyfile, master-key TTL).

## License

- **Community edition (this repo):** free for personal / non-commercial use —
  see [LICENSE-COMMUNITY.md](./LICENSE-COMMUNITY.md). Source is not provided;
  reverse engineering is not permitted.
- **Business / commercial use:** requires a commercial license.

## Commercial licensing & support

For business/commercial use, hosted plans, or support, get in touch via
[seklok.com](https://seklok.com).
