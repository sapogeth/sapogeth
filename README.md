# Ilyas Zhaisenbaev

**Backend engineering · Developer tools · Applied cryptography**

I founded [Stvor](https://stvor.xyz) and helped build the backend of an [Astana Hub learning platform](https://edu.astanahub.com/) at BAITC. [Portfolio](https://ilyaszh.vercel.app/)

## Stvor

**7 published npm packages · 9,478 downloads** from Dec 21, 2025 to Dec 20, 2026. [Package breakdown and npm data](docs/stvor-packages.md)

### Payment infrastructure

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/stvor-runner-still.png">
  <img alt="A pixel-art robot crosses three payment verification stages: record intent, check the payload, and verify the receipt offline." src="assets/stvor-runner.gif" width="1120">
</picture>

The Fastify and SQLite service checks a live payment request against its recorded intent and issues a signed receipt for offline verification. [Service](https://github.com/stvor-hq/core) · [TypeScript client](https://www.npmjs.com/package/@stvor/client) · [Receipt library](https://www.npmjs.com/package/@stvor/core) · [Verifier CLI](https://www.npmjs.com/package/@stvor/verify)

### Post-quantum messaging

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/pqc-messaging-still.png">
  <img alt="A robot carries a message past three stages: handshake, ratcheted session, and encrypted message." src="assets/pqc-messaging.gif" width="1120">
</picture>

I built the messaging protocol library from scratch, including its handshake, ratchet, and browser and Node.js interfaces. It uses existing implementations of ML-KEM-768 and ML-DSA-65. [TypeScript library](https://github.com/sapogeth/stvor/tree/3a7bcc1cf0c30b4e9193d3df5fcbe047873fce12/packages/crypto) · [E2EE SDK](https://www.npmjs.com/package/@stvor/sdk) · [Research preprint](https://eprint.iacr.org/2025/1713)

### Agent commerce

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/agent-commerce-still.png">
  <img alt="A robot carries a job record through creation, submission, and recording an outcome." src="assets/agent-commerce.gif" width="1120">
</picture>

Stvor’s ERC-8183 plugin was accepted into the elizaOS registry. [Package](https://www.npmjs.com/package/@stvor/plugin-agent-commerce) · [Merged registry PR](https://github.com/elizaOS/eliza/pull/9297)

## Selected engineering

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/engineering-route-still.png">
  <img alt="A robot visits Zingo, Halyk, and Speko on three connected platforms." src="assets/engineering-route.gif" width="1120">
</picture>

- **Zingo Private Contacts** adds recipient verification and a fresh payment review after address changes in the upstream Zingo PC wallet. [Source](https://github.com/sapogeth/zingo-private-contacts) · [Recorded Testnet payment](https://github.com/sapogeth/zingo-private-contacts/blob/main/docs/testnet-payment-evidence.md)
- **Halyk covenant evaluator** turns loan documents and ledger entries into rule-based decisions. Its checked-in public fixture scores **36/36** with the local scorer. [Source and reproduction](https://github.com/sapogeth/halyk-ai)
- **Speko API clients** include a streaming Go client and React hooks for voice sessions. [Source and tests](https://github.com/sapogeth/speko)

## Upstream proposals

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/upstream-branches-still.png">
  <img alt="Three branches route proposed contributions toward TraceRoot, Harbor, and AgentBus." src="assets/upstream-branches.gif" width="1120">
</picture>

[TraceRoot ingestion](https://github.com/traceroot-ai/traceroot/pull/3867) · [Harbor imports](https://github.com/traceroot-ai/traceroot-harbor/pull/23) · [AgentBus conversation history](https://github.com/StaysUp/agentbus-cockpit/pull/140)
