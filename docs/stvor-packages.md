# Stvor npm packages

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="../assets/npm-downloads-still.png">
  <img alt="npm downloads by package group: 7,348 for messaging, 1,843 for payment tools, and 287 for agent commerce." src="../assets/npm-downloads.gif" width="1120">
</picture>

Published package versions and npm downloads checked on December 22, 2026. The download window is December 21, 2025 through December 20, 2026, inclusive. The npm API counts package downloads, including dependency installs and CI activity. The totals do not measure unique users or deployments.

| Package | Purpose | Latest version | Downloads |
| --- | --- | --- | ---: |
| [@stvor/client](https://www.npmjs.com/package/@stvor/client) | Payment API client | `0.2.1` | [658](https://api.npmjs.org/downloads/point/2025-12-21:2026-12-20/@stvor%2Fclient) |
| [@stvor/core](https://www.npmjs.com/package/@stvor/core) | Payment receipt verification library | `0.2.0` | [517](https://api.npmjs.org/downloads/point/2025-12-21:2026-12-20/@stvor%2Fcore) |
| [@stvor/verify](https://www.npmjs.com/package/@stvor/verify) | Offline payment receipt CLI | `0.2.1` | [668](https://api.npmjs.org/downloads/point/2025-12-21:2026-12-20/@stvor%2Fverify) |
| [@stvor/plugin-agent-commerce](https://www.npmjs.com/package/@stvor/plugin-agent-commerce) | elizaOS agent-commerce integration | `0.2.0` | [287](https://api.npmjs.org/downloads/point/2025-12-21:2026-12-20/@stvor%2Fplugin-agent-commerce) |
| [@stvor/sdk](https://www.npmjs.com/package/@stvor/sdk) | Earlier client-side E2EE SDK | `3.5.4` | [6,229](https://api.npmjs.org/downloads/point/2025-12-21:2026-12-20/@stvor%2Fsdk) |
| [@stvor/web3](https://www.npmjs.com/package/@stvor/web3) | Earlier Web3 messaging SDK | `0.3.0` | [810](https://api.npmjs.org/downloads/point/2025-12-21:2026-12-20/@stvor%2Fweb3) |
| [plugin-stvor-pqc](https://www.npmjs.com/package/plugin-stvor-pqc) | Earlier elizaOS messaging plugin | `0.1.0` | [309](https://api.npmjs.org/downloads/point/2025-12-21:2026-12-20/plugin-stvor-pqc) |
| **Total** | | | **9,478** |

## Package notes

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="../assets/package-checks-still.png">
  <img alt="Verification highlights: core and client imports, offline receipt verification, and the merged elizaOS registry PR." src="../assets/package-checks.gif" width="1120">
</picture>

The earlier Stvor project includes an original TypeScript messaging protocol library with a handshake, ratchet, and browser and Node.js interfaces. It uses existing implementations of ML-KEM-768 and ML-DSA-65. [Protocol library source](https://github.com/sapogeth/stvor/tree/3a7bcc1cf0c30b4e9193d3df5fcbe047873fce12/packages/crypto) · [Research preprint](https://eprint.iacr.org/2025/1713)

- `@stvor/client`, `@stvor/core`, and `@stvor/verify` share the payment-verification repository. The published core and client imported successfully in a clean Node 22 install. The installed verifier CLI passed an offline receipt fixture from the repository. The hosted API remained unverified. [Service, packages, and fixtures](https://github.com/stvor-hq/core)
- `@stvor/sdk` is the earlier E2EE package. Its published release imported successfully in Node 22 and npm marks it deprecated. Use the payment client for new Stvor payment integrations. [SDK registry metadata](https://registry.npmjs.org/@stvor%2Fsdk) · [Payment client](https://www.npmjs.com/package/@stvor/client)
- `@stvor/web3` installs from npm, but the v0.3.0 root import failed on Node 22 because the published package could not resolve `dist/account-abstraction.js`. That package remains in the historical download total. [Version metadata](https://registry.npmjs.org/@stvor%2Fweb3/0.3.0)
- The merged elizaOS PR records registry acceptance of the agent-commerce plugin. The earlier `plugin-stvor-pqc` release is a separate package. [Merged registry PR](https://github.com/elizaOS/eliza/pull/9297) · [Earlier package](https://www.npmjs.com/package/plugin-stvor-pqc)
