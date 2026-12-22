# Ilyas Zhaisenbaev

I build backend systems and developer tools for payments, privacy, and AI infrastructure. I founded [Stvor](https://stvor.xyz) and helped build the backend of an [LMS for Astana Hub](https://edu.astanahub.com/) at BAITC.

[Portfolio](https://ilyaszh.vercel.app/)

## Stvor

![Stvor payment verification flow. Record payment intent, check the live payload, and verify the signed receipt offline.](assets/stvor-flow.gif)

Stvor checks whether a payment request still matches the intent recorded before execution. The Fastify and SQLite service issues a signed decision that a recipient can verify offline.

- **Payment tools.** [API and source](https://github.com/stvor-hq/core) · [TypeScript client](https://www.npmjs.com/package/@stvor/client) · [Receipt library](https://www.npmjs.com/package/@stvor/core) · [Verifier CLI](https://www.npmjs.com/package/@stvor/verify)
- **Agent commerce.** Stvor’s ERC-8183 plugin was accepted into the elizaOS registry. [Package](https://www.npmjs.com/package/@stvor/plugin-agent-commerce) · [Merged registry PR](https://github.com/elizaOS/eliza/pull/9297)

**7 published packages · 9,478 npm downloads** across the portfolio from Dec 21, 2025 to Dec 20, 2026. [Package breakdown and sources](docs/stvor-packages.md)

## Post-quantum messaging

I built Stvor’s post-quantum messaging library from scratch, including the handshake, message ratchet, and browser and Node.js interfaces. The protocol uses existing implementations of ML-KEM-768 and ML-DSA-65. [TypeScript library](https://github.com/sapogeth/stvor/tree/3a7bcc1cf0c30b4e9193d3df5fcbe047873fce12/packages/crypto) · [E2EE SDK on npm](https://www.npmjs.com/package/@stvor/sdk) · [Ilyazh-Web3E2E preprint](https://eprint.iacr.org/2025/1713)

## More work

- **Zingo Private Contacts** adds recipient verification and a fresh payment review after an address changes in the upstream Zingo PC wallet. [Source](https://github.com/sapogeth/zingo-private-contacts) · [Recorded Testnet payment](https://github.com/sapogeth/zingo-private-contacts/blob/main/docs/testnet-payment-evidence.md)
- **Halyk covenant evaluator** turns loan documents and ledger entries into deterministic decisions. The checked-in public fixture scores **36/36** with the local scorer. [Source and reproduction](https://github.com/sapogeth/halyk-ai)
- **Speko API clients** include a Go streaming client and React hooks for voice sessions. [Source and tests](https://github.com/sapogeth/speko)

I also submitted upstream proposals for [TraceRoot ingestion](https://github.com/traceroot-ai/traceroot/pull/3867), [Harbor imports](https://github.com/traceroot-ai/traceroot-harbor/pull/23), and [AgentBus conversation history](https://github.com/StaysUp/agentbus-cockpit/pull/140).
