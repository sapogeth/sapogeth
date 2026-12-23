# Stvor npm packages

npm reported **9,498 downloads** across seven packages from December 23, 2025 through December 22, 2026. The last 30 days, November 23 through December 22, 2026, account for **920 downloads**. npm counts package downloads, including dependency installs and CI activity. The totals do not measure unique users or deployments.

| Package | Purpose | Latest recorded version | 12 months | 30 days |
| --- | --- | --- | ---: | ---: |
| [@stvor/client](https://www.npmjs.com/package/@stvor/client) | Payment API client | `0.2.1` | [659](https://api.npmjs.org/downloads/point/2025-12-23:2026-12-22/@stvor%2Fclient) | [70](https://api.npmjs.org/downloads/point/2026-11-23:2026-12-22/@stvor%2Fclient) |
| [@stvor/core](https://www.npmjs.com/package/@stvor/core) | Payment receipt verification library | `0.2.0` | [525](https://api.npmjs.org/downloads/point/2025-12-23:2026-12-22/@stvor%2Fcore) | [75](https://api.npmjs.org/downloads/point/2026-11-23:2026-12-22/@stvor%2Fcore) |
| [@stvor/verify](https://www.npmjs.com/package/@stvor/verify) | Offline payment receipt CLI | `0.2.1` | [669](https://api.npmjs.org/downloads/point/2025-12-23:2026-12-22/@stvor%2Fverify) | [80](https://api.npmjs.org/downloads/point/2026-11-23:2026-12-22/@stvor%2Fverify) |
| [@stvor/plugin-agent-commerce](https://www.npmjs.com/package/@stvor/plugin-agent-commerce) | elizaOS agent-commerce integration | `0.2.0` | [290](https://api.npmjs.org/downloads/point/2025-12-23:2026-12-22/@stvor%2Fplugin-agent-commerce) | [37](https://api.npmjs.org/downloads/point/2026-11-23:2026-12-22/@stvor%2Fplugin-agent-commerce) |
| [@stvor/sdk](https://www.npmjs.com/package/@stvor/sdk) | Earlier client-side E2EE SDK | `3.5.4` | [6,230](https://api.npmjs.org/downloads/point/2025-12-23:2026-12-22/@stvor%2Fsdk) | [517](https://api.npmjs.org/downloads/point/2026-11-23:2026-12-22/@stvor%2Fsdk) |
| [@stvor/web3](https://www.npmjs.com/package/@stvor/web3) | Earlier Web3 messaging SDK | `0.3.0` | [815](https://api.npmjs.org/downloads/point/2025-12-23:2026-12-22/@stvor%2Fweb3) | [108](https://api.npmjs.org/downloads/point/2026-11-23:2026-12-22/@stvor%2Fweb3) |
| [plugin-stvor-pqc](https://www.npmjs.com/package/plugin-stvor-pqc) | Earlier elizaOS messaging plugin | `0.1.0` | [310](https://api.npmjs.org/downloads/point/2025-12-23:2026-12-22/plugin-stvor-pqc) | [33](https://api.npmjs.org/downloads/point/2026-11-23:2026-12-22/plugin-stvor-pqc) |
| **Total** | | | **9,498** | **920** |

## Package notes

The earlier Stvor project includes an original TypeScript messaging protocol library with a handshake, ratchet, and browser and Node.js interfaces. It uses existing implementations of ML-KEM-768 and ML-DSA-65. [Protocol library source](https://github.com/sapogeth/stvor/tree/3a7bcc1cf0c30b4e9193d3df5fcbe047873fce12/packages/crypto) · [Research preprint](https://eprint.iacr.org/2025/1713)

- `@stvor/client`, `@stvor/core`, and `@stvor/verify` share the payment-verification repository. The published core and client imported successfully in a clean Node 22 install. The installed verifier CLI passed an offline receipt fixture from the repository. The hosted API remained unverified. [Service, packages, and fixtures](https://github.com/stvor-hq/core)
- `@stvor/sdk` is the earlier E2EE package. Its published release imported successfully in Node 22 and npm marks it deprecated. Use the payment client for new Stvor payment integrations. [SDK registry metadata](https://registry.npmjs.org/@stvor%2Fsdk) · [Payment client](https://www.npmjs.com/package/@stvor/client)
- `@stvor/web3` installs from npm, but the v0.3.0 root import failed on Node 22 because the published package could not resolve `dist/account-abstraction.js`. That package remains in the historical download total. [Version metadata](https://registry.npmjs.org/@stvor%2Fweb3/0.3.0)
- The merged elizaOS PR records registry acceptance of the agent-commerce plugin. The earlier `plugin-stvor-pqc` release is a separate package. [Merged registry PR](https://github.com/elizaOS/eliza/pull/9297) · [Earlier package](https://www.npmjs.com/package/plugin-stvor-pqc)
