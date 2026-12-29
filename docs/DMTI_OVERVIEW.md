# Project Case Studies — DannyTech

This document is the evidence register for the public portfolio. It is intentionally conservative: proposed architecture, active development and completed verification are different states.

## 1. DMTI — D-Merchant Trading Infrastructure

**Problem:** Distributed trading workflows can become unsafe when asynchronous events, transaction state, wallet balances, external execution and recovery are not coordinated.

**Engineering direction:** A modular, event-driven transactional system with explicit state transitions, idempotency, durable ledger records, outbox processing, replay, reconciliation and operational observability.

**Technology references:** Node.js, PostgreSQL, Redis Streams, Telegram interface, Linux/Ubuntu and process/runtime tooling.

**Portfolio status:** In development. The public portfolio repository documents the project. The operational repository is private; private code, runtime logs and credentials are not included here.

**Evidence required for stronger claims:** Current commit baseline, passing test output, successful end-to-end workflow, database and stream health, recovery/replay test records, sanitized runtime screenshots and an independent re-audit.

**Applicable roles:** Junior backend developer, infrastructure support, software engineering trainee, technical documentation.

## 2. AEGIS Audit

**Problem:** Repository documentation, architecture and tests can drift apart, making it difficult to distinguish a verified defect from a missing evidence trail.

**Design direction:** Local-first repository baseline capture, file and dependency inventory, architecture mapping, specification comparison, test-evidence review, severity classification and reproducible findings.

**Portfolio status:** Design-stage concept. Do not describe it as a shipped audit product or certified scanner until an implementation and repeatable test evidence exist.

**Evidence required:** Working CLI or interface, sample repository audit, deterministic output, unit/integration tests and a sample report with traceable findings.

**Applicable roles:** QA/support engineering, technical documentation, junior software engineering.

## 3. DMTI Launchpad

**Problem:** Token launch workflows need explicit handling of intent, verification, uncertain outcomes, reconciliation and retry authorization.

**Design direction:** A separate Solana launch lifecycle with guarded state transitions. Uncertain outcomes should enter reconciliation rather than trigger blind retries.

**Portfolio status:** Proposed product design. This is separate from the DMTI trading runtime. No live launches, funds, liquidity or deployed contracts are claimed.

**Evidence required:** Approved specification, state-machine implementation, test suite, devnet demonstration and security review.

**Applicable roles:** Junior Web3/backend development, QA and technical analysis.

## 4. DannyTech Spot Agent

**Problem:** A trading signal alone is not a complete trading system; market data, risk limits, order state, fees and reconciliation also matter.

**Design direction:** SOL/BTC market-data validation, explicit strategy rules, risk checks, paper execution, position accounting and performance review.

**Portfolio status:** Experimental learning project. No live execution, profitability or investment performance is claimed.

**Evidence required:** Reproducible paper-trading runs, fee/slippage assumptions, test cases, performance report and clear separation from live credentials.

**Applicable roles:** Junior backend development, automation and QA.

## 5. Linux, Docker and Deployment Labs

**Scope:** Shell navigation, file operations, permissions, environment variables, Docker images and containers, logs, ports and basic troubleshooting.

**Portfolio status:** Learning lab. Publish individual exercises with commands, expected output, observed output and lessons learned.

**Evidence required:** Sanitized terminal captures, source files, repeatable commands and successful local tests.

**Applicable roles:** IT support, junior DevOps/infrastructure support and technical operations.

## 6. Networking and CCTV Support

**Scope:** Network setup and troubleshooting, CCTV installation support, connectivity checks, equipment configuration and handover documentation.

**Portfolio status:** Service capability area. Add only actual completed work with permission to publish.

**Evidence required:** Approved photos, project date/location at a non-sensitive level, scope, equipment, work performed, test/acceptance result and customer permission.

**Applicable roles:** Network technician, CCTV technician and IT support.

---

## Evidence maturity labels

- **Verified:** A specific implementation or outcome has supporting test/runtime evidence that can be inspected.
- **In development:** Work is actively being implemented; completion is not claimed.
- **Design stage / Proposed:** Architecture, requirements or workflows are documented, but implementation is not established.
- **Learning lab / Experimental:** A bounded learning or evaluation exercise; not a production service.
- **Service area:** A capability offered for scoped work; completed customer engagements require their own evidence.

## Publication checklist

Before publishing a project claim, confirm:

1. The repository or artifact is the correct project and baseline.
2. The claim describes what was actually implemented.
3. Test evidence matches the claim and is recent enough to be relevant.
4. Screenshots do not expose secrets, private infrastructure or customer data.
5. Proposed components are clearly labelled as proposed.
6. Public links work and lead to the referenced project.
