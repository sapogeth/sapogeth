# Ilyas Zhaisenbayev

Software engineer working on backend systems, AI infrastructure, developer tools, and applied cryptography. I build verification services, data pipelines, and SDKs, with an emphasis on making failure cases reproducible.

## Selected projects

- **Zingo Private Contacts** is my Codex-assisted extension of the upstream Zingo PC wallet. It adds recipient verification and fresh payment review after address changes. [Source](https://github.com/sapogeth/zingo-private-contacts) · [Recorded Testnet payment](https://github.com/sapogeth/zingo-private-contacts/blob/main/docs/testnet-payment-evidence.md)
- **Stvor** uses Fastify and SQLite to check payment intent before execution and issue receipts that can be verified offline. [Service, client, and test fixtures](https://github.com/stvor-hq/core)
- **Halyk covenant evaluator** evaluates loan documents and ledger rows with deterministic rules. Its checked-in public fixture scored 36/36 with the local scorer. [Python source and reproduction](https://github.com/sapogeth/halyk-ai)
- **Speko API client workspace** contains a Go streaming client and React hooks for voice sessions. The Go suite exercises cancellation and API errors against a local HTTP server. [Source and tests](https://github.com/sapogeth/speko)

## Open upstream proposals

- **TraceRoot and Harbor** · Proposed fixes for OTLP ingestion, resource use, and evaluation snapshot consistency. [Ingestion PR](https://github.com/traceroot-ai/traceroot/pull/3867) · [Harbor PR](https://github.com/traceroot-ai/traceroot-harbor/pull/23) · [Contribution index](https://github.com/sapogeth/traceroot-contributions)
- **AgentBus Cockpit** · I submitted a Codex-authored patch and regression tests for a race between live refresh and history pagination. [Upstream PR](https://github.com/StaysUp/agentbus-cockpit/pull/140)

Earlier research · [Ilyazh-Web3E2E preprint](https://eprint.iacr.org/2025/1713) · [Stvor messaging prototype](https://github.com/sapogeth/stvor)
