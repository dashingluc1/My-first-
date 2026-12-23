# QMS Builder Program — Cohort II Submission Draft

## Project
**QuantaPulse — QMS Testnet Intelligence**

## Live demo
https://quantapulse-qms.onrender.com

## Source code
https://github.com/dashingluc1/My-first-

## Short description
QuantaPulse is a lightweight, public QMS Testnet 2 intelligence dashboard. It connects directly from the browser to the QMS JSON-RPC endpoint, verifies the expected chain ID, displays the latest block and timestamp, and provides interactive block lookup and native QMS balance checks. It is read-only and does not require wallet permissions, signing, or private keys.

## What has been shipped
- Public Render deployment.
- Public GitHub source repository.
- Direct browser JSON-RPC integration.
- Chain ID verification for QMS Testnet 2 (19480).
- Latest block height and timestamp display.
- Browser-measured RPC latency.
- Individual block lookup.
- Read-only native balance lookup.
- README and technical documentation.

## Demonstrated live results
A deployed Android Chrome session on 24 December 2026 demonstrated:
- RPC connection successfully established and chain ID 19480 verified.
- Latest block 204,946 and timestamp retrieved.
- Browser RPC round-trip display of 432 ms in the captured session.
- Individual block lookup succeeded for block 204,946. The RPC returned hash `0xc732173827bb249f3afea6e7440ddd9bb1f267a9c26e9212b58d7aea480076fe`, zero transactions, and difficulty zero.
- Balance lookup succeeded for the zero address and returned `2.139000000000000001 QMS`.

The zero-address balance is reported as observed RPC output and is not represented as a typical user-wallet balance.

## Technical documentation
See `README.md` and `docs/TECHNICAL.md` in the public repository.

## Suggested application response
I built QuantaPulse, a live QMS Testnet 2 dashboard that turns direct JSON-RPC access into a simple, inspectable browser experience. The deployed app verifies the chain ID, tracks the latest block and timestamp, measures RPC response time, and lets users inspect individual blocks and read native balances without connecting a wallet or exposing secrets. I tested the live browser RPC connection, individual block lookup, and balance lookup on the public deployment. The project is publicly hosted and its source and technical documentation are available in the linked repository.

## Submission checklist
- [x] Public demo deployed
- [x] Public source repository
- [x] RPC connectivity and chain ID verification
- [x] Latest block and timestamp
- [x] Individual block lookup
- [x] Native balance lookup
- [x] README and technical documentation
- [ ] Submit this project through the Cohort II application form
