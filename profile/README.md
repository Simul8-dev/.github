# Simul8 - External Platform Simulators

**Autonomous, Quantum-Safe, Ultra-Low-Latency External Platform Simulation.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/Simul8-dev/simul8/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/website-simul.sentin8.dev-1a73e8.svg)](https://simul.sentin8.dev)

**Built on [Sentin8](https://sentin8.dev), which is [OpenID Certified](https://sentin8.dev/certification)** - the platform underneath this extension is certified by the OpenID Foundation.

Simul8 is the external-simulators extension of the Sentin8 platform. Every
outside party the platform and its verticals depend on - mobile networks and
SMS aggregators, card networks and payment schemes, identity verifiers and
providers, certificate authorities, watchlists, market venues, clearing houses
and regulatory portals - is an enrolled service speaking that party's own wire
protocol, driven by a deterministic scenario script, operated from one console.

**The external-party rule.** Simul8 is the outside world, not a dependency of
the platform. No platform or vertical service imports Simul8, calls its
management API, or holds a compile-time dependency on it. A consuming service
keeps its existing outside-party adapter unchanged: in a sandbox environment
the outside party's address resolves to the simulator, and the simulator answers
the party's protocol.

## Infrastructure independence

**Sentin8** and Simul8 redefine infrastructure independence by delivering
massive scale directly onto bare-metal, private cloud, and all major
public cloud environments - including **AWS, GCP, and Azure**. Engineered
to bypass the complexity and overhead of Kubernetes or heavy service
meshes, Sentin8 features native auto-scaling and self-healing capabilities
built directly into its core with **minimal to no external dependencies**.
It is purpose-built for ultra-low latency and maximum efficiency, proven
in testing to power real-time services with a blistering throughput of
5,000,000 transactions per second (TPS). With Sentin8, you get
cloud-native resilience and elite performance, stripped of the operational
tax.

Architected for ultimate versatility, Sentin8 is being designed and tested
to power infrastructure across the entire business spectrum, from
**Tier 1 global enterprises to fast-growing startups**. Whether you are
managing massive legacy workloads at the highest enterprise scale or
launching a lean, high-velocity application from a garage, Sentin8
provides the exact same battle-tested reliability and performance to
match your operational needs.

> **A note on our history.** If you found your way here looking for
> **PRIME** - `authPrime`, `exchangePRIME`, and family - you're in the
> right place. Those projects are this one: our open-source
> work is now rebranded to **Sentin8** (this extension is **Simul8**) to
> avoid confusion with other brand names and products. At the same
> time we left our self-hosted **Apache SVN** behind and moved
> everything to GitHub. The lineage goes back further than you might
> expect - here's a fun LinkedIn read from 2017, when the platform was
> still called PRIME and still lived on SVN:
> [Advanced Hybrid Securities Exchange](https://www.linkedin.com/pulse/advanced-hybrid-securities-exchange-hamid-jahanzad/).

## Services

| Service | Outside party it stands in for | What it does |
|---|---|---|
| **[Simul8:Control](https://github.com/Simul8-dev/simul8-control)** | the control plane | The simulator registry, the deterministic scenario registry, the simulated clock, the seeded synthetic world, the message log, and the per-environment opt-in state |
| **[Simul8:Mobile](https://github.com/Simul8-dev/simul8-mobile)** | GSM modem, SMSC, SMS aggregators | The AT-command bridge on a TCP listener, SMS-DELIVER and STATUS-REPORT PDU encoding into the SIM store, and the Twilio, AWS SNS and VoIP.ms aggregator endpoints at the providers' own paths |
| **[Simul8:Mail](https://github.com/Simul8-dev/simul8-mail)** | mail relay, webhook sender | The HTTP SMTP relay gateway the post `smtp_relay` contract posts to, and a signed webhook receiver (HMAC plus timestamp verification) |
| **[Simul8:Push](https://github.com/Simul8-dev/simul8-push)** | APNs, FCM | The device-push provider endpoints with the providers' response shapes: `POST /3/device/{token}` with `apns-id`, and FCM v1 `messages:send` |
| **[Simul8:Pki](https://github.com/Simul8-dev/simul8-pki)** | ACME CA, DNS provider | The RFC 8555 ACME directory the upstream relay drives and the Cloudflare-compatible DNS provider API certificate validation uses |
| **[Simul8:Identity](https://github.com/Simul8-dev/simul8-identity)** | enterprise identity provider | An OpenID Connect provider with a real ES256 id_token signed by a key it publishes in its JWKS, and a SAML identity provider (metadata, SSO redirect, response shape) |
| **[Simul8:Cards](https://github.com/Simul8-dev/simul8-cards)** | card network, scheme, token service | ISO 8583 authorisation, the ISO 20022 `caaa` acceptor flow, the scheme debit rail, the EMV token service provider, and receiving scheme acknowledgements |
| **[Simul8:Payments](https://github.com/Simul8-dev/simul8-payments)** | payout schemes and bank rails | Receiving scheme acknowledgement and payment return, SEPA Credit Transfer, SEPA Instant / TIPS with its timeout classification, FedWire, and the SWIFT AGI receive indication mapping |
| **[Simul8:Data](https://github.com/Simul8-dev/simul8-data)** | identity verifier, watchlist, collateral feed | An ISO/IEC 18013-5 mobile document verifier (mDL and PID), a sanctions and PEP watchlist feed, and a securities position and price feed for collateral valuation |
| **[Simul8:Clearing](https://github.com/Simul8-dev/simul8-clearing)** | clearing house, custodian, regulators | The CCP CDS transmission and trade novation answer, the crypto custodian deposits and withdrawals, and the six regulatory reporting portals |
| **[Simul8:Markets](https://github.com/Simul8-dev/simul8-markets)** | market venue, order-entry venue | The ITCH-style venue feed over a TCP listener with scripted price paths, the FIX 4.2 venue session, and the OUCH 3.1 order-entry venue |
| **[Simul8:Openbanking](https://github.com/Simul8-dev/simul8-openbanking)** | FDX v6 provider | The open-finance provider surface: accounts, transactions, payment networks, customers, consent introspection and revocation, transfers, capability and availability |

## Flutter Apps

| Repository | Description |
|---|---|
| [`simul8-console`](https://github.com/Simul8-dev/simul8-console) | The operator console: simulator status and enable switch, the scenario picker, the seeded world, the live message log, the simulated clock, and the per-environment provider opt-in |

## SDK & Tooling

| Repository | Contents |
|---|---|
| [`simul8-sdk`](https://github.com/Simul8-dev/simul8-sdk) | The `simul8` facade, the simulator/scenario/run wire contracts, the SDUI page builders, and the shared simulator runtime every family service is built from |
| [`simul8-site`](https://github.com/Simul8-dev/simul8-site) | The public website at [simul.sentin8.dev](https://simul.sentin8.dev) |
| [`simul8`](https://github.com/Simul8-dev/simul8) | Group documentation, the registration contract, the fleet targets |

## Platform Dependencies

Simul8 depends on these Sentin8 platform services for cross-cutting concerns:

| Platform Service | What Simul8 gets from it | Dependency direction |
|---|---|---|
| **[Sentin8:Auth](https://github.com/Sentin8/sentin8-auth)** | Machine credentials, token verification, and the Shield authorization engine - every action decided live from resolved roles | simul8 → Auth (verification + M2M identity + Shield policy) |
| **[Sentin8:Bus](https://github.com/Sentin8/sentin8-bus)** | Scenario, clock and opt-in state to the family services; domain events | simul8 → Bus (produce + consume) |
| **[Sentin8:DB](https://github.com/Sentin8/sentin8-db)** | PostgreSQL connection pooling with certificate identity, RLS enforcement | simul8 → DB (one schema per service in the `simul8` database) |
| **[Sentin8:Sys](https://github.com/Sentin8/sentin8-sys)** | Audit journal ingest, organization/environment lifecycle | simul8 → Sys (audit events) |
| **[Sentin8:Secrets](https://github.com/Sentin8/sentin8-secrets)** | Credential references - never credential material | simul8 → Secrets (provider references) |
| **[Sentin8:Dash](https://github.com/Sentin8/sentin8-dash)** | The SDUI renderer and admin host the family pages render in | simul8 → Dash (admin pages) |
| **[Sentin8:BFF](https://github.com/Sentin8/sentin8-bff)** | The operator path: token custody and proxying for the console | simul8 ← BFF (operator tokens proxied) |
| **[Sentin8:Stat](https://github.com/Sentin8/sentin8-stat)** | Business metrics aggregation and telemetry | simul8 → Stat (event ingestion) |

## Key Invariants

- **The external-party rule** - no platform or vertical service imports Simul8,
  calls its management API, or holds a compile-time dependency on it; the
  simulator stands in at the party's own address and speaks the party's own
  protocol
- **Each environment opts in** - an environment adopts a simulator by adding
  the same provider configuration it would add for the real outside party;
  nothing defaults to a simulator
- **Determinism by contract** - a scenario is a pure script: no wall clock, no
  randomness, the same inputs produce the same bytes
- **Fail closed, never counterfeit** - a simulator answers only where the
  environment enabled it and otherwise refuses with a typed 503; it holds no
  production credential and never mints a real identity, token, or certificate
- **The control plane stays off the protocol request path** - scenario and
  clock state reach the family services over MemBus and are cached there
- **Isolation in storage** - every tenant table is `ENABLE`d and `FORCE`d
  through row-level security, and `env_id` scopes every simulator, scenario,
  seed row, and run

---

**Architecture & Design:** simul8 and its underlying concepts were designed by [Hamid Jahanzad](https://www.linkedin.com/in/hamidjahanzad/).
