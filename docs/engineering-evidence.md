# Engineering evidence

The local verification snapshot was recorded on December 22, 2026.

| Project | Scope of evidence | Reproduce or inspect |
| --- | --- | --- |
| Stvor Core | 59 local tests. The published verifier also passed an offline fixture on Node 22. Hosted API operation remains unverified. | [Service tests and fixtures](https://github.com/stvor-hq/core) |
| Zingo Private Contacts | 17 SDK and 26 feature-script checks passed locally. The project records a Testnet payment observed by the recipient wallet at five confirmations. Mainnet named payments remain preview-only. | [Payment record](https://github.com/sapogeth/zingo-private-contacts/blob/main/docs/testnet-payment-evidence.md) |
| TraceRoot | Open proposals at the review snapshot. Benchmark results are author-reported local measurements. | [Contribution index](https://github.com/sapogeth/traceroot-contributions) |
| Halyk | 36/36 with the local public-fixture scorer. Private scoring and official placement are unverified. | [Smoke check](https://github.com/sapogeth/halyk-ai/blob/main/scripts/smoke_qa.py) |
| Speko | 8 local Go fixture tests. React type check and workspace build passed on the publication branch. Live provider calls remain outside the result. | [Go source](https://github.com/sapogeth/speko/tree/main/packages/go) · [Build fix PR](https://github.com/sapogeth/speko/pull/1) |
| AgentBus | Merged upstream on December 23, 2026. 1,361 tests at PR head `cb2fb19`, including the upstream suite and regression changes. The PR attributes the patch and test implementation to Codex and its submission to Ilyas. | [Merged pagination PR](https://github.com/StaysUp/agentbus-cockpit/pull/140) · [Upstream commit](https://github.com/StaysUp/agentbus-cockpit/commit/de8fe035ed6aa3fc8f5c148264c16f46364aedf2) |

[Stvor npm package record](stvor-packages.md)
