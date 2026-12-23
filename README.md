# QuantaPulse — QMS Testnet Intelligence

QuantaPulse is a public, read-only browser dashboard for QMS Testnet 2. It queries the QMS JSON-RPC endpoint directly from the visitor's browser and presents network status in a compact interface.

**Live demo:** https://quantapulse-qms.onrender.com  
**Source:** https://github.com/dashingluc1/My-first-

## Features

- Confirms the connected chain using `eth_chainId` (expected chain ID: `19480` / `0x4c18`).
- Reads the current height with `eth_blockNumber`.
- Retrieves the latest block and timestamp with `eth_getBlockByNumber`.
- Looks up an individual block by decimal or hexadecimal block number.
- Reads an EVM account balance using `eth_getBalance` and displays the result in QMS.
- Displays browser request latency and automatically refreshes network status every 30 seconds.
- Requires no wallet connection, signing, private key, API key, or backend proxy.

## Network configuration

| Setting | Value |
| --- | --- |
| Network | QMS Testnet 2 |
| Chain ID | 19480 |
| JSON-RPC | https://rpc.testnet.qms.finance |
| Native currency display | QMS |
| Explorer | https://testnet.qmsscan.io |

## Run locally

This is a static site with no build step.

1. Clone this repository.
2. Open `index.html` in a modern browser, or serve the repository root with any static HTTP server.
3. The browser must be able to reach the configured RPC endpoint and the endpoint must allow cross-origin browser requests (CORS).

## Read-only RPC methods

| Method | Purpose |
| --- | --- |
| `eth_chainId` | Verify the target chain |
| `eth_blockNumber` | Read latest block height |
| `eth_getBlockByNumber` | Read latest or selected block |
| `eth_getBalance` | Read an address's native-token balance |

QuantaPulse does not submit transactions or request wallet permissions.

## Live acceptance test results

The deployed browser application was manually tested on 24 December 2026:

| Test | Result |
| --- | --- |
| Browser RPC connection | PASS |
| Chain ID verification | PASS — 19480 |
| Latest block retrieval | PASS — block 204,946 |
| Latest block timestamp | PASS — 24 Dec 2026, 00:33:57 |
| Browser RPC round trip | 432 ms reported in the captured session |
| Individual block lookup | PASS — block 204,946; hash returned; 0 transactions; difficulty 0 |
| Native balance lookup | PASS — zero address returned 2.139000000000000001 QMS |

The zero address balance is recorded as observed RPC output, not interpreted as a typical wallet balance. A separate address-controlled-by-user test is recommended for a meaningful account check.

## Security and limitations

- Never enter a seed phrase or private key. The app has no reason to request either.
- Wallet balance lookup is a public read operation; it does not connect or sign with the wallet.
- RPC availability, CORS policy, returned data, and latency depend on the upstream QMS endpoint and the visitor's network.
- The displayed request time is measured in the browser and is not a validator or consensus performance metric.
- This dashboard displays data returned by the configured RPC; it does not independently verify consensus or transaction inclusion proofs.

## License

No license has been declared yet. All rights remain with the repository owner unless a license is added.
