# QuantaPulse Technical Documentation

## 1. Architecture

QuantaPulse is a single-page static web application implemented in `index.html` with vanilla HTML, CSS, and JavaScript. Render serves the static file publicly. The browser sends JSON-RPC POST requests directly to the QMS testnet endpoint:

`https://rpc.testnet.qms.finance`

There is no application server, database, wallet adapter, signing layer, or API-secret storage.

## 2. Network identity

- Network label: QMS Testnet 2
- Expected EVM chain ID: decimal `19480`
- Hexadecimal chain ID: `0x4c18`

The dashboard calls `eth_chainId` and refuses to mark the connection verified if the returned chain ID differs from 19480.

## 3. RPC request format

Each request uses JSON-RPC 2.0 over HTTP POST with a monotonically increasing request ID:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_blockNumber",
  "params": []
}
```

The client checks HTTP status, parses JSON, and surfaces JSON-RPC errors.

## 4. Implemented methods

### Chain verification

- Method: `eth_chainId`
- Parameters: `[]`
- Converts the returned hexadecimal quantity to a number.
- Success condition: returned value equals 19480.

### Latest block

- Method: `eth_blockNumber`
- Parameters: `[]`
- Converts the returned hexadecimal quantity to a decimal display.

### Latest or selected block

- Method: `eth_getBlockByNumber`
- Parameters: `[blockTag, false]`
- Supports decimal input (converted to hex), hexadecimal input, and standard tags such as `latest`.
- Reads block number, timestamp, hash, transaction count, and difficulty when available.
- Converts the Unix timestamp (seconds) to the visitor's local date/time.

### Native balance

- Method: `eth_getBalance`
- Parameters: `[address, "latest"]`
- Validates the EVM address shape before requesting.
- Parses the returned hexadecimal wei quantity as a JavaScript BigInt and formats it using 18 decimal places.
- This is a public read-only query; no wallet connection or signature is involved.

## 5. Latency measurement

The client measures elapsed time around each browser `fetch()` request using `performance.now()`. The dashboard displays the largest elapsed time among the chain ID, block height, and latest-block calls during a refresh. This is a client-observed round-trip duration, not a server-side benchmark.

## 6. Refresh and error handling

- Initial network check runs on page load.
- Network status refreshes every 30 seconds.
- Manual refresh is available.
- HTTP failures, JSON-RPC errors, incorrect chain IDs, and missing block responses are shown in the interface.
- A browser may block direct calls if the upstream RPC does not permit the page's origin through CORS.

## 7. Deployment

- Hosting: Render Static Site
- Public URL: https://quantapulse-qms.onrender.com
- Repository: https://github.com/dashingluc1/My-first-
- Branch: `main`
- Publish directory: repository root (`.`)
- Build command: `echo 'QuantaPulse static site ready'`

## 8. Manual acceptance tests

Run these tests from the deployed browser interface:

1. Confirm the status reads `RPC connected · chain verified`.
2. Confirm chain ID displays `19,480`.
3. Enter `204946` in Inspect a block. A successful response should show the block number, timestamp, hash, transaction count, and difficulty if supplied by the RPC.
4. Enter the all-zero address `0x0000000000000000000000000000000000000000` in Check a QMS wallet balance. A successful response should show a numeric QMS balance (zero is a valid result).
5. For a meaningful account check, repeat with an address you control. Do not provide a private key or seed phrase.

## 9. Known scope boundaries

This release is an RPC dashboard, not a block explorer indexer or wallet. It does not independently verify consensus, validator identities, transaction inclusion proofs, or token contracts. It displays data returned by the configured RPC.
