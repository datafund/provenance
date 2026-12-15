# Datafund Provenance Toolkit

Store data with cryptographic provenance on the [Swarm](https://ethswarm.org) decentralized network. Every upload is hashed, optionally signed by a notary, and can be anchored on-chain — giving you an immutable, verifiable record of what was stored, when, and by whom.

> **Alpha software.** The production gateway takes real payments (USDC on Base mainnet). There are no guarantees, and refunds should not be expected. Spend small amounts, and test on the [staging gateway](#gateway) or the free tier first. Feedback: [info@datafund.io](mailto:info@datafund.io).

## Networks

Payments and anchoring use different networks. You pay the gateway. Anchoring goes from your client straight to the contract, so it is the same whichever gateway you use.

| | Production gateway | Staging gateway |
|---|---|---|
| Payments (x402) | Base mainnet, real USDC | Base Sepolia, test USDC |
| Anchoring | Base Sepolia (testnet) | Base Sepolia (testnet) |
| Free tier | Yes, 3 requests per minute | Yes, 3 requests per minute |

- The CLI and MCP server anchor on Base Sepolia by default. The SDK has no default: you pass `chain: 'base-sepolia'`.
- No DataProvenance contract is deployed on Base mainnet yet.
- For the free tier, send the header `X-Payment-Mode: free`. Gateway URLs and limits are in [Gateway](#gateway).

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   dataprovenance.app                    │
│             (Datafund demo built on the SDK)            │
└──────────────────────────┬──────────────────────────────┘
                           │
                           ▼
┌──────────────────────────┬──────────────────────────────┐
│      SDK    │    CLI     │          MCP Server          │
│     (TS/JS) │  (Python)  │    (AI agent integration)    │
└───┬─────────┴──┬─────────┴──────────────┬───────────────┘
    │            │                        │
    ├────────────┼────────────────────────┤
    │       Chain Clients (direct)        │
    │       (viem / web3.py)              │
    ├────────────┼────────────────────────┘
    │            │                        │
    │   ┌────────┘          ┌─────────────┘
    │   │                   │
    ▼   ▼                   ▼
┌─────────────────────────────────────────────────────────┐
│                   Provenance Gateway                     │
│              (FastAPI — swarm_connect)                    │
│                                                          │
│       stamps, upload/download, notary signing            │
└──────────────────────────┬──────────────────────────────┘
                           │
                           ▼
                      Swarm Network
                  (decentralized storage)

    ── All clients also connect directly ──

     Blockchain RPC — anchoring/contracts (Base Sepolia testnet)
       DataProvenance smart contracts (Solidity)
```

All three clients (SDK, CLI, MCP Server) can anchor data hashes **directly** on-chain via their own chain client.
The gateway handles Swarm storage, stamp management, and notary signing — it has no blockchain endpoints.

## Components

| Component | Repo | Language | Description |
|-----------|------|----------|-------------|
| **Smart Contracts** | [ConsentsBasedDataProvenance](https://github.com/datafund/ConsentsBasedDataProvenance) | Solidity | Consent management and on-chain data provenance (anchoring/contracts on Base Sepolia testnet) |
| **SDK** | [swarm_provenance_SDK](https://github.com/datafund/swarm_provenance_SDK) | TypeScript | Library for browser and Node.js apps |
| **CLI** | [swarm_provenance_CLI](https://github.com/datafund/swarm_provenance_CLI) | Python | Command-line tool for uploads, downloads, chain anchoring, and stamp management |
| **MCP Server** | [swarm_provenance_MCP](https://github.com/datafund/swarm_provenance_MCP) | Python | AI agent integration via Model Context Protocol, with optional chain anchoring |
| **Gateway** | [swarm_connect](https://github.com/datafund/swarm_connect) | Python | FastAPI server bridging clients to a Swarm Bee node |

[dataprovenance.app](https://dataprovenance.app) is a Datafund demo built on the toolkit, not a toolkit component.

## Key Features

**Via the gateway** (all clients):

- **Provenance metadata** — every upload wraps data with SHA256 hash, timestamp, and encoding info
- **Notary signing** — optional EIP-191 cryptographic signature proving data authenticity
- **Stamp management** — purchase, extend, and monitor postage stamps using duration and size presets
- **Free tier** — rate-limited access for development and testing (3 requests/min). On the production gateway each client also gets 3 free small pooled stamps per day (`--usePool`), reset at 00:00 UTC.
- **x402 payments** — pay-per-request access with x402 (v1 and v2). On the production gateway you pay **real USDC on Base mainnet**. The software is alpha: no guarantees, refunds should not be expected, so use small amounts. For testing, use the staging gateway `provenance-gateway.dev.datafund.io` (Base Sepolia, test USDC). See [Gateway](#gateway).
- **Integrity verification** — automatic SHA256 hash check on download

**Direct to blockchain** (SDK, CLI, and MCP Server):

- **Blockchain anchoring** — register data hashes on the DataProvenance smart contract (anchoring/contracts on Base Sepolia testnet)
- **Transformation lineage** — record data transformations and merges, building a provenance DAG. See [Lineage](#lineage).
- **Storage references** — bidirectional lookup between data hashes and Swarm references (or other external storage identifiers)

## Lineage

Lineage records that one dataset was transformed into another, or that several datasets were merged into one. You can then read back the chain of linked records for a data hash.

- Writes need a wallet with Base Sepolia test ETH. Reads send no transaction and cost nothing.
- Each source data hash must already be anchored, owned by your wallet, and active.
- Do not anchor the new data hash first. The transform or merge registers it, and fails with "New data hash already exists" if it is already registered.
- Always give a description. The contract rejects an empty one.

**CLI** (install with the `[blockchain]` extra, see [Quick Start](#cli-python)):

```bash
# Write: needs PROVENANCE_WALLET_KEY set to a wallet with Base Sepolia test ETH
swarm-prov-upload chain transform <original_hash> <new_hash> -d "Removed PII"
swarm-prov-upload chain merge <hash1> <hash2> <new_hash> -d "Merged EU and US data"

# Read: sends no transaction and needs no wallet key (CLI 0.13.0 and later)
swarm-prov-upload chain get <data_hash> --follow
```

In every CLI release on PyPI (0.13.0 and later), these read commands need no wallet key:

- `chain get <data_hash>` and `chain get <data_hash> --follow`
- `chain verify <data_hash>`
- `chain lookup <swarm_reference>`
- `chain status <data_hash>` without `--set`
- `chain wait <tx_hash>`

In CLI 0.15.0 and later, `chain get <data_hash> --follow` labels each record by its relation to the queried record (`Queried`, `Parent`, `Child`, etc.) rather than "Original" and "Derived". With `--json`, `chain get <data_hash> --json` includes `parents`, and `chain get <data_hash> --follow --json` adds `count` (`depth` is kept as a deprecated alias).

`chain balance` and the write commands still need `PROVENANCE_WALLET_KEY`. The older git installs, named `swarm-provenance-uploader`, need the key for reads too, but it does not need test ETH.

**MCP server** (recording needs `CHAIN_ENABLED=true` and `PROVENANCE_WALLET_KEY` in the server's env file; reading the lineage works without them):

```json
{ "name": "record_transform", "arguments": { "original_hash": "<original_hash>", "new_hash": "<new_hash>", "description": "Removed PII" } }
```

```json
{ "name": "get_provenance_chain", "arguments": { "data_hash": "<data_hash>" } }
```

`record_transform` and `record_merge_transform` need `PROVENANCE_WALLET_KEY` set to a wallet with Base Sepolia test ETH. `get_provenance_chain` needs no wallet.

**SDK** (needs `viem`):

```typescript
import { ChainClient, fromPrivateKey } from '@datafund/swarm-provenance/chain';

// Read: no wallet needed
const reader = new ChainClient({ chain: 'base-sepolia' });
const records = await reader.getProvenanceChain('<data_hash>');

// Write: needs a wallet with Base Sepolia test ETH
const signer = await fromPrivateKey(privateKey, 'https://sepolia.base.org');
const chain = new ChainClient({ chain: 'base-sepolia', signer });
await chain.recordTransformation(originalHash, newHash, 'Removed PII');
await chain.mergeTransform([hash1, hash2], newHash, 'Merged EU and US data');
```

The `base-sepolia` preset of all three clients uses contract v4 (`0x3945aDfd5Df9ab2F5cB4Ca0eb3D4384CC3650322`). With the CLI and MCP server, use contract v3 or v4. They cannot read records on v1 or v2 ([CLI #281](https://github.com/datafund/swarm_provenance_CLI/issues/281), [MCP #296](https://github.com/datafund/swarm_provenance_MCP/issues/296)).

More detail:

- SDK: [Blockchain Anchoring](https://github.com/datafund/swarm_provenance_SDK#blockchain-anchoring-chain)
- CLI: [Transformation lineage](https://github.com/datafund/swarm_provenance_CLI/blob/main/docs/chain-workflows.md#transformation-lineage)
- MCP server: [`record_transform`](https://github.com/datafund/swarm_provenance_MCP#record_transform-optional--requires-chain_enabledtrue-and-provenance_wallet_key), [`record_merge_transform`](https://github.com/datafund/swarm_provenance_MCP#record_merge_transform-optional--requires-chain_enabledtrue-and-provenance_wallet_key), [`get_provenance_chain`](https://github.com/datafund/swarm_provenance_MCP#get_provenance_chain-on-by-default-chain_enabledfalse-turns-it-off) and [SKILLS.md](https://github.com/datafund/swarm_provenance_MCP/blob/main/swarm_provenance_mcp/SKILLS.md)
- Contract: [ConsentsBasedDataProvenance](https://github.com/datafund/ConsentsBasedDataProvenance)

## Quick Start

**Uploads are public.** Anyone with the Swarm reference can read the content. Uploads are not encrypted: the CLI's `--enc` option only adds a label to the metadata. To keep the content private, encrypt the file yourself before you upload it. To record only a fingerprint, do not upload the file. Anchor its data hash (the SHA-256 of the file) on chain instead: `swarm-prov-upload chain anchor <data_hash>`. Anchoring needs a wallet with Base Sepolia test ETH. A hash of personal data can still count as personal data. Read the [notes on personal data and the EU General Data Protection Regulation (GDPR)](https://github.com/datafund/swarm_provenance_CLI/blob/main/skills/swarm-provenance-cli/SKILL.md#regulations) in the CLI skill first.

### SDK (TypeScript)

```bash
npm install @datafund/swarm-provenance
# or: pnpm add @datafund/swarm-provenance
```

```typescript
import { ProvenanceClient } from '@datafund/swarm-provenance';

const client = new ProvenanceClient();
const result = await client.upload('Hello, World!', { standard: 'v1' });
console.log('Reference:', result.reference);
```

The SDK's default payment mode is `payment: 'free'`, which uses the gateway's free tier. SDK x402 payments (`payment: { wallet }`) default to Base Sepolia, so paying on the production gateway needs the Base mainnet network and a spending cap: `payment: { wallet, network: 'base', maxAmount: '<USDC>' }`. That spends real USDC. From 0.7.0, `maxAmount` is required on every network except Base Sepolia.

### CLI (Python)

```bash
pip install swarm-provenance-cli
```

The command is `swarm-prov-upload`. Paid use with x402 needs the `[x402]` extra, and blockchain anchoring with the `swarm-prov-upload chain` commands needs the `[blockchain]` extra: `pip install "swarm-provenance-cli[x402,blockchain]"`. The package was called `swarm-provenance-uploader` before 0.13.0 and was installed from git; use the new name.

> **Warning:** the CLI's default gateway is production. Paid uploads (`--x402`) with the default gateway spend **real USDC on Base mainnet**: from 0.13.0 the x402 network follows the gateway (`base` for production, `base-sepolia` for staging and other gateways). Paying on Base mainnet without a prompt needs an explicit per-payment limit, `--max-pay` or `X402_MAX_AUTO_PAY_USD`. To test without real money, point the CLI at the staging gateway with `PROVENANCE_GATEWAY_URL=https://provenance-gateway.dev.datafund.io`, or use `--free` for the free tier.

```bash
# Upload a file on the free tier
swarm-prov-upload --free upload --file /path/to/data.txt --usePool

# Download and verify
swarm-prov-upload download <swarm_reference> --output-dir ./downloads

# Same upload against the staging gateway (for testing)
PROVENANCE_GATEWAY_URL=https://provenance-gateway.dev.datafund.io swarm-prov-upload --free upload --file /path/to/data.txt --usePool
```

- `--free` uses the gateway's free tier (rate-limited, no payment). It is a global option, so it goes before the command. Without it the gateway answers "Payment required".
- `--usePool` takes a ready postage stamp from the gateway's pool (a few seconds) instead of buying a new one (over a minute).

If the upload fails with "Failed to acquire stamp from pool: 429" (on the staging gateway, a testnet) or "No stamps available in pool", the pool can't serve you right now. The pool has a shared daily allowance that resets at 00:00 UTC. On the production gateway a spent allowance shows up as a 402 instead; see the next paragraph. Run the same command without `--usePool`; it buys a new stamp, which takes a few minutes. To see whether the pool has stamps before you upload, run `swarm-prov-upload --free stamps pool-status`. A 429 at other steps comes from the general rate limit: wait a minute and try again.

On the production gateway the free pooled stamps have two daily limits: the pool's shared daily allowance, and 3 free small pooled stamps per day per client. When either is used up, the gateway answers 402 (code `DAILY_STAMP_ALLOWANCE_EXHAUSTED` for the shared allowance, `DAILY_STAMP_ALLOWANCE_PER_CLIENT_EXHAUSTED` for the per-client limit) and the CLI prints "Payment required ... Use --x402 ...", even with `--free`. On production, `--x402` means paying real USDC, so do not follow that suggestion unless you mean to pay. Instead, wait for the reset at 00:00 UTC, use the staging gateway, or run the same command without `--usePool` to buy a new stamp on the free tier (this takes a few minutes).

### MCP Server (AI Agents)

The server is on PyPI as `swarm-provenance-mcp` (Python 3.10 or later). Run it without installing, with [uv](https://docs.astral.sh/uv/):

```bash
uvx swarm-provenance-mcp
```

Add it to your MCP host (starts read-only, no wallet key needed). See [Connect your MCP host](https://github.com/datafund/swarm_provenance_MCP#connect-your-mcp-host) for full instructions.

- **Claude Code** (user scope):
  ```bash
  claude mcp add --scope user swarm-provenance -- uvx swarm-provenance-mcp
  ```
- **Claude Desktop** (`claude_desktop_config.json`) or **Cursor** (`~/.cursor/mcp.json`):
  ```json
  {
    "mcpServers": {
      "swarm-provenance": {
        "command": "uvx",
        "args": ["swarm-provenance-mcp"]
      }
    }
  }
  ```

With no settings (0.3.2 and later) the server lists 15 tools: 10 for storage and 5 read-only chain tools (`verify_hash`, `get_provenance`, `get_provenance_chain`, `lookup_by_storage_ref`, `chain_health`), which need no wallet. With `CHAIN_ENABLED=true`, the server lists 20 tools — adding `chain_balance` and 4 write tools (`anchor_hash`, `record_transform`, `record_merge_transform`, `set_storage_ref`), which need `PROVENANCE_WALLET_KEY` set to a funded Base Sepolia wallet. Without a usable wallet (0.4.0 and later), those 5 tools stay listed, their descriptions state what is missing, and no next-step hints offer them. `CHAIN_ENABLED=false` turns the chain tools off (10 storage tools).

To enable chain writes, put `CHAIN_ENABLED=true` and `PROVENANCE_WALLET_KEY` in the server's env file (`~/.config/swarm-provenance-mcp/.env`, or the absolute path in `SWARM_PROVENANCE_ENV_FILE`), not in host configs (`claude_desktop_config.json`, `~/.claude.json`, `.mcp.json`, `.cursor/mcp.json`).

Other ways to run it:

- `pip install swarm-provenance-mcp`, then use `"command": "swarm-provenance-mcp"` with no `args`.
- Docker: `"command": "docker"`, `"args": ["run", "-i", "--rm", "-e", "SWARM_GATEWAY_URL", "ghcr.io/datafund/swarm-provenance-mcp:latest"]`.

The MCP server uses the gateway's free tier; it cannot make x402 payments.

## Gateway

There are two public gateways:

| Gateway | URL | x402 network | Token | Free tier | Use for |
|---------|-----|--------------|-------|-----------|---------|
| Production | `https://provenance-gateway.datafund.io` | Base mainnet (`base`) | Real USDC | Yes, 3 requests/min; 3 free small pooled stamps per day per client (resets 00:00 UTC) | Real use (alpha) |
| Staging | `https://provenance-gateway.dev.datafund.io` | Base Sepolia (`base-sepolia`) | Test USDC | Yes, 3 requests/min | Integration testing only |

Both accept x402 v1 and v2. For the free tier, send the header `X-Payment-Mode: free` (CLI: `--free`, SDK: `payment: 'free'`). The staging gateway stores data on the real Swarm network; use it for integration testing only.

To self-host, see [swarm_connect](https://github.com/datafund/swarm_connect).

## Status

This toolkit is **alpha** software. There are no guarantees, and refunds should not be expected; spend small amounts and test on the staging gateway or the free tier first.

- The production gateway accepts real payments (USDC on Base mainnet) and also offers a rate-limited free tier.
- On-chain anchoring still uses Base Sepolia (testnet).
- Storage on Swarm is rented — data persistence depends on postage stamp validity.

Feedback: [info@datafund.io](mailto:info@datafund.io).

## Links

- [dataprovenance.app](https://dataprovenance.app) — Datafund demo built on the toolkit
- [npm: @datafund/swarm-provenance](https://www.npmjs.com/package/@datafund/swarm-provenance) — SDK
- [PyPI: swarm-provenance-cli](https://pypi.org/project/swarm-provenance-cli/) — CLI
- [PyPI: swarm-provenance-mcp](https://pypi.org/project/swarm-provenance-mcp/) — MCP server
- [datafund.io](https://datafund.io) — Datafund
- [github.com/datafund](https://github.com/datafund) — all repos

## License

The MIT license covers this repository and the open-source toolkit packages listed under [Components](#components).
