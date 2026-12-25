# Finding A Bed Tonight — Project Documentation

*A family of five is sitting in a parking lot at midnight. A social worker has 30 minutes. Right now, that social worker is making phone calls — to shelters that may be closed, full, or unable to serve that family's specific needs.*

**No more midnight phone calls.**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/ccradle/finding-a-bed-tonight/blob/main/LICENSE)

Open-source emergency shelter bed availability platform — project documentation, specifications, and planning artifacts.

**[View the Demo Walkthrough](https://ccradle.github.io/findABed/demo/index.html)** — 18 annotated screenshots covering login, bed search, reservations, coordinator dashboard, admin panel, observability, Grafana, and Jaeger. Also works offline: clone the repo and open `demo/index.html`. Regenerate with `./demo/capture.sh`.

**[DV Opaque Referral Walkthrough](https://ccradle.github.io/findABed/demo/dvindex.html)** — 7 screenshots showing the privacy-preserving referral flow for domestic violence shelters (designed to support VAWA/FVPSA requirements).

**[HMIS Bridge Walkthrough](https://ccradle.github.io/findABed/demo/hmisindex.html)** — 4 screenshots showing how bed inventory is prepared and queued for HMIS vendors (not yet tested with a real vendor), with DV aggregation and Grafana monitoring.

**[CoC Analytics Walkthrough](https://ccradle.github.io/findABed/demo/analyticsindex.html)** — 6 screenshots showing the analytics dashboard: executive summary, utilization trends, demand signals, batch job management, HIC/PIT export, Grafana CoC Analytics.

---

## Problem Statement & Business Value

### The Problem

A family of five is sitting in a parking lot at midnight. A social worker has 30 minutes before the family stops cooperating. Right now, that social worker is making phone calls — to shelters that may be closed, full, or unable to serve that family's specific needs. There is no shared system for real-time shelter bed availability in most US communities.

Commercial software does not serve this space because there is no profit motive. Homeless services operate on tight grants with no margin for per-seat licensing. The result: social workers keep personal spreadsheets, shelter coordinators answer midnight phone calls, and families wait in parking lots while the system fails them.

### The Goal

An open-source platform that matches individuals and families experiencing homelessness to available shelter beds in real time. Designed to reduce total crisis-to-placement time from an estimated 55–140 minutes (serial phone calls, stale spreadsheets) to 25–45 minutes by providing real-time bed availability with a 3-tap hold to secure the bed during transport. It runs on one server with PostgreSQL. Setups for large metro areas are planned and not built yet.

### Business Value

| Stakeholder | Value |
|---|---|
| **Families/individuals in crisis** | Faster placement, fewer nights unsheltered |
| **Social workers/outreach teams** | Reduced cognitive load, real-time availability instead of phone calls |
| **Shelter coordinators** | 3-tap bed count updates, automated reporting |
| **City/county governments** | Data-driven resource allocation, HUD reporting |
| **Foundations/funders** | Measurable impact metrics, cost-effective open-source model |

### Related Repositories

| Repository | Description |
|---|---|
| [finding-a-bed-tonight](https://github.com/ccradle/finding-a-bed-tonight) | Code monorepo — Spring Boot backend, React PWA frontend, Terraform infrastructure |

### How It Fits Together

```
┌──────────────────────────────────────────────────────────────────┐
│                    Docs Repo (this repo)                         │
│  Proposals · Designs · Specs · Tasks · Playbooks                 │
└────────────────────────────┬─────────────────────────────────────┘
                             │ OpenSpec workflow drives implementation
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                    Code Repo (finding-a-bed-tonight)             │
│  Backend (Spring Boot) · Frontend (React PWA) · Infra (Terraform)│
└────────────────────────────┬─────────────────────────────────────┘
                             │ Deploy
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                    Deployed Platform                             │
│  One server: the application and PostgreSQL                      │
└──────────────────────────────────────────────────────────────────┘
```

---

## OpenSpec Workflow

### What Is OpenSpec?

[OpenSpec](https://openspec.dev) is a lightweight spec-driven development framework designed for AI coding assistants. Specifications, proposals, and designs live in the repository alongside code — ensuring every feature is documented before it is implemented.

GitHub: [https://github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)

### How We Use It

Every feature starts as an OpenSpec change and follows this lifecycle:

1. **Proposal** — Business case and scope
2. **Design** — Architecture decisions and trade-offs
3. **Specs** — Capability specifications with requirements and scenarios
4. **Tasks** — Implementation task list with checkpoints
5. **Implementation** — Code written against the spec
6. **Verification** — `/opsx:verify` confirms implementation matches specs
7. **Archive** — Change is finalized and archived

### Directory Structure

```
openspec/
├── config.yaml                          # OpenSpec configuration
├── specs/                               # Main project specifications (91 capabilities)
│   ├── auth-and-roles/                  # JWT auth, OAuth2 SSO, RBAC, API keys, DV access control
│   ├── auth-rate-limiting/              # bucket4j brute force protection on login endpoints
│   ├── bed-availability-query/          # Real-time bed search with ranked results
│   ├── bed-reservation/                 # Soft-hold reservations with auto-expiry
│   ├── cross-tenant-isolation-test/     # Concurrent virtual thread multi-tenant verification
│   ├── jwt-startup-validation/          # @PostConstruct secret strength assertion
│   ├── rls-enforcement/                 # PostgreSQL RLS + connection pool dvAccess reset
│   ├── security-headers/                # X-Content-Type-Options, X-Frame-Options, Referrer-Policy
│   ├── security-scan-baseline/          # OWASP ZAP scan documentation
│   ├── typography-system/               # Global CSS, design tokens, system font stack
│   ├── typography-playwright-tests/     # Font consistency + WCAG 1.4.12 text spacing tests
│   ├── wcag-accessibility-compliance/   # WCAG 2.1 AA: axe-core, focus, color, touch targets, text spacing
│   └── ... (79 more capabilities)       # Shelters, surge, HMIS, analytics, observability, platform_user/MFA, audit chain, demo defenses, etc.
└── changes/
    ├── mcp-agent-integration/           # Active: MCP server + reference agent (specced, not yet implemented)
    │   ... (11 other active changes)    # Run `openspec list --json` for the canonical list
    └── archive/                         # 65 completed changes (run `openspec list --archived` to enumerate)
        ├── 2026-03-20-platform-foundation/           # v0.1.0 — backend, auth, shelter, PWA
        ├── 2026-03-20-bed-availability/              # v0.2.0 — snapshots, search, freshness
        ├── 2026-03-20-reservation-system/            # v0.3.0 — holds, countdown, auto-expiry
        ├── 2026-03-21-asyncapi-contract-hardening/   # DV security annotations
        ├── 2026-03-21-infra-security-hardening/      # OWASP gate, Terraform posture
        ├── 2026-03-21-e2e-test-automation/           # v0.5.0 — Playwright, Karate, Gatling
        ├── 2026-03-21-e2e-test-automation-hardening/ # v0.6.0 — RLS enforcement, DV canary
        ├── 2026-03-21-surge-mode/                    # v0.7.0 — White Flag, overflow capacity
        ├── 2026-03-22-operational-monitoring/         # v0.8.0 — Micrometer, OTel, Grafana
        ├── 2026-03-22-oauth2-redirect-flow/          # v0.9.0 — PKCE, Keycloak, SSO buttons
        ├── 2026-03-22-offline-demo-capture/          # Demo screenshots + walkthroughs
        ├── 2026-03-24-security-dependency-upgrade/   # v0.9.1 — 16 CVEs resolved
        ├── 2026-03-24-legal-language-corrections/    # "designed to support" framing
        ├── 2026-03-23-bed-availability-calculation-hardening/ # v0.9.2 — 9 invariants
        ├── 2026-03-23-dv-opaque-referral/            # v0.10.0 — VAWA zero-PII tokens
        ├── 2026-03-24-dv-address-redaction/          # v0.10.1 — configurable address policy
        ├── 2026-03-25-hmis-bridge/                   # v0.11.0 — async HMIS push, DV aggregation
        ├── 2026-03-25-coc-analytics/                 # v0.12.0 — Spring Batch, HIC/PIT export
        ├── 2026-03-25-demo-seed-data/                # v0.12.1 — 28-day activity data
        ├── 2026-03-26-wcag-accessibility-audit/      # v0.13.0 — axe-core, ARIA, ACR
        ├── 2026-03-26-hold-duration-admin-config/    # v0.13.1 — 45→90 min, Admin UI
        ├── 2026-03-27-security-hardening-pre-pilot/  # v0.15.0 — JWT, rate limit, ZAP scan
        └── 2026-03-27-font-consistency-audit/        # v0.15.1 — typography system, lint cleanup
```

### Available Commands

| Command | Purpose |
|---|---|
| `/opsx:new` | Create a new change — scaffolds the change directory |
| `/opsx:ff` | Fast-forward through all artifact creation (proposal through tasks) |
| `/opsx:continue` | Resume work on an in-progress change |
| `/opsx:apply` | Implement tasks from tasks.md |
| `/opsx:verify` | Verify implementation matches all artifacts |
| `/opsx:sync` | Sync delta specs to main specs if drift detected |
| `/opsx:archive` | Finalize and archive the completed change |

### Archived Changes

- **[platform-foundation](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-20-platform-foundation/)** — Modular monolith backend, multi-tenant auth, shelter profiles, data import, observability, PWA, CI/CD, Terraform. 130/131 tasks. Archived 2026-03-20.
- **[bed-availability](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-20-bed-availability/)** — Real-time bed availability with append-only snapshots, ranked bed search, coordinator update flow, data freshness. 40/40 tasks. Archived 2026-03-20.
- **[reservation-system](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-20-reservation-system/)** — Soft-hold bed reservations with auto-expiry, availability integration, countdown UI. 44/44 tasks. Archived 2026-03-20.
- **[asyncapi-contract-hardening](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-21-asyncapi-contract-hardening/)** — DV security annotations (x-security), surge payload enrichment. 10/10 tasks. Archived 2026-03-21.
- **[infra-security-hardening](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-21-infra-security-hardening/)** — DynamoDB protection, OWASP CVE gate, Terraform security posture. 10/10 tasks. Archived 2026-03-21.
- **[e2e-test-automation](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-21-e2e-test-automation/)** — Playwright UI + Karate API end-to-end test suite with CI pipeline. 49/49 tasks. Archived 2026-03-21.
- **[e2e-test-automation-hardening](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-21-e2e-test-automation-hardening/)** — RLS enforcement, DV canary gate, reservation E2E, offline queue, Gatling perf suite. 35/35 tasks. Archived 2026-03-21.
- **[surge-mode](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-21-surge-mode/)** — White Flag emergency activation, overflow capacity, surge broadcast, bed search integration. 37/37 tasks. Archived 2026-03-21.
- **[operational-monitoring](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-22-operational-monitoring/)** — Cloud-agnostic Micrometer metrics, OTel tracing, @Scheduled monitors (stale shelter, DV canary, temperature/surge gap), Grafana dashboards, Admin UI observability tab, management port security. 68/68 tasks. Tagged v0.8.0. Archived 2026-03-22.
- **[oauth2-redirect-flow](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-22-oauth2-redirect-flow/)** — OAuth2 authorization code + PKCE, dynamic client registration, closed registration, Keycloak dev profile, JWKS circuit breaker, Admin UI provider management. 69/69 tasks. Tagged v0.9.0. Archived 2026-03-22.
- **[offline-demo-capture](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-22-offline-demo-capture/)** — Demo screenshot capture and walkthrough. 15/15 tasks. Archived 2026-03-22.
- **[security-dependency-upgrade](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-24-security-dependency-upgrade/)** — Spring Boot 3.4.4→3.4.13, springdoc 2.8.6→2.8.16, 16 CVEs resolved. 35/35 tasks. Tagged v0.9.1. Archived 2026-03-24.
- **[legal-language-corrections](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-24-legal-language-corrections/)** — Qualify compliance claims, add disclaimers, consent reasoning, PII risk notes. 17/17 tasks. Archived 2026-03-24.
- **[bed-availability-calculation-hardening](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-23-bed-availability-calculation-hardening/)** — Single source of truth for `beds_total` (eliminated `shelter_capacity` table), 9-invariant server-side enforcement, concurrent hold safety, unified coordinator UI with `data-testid` locators. 117/117 tasks. Tagged v0.9.2. Archived 2026-03-23.
- **[dv-opaque-referral](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-23-dv-opaque-referral/)** — Zero-PII referral tokens (designed to support VAWA/FVPSA), warm handoff, defense-in-depth RLS (SET ROLE + dvAccess check), DV Grafana dashboard, address redaction. 114/114 tasks. Tagged v0.10.0. Archived 2026-03-23.
- **[dv-address-redaction](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-24-dv-address-redaction/)** — Configurable tenant policy for DV shelter address visibility (ADMIN_AND_ASSIGNED/ADMIN_ONLY/ALL_DV_ACCESS/NONE), API-level redaction, secured policy change endpoint. 46/46 tasks. Tagged v0.10.1. Archived 2026-03-24.
- **[hmis-bridge](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-25-hmis-bridge/)** — Async push of bed inventory (HMIS Element 2.07) to vendors (Clarity/WellSky/ClientTrack), outbox pattern, DV aggregation, Admin UI export tab, Grafana dashboard. 85/85 tasks. Tagged v0.11.0. Archived 2026-03-25.
- **[coc-analytics](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-25-coc-analytics/)** — Aggregate analytics dashboard, HIC/PIT exports, unmet demand tracking, Spring Batch job management, pre-aggregation, DV small-cell suppression (D18). 137/142 tasks. Tagged v0.12.0. Archived 2026-03-25.
- **[demo-seed-data](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-25-demo-seed-data/)** — Realistic 28-day activity data, exception logging hardening (22 catch blocks), bed search query optimization (Little's Law + V25 index). 54/56 tasks. Tagged v0.12.1. Archived 2026-03-25.
- **[wcag-accessibility-audit](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-26-wcag-accessibility-audit/)** — WCAG 2.1 AA: axe-core CI gate (zero violations), focus management, color independence, touch targets, ARIA remediation, session timeout warning (alertdialog), ACR document (VPAT 2.5), virtual screen reader tests, legal language review. 63/70 tasks. Tagged v0.13.0. Archived 2026-03-26.
- **[hold-duration-admin-config](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-26-hold-duration-admin-config/)** — Admin UI for hold duration configuration (default 45→90 min), tenant config GET+merge+PUT, Swagger 401 fix (web.ignoring), observability null-safety, clean-room validation. 58/58 tasks. Tagged v0.13.1–v0.13.3. Archived 2026-03-26.
- **[java25-boot4-virtual-threads](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-26-java25-boot4-virtual-threads/)** — Java 21→25 LTS, Spring Boot 3.4→4.0, virtual threads (ScopedValue tenant context), Spring Batch 5→6, Karate 2.0, ConnectionPoolMonitor, BoundedFanOut utility. Tagged v0.14.0. Archived 2026-03-26.
- **[security-hardening-pre-pilot](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-27-security-hardening-pre-pilot/)** — JWT startup validation, universal exception handler with Micrometer metrics, security headers (Spring DSL + nginx), bucket4j auth rate limiting, cross-tenant isolation tests (CountDownLatch + DB-level), DV concurrent isolation tests, OWASP ZAP scan baseline, JWKS degradation review. 36/36 tasks. Tagged v0.15.0. Archived 2026-03-27.
- **[font-consistency-audit](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-27-font-consistency-audit/)** — Global CSS with system font stack, CSS custom properties design tokens, all 13 components migrated to var() tokens, 16 ESLint errors resolved, WCAG text spacing audit, 4 Playwright typography tests. 28/28 tasks. Tagged v0.15.1. Archived 2026-03-27.
- **[zap-nginx-headers](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-30-zap-nginx-headers/)** — OWASP ZAP baseline: HSTS, CSP, COEP, server_tokens off, nginx add_header inheritance fix, Cache-Control for SPA. 9/9 tasks. Archived 2026-03-30.
- **[import-hardening](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-30-import-hardening/)** — Fix admin import navigation (Link vs a href), CSV injection prevention (CWE-1236), MIME validation, field length validation, 29 new tests. 15/15 tasks. Tagged v0.22.0. Archived 2026-03-30.
- **[nginx-dev-parity](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-30-nginx-dev-parity/)** — --nginx flag for dev-start.sh, Playwright nginx profile, SSE connectivity test, auth origin fix. 12/12 tasks. Archived 2026-03-30.
- **[sse-stability](https://github.com/ccradle/findABed/tree/main/openspec/changes/archive/2026-03-31-sse-stability/)** — SseEmitter -1L timeout, fetch-event-source, Last-Event-ID replay, NetworkFirst cache, IllegalStateException race fix, Micrometer metrics, Grafana panels, SseStabilitySimulation. 24/24 tasks. Tagged v0.23.0. Archived 2026-03-31.

> **Note:** After v0.23 (March 2026), the change archive grew faster than this README. Run `openspec list --archived --json` from the docs repo for the canonical listing of all **65 archived changes through v0.52**. Highlights since v0.23:
> - **v0.34.0 — coc-admin-escalation** — DV referral escalation queue, claim/release soft-locks, coordinator-DV-shelter assignment policy
> - **v0.39.0 — cross-tenant-isolation-audit** — `findById(UUID)` audit across ~30 call sites + RLS hardening (warroom-driven)
> - **v0.45.0 — multi-tenant-production-readiness Phase A** — pgaudit, observability profile, OCI Always Free deploy
> - **v0.48.0 — Phase B FORCE RLS** — 7 regulated tables locked down at the database layer
> - **v0.49.0 — operational-alerting** — Prometheus → Alertmanager → Gmail SMTP + ntfy.sh push
> - **v0.50.0 — deploy-rehearsal-harness** — operator-laptop prod-mirror gate (`make rehearse-deploy`)
> - **v0.51.0 — Phase F crypto-shred** — per-tenant wrapped DEKs, real hardDelete tenant lifecycle
> - **v0.52.0 — Phase G-1/G-2/G-3** — tamper-evident audit chain + OCI external anchor, audit-chain verifier
> - **v0.53.0 (in PR review) — Phase G-4** — platform admin split (PLATFORM_OPERATOR + platform_user + MFA), per-action `platform_admin_access_log`, DV-aware demo defenses, accessibility refinements, platform-admin Prometheus monitoring

### Active Changes

12 active OpenSpec changes (run `openspec list --json` for the canonical list with status). Highlights:

- **[platform-admin-split-and-access-log](https://github.com/ccradle/findABed/tree/main/openspec/changes/platform-admin-split-and-access-log/)** — In PR review (PR #164) for v0.53. Splits PLATFORM_ADMIN authority into PLATFORM_OPERATOR + COC_ADMIN with mandatory MFA, per-action audit log, DV defenses, a11y refinements, platform monitoring.
- **[mcp-agent-integration](https://github.com/ccradle/findABed/tree/main/openspec/changes/mcp-agent-integration/)** — Spring AI MCP server (28 tools, Streamable HTTP), reference agent (4 scenarios), DV guardrails, OAuth 2.1 auth.
- **[multi-tenant-production-readiness](https://github.com/ccradle/findABed/tree/main/openspec/changes/multi-tenant-production-readiness/)** — Phase A/B/C/D/F/G slice plan, partial: A+B+C+D+F+G-1/2/3 shipped; G-4 in PR.
- **[sse-backpressure-phase2](https://github.com/ccradle/findABed/tree/main/openspec/changes/sse-backpressure-phase2/)** — SSE Phase 2 audit findings (5 code bugs + 8 spec gaps).
- **[notification-deep-linking](https://github.com/ccradle/findABed/tree/main/openspec/changes/notification-deep-linking/)** — Notification → focused-row routing, ≤30s time-to-accept target.
- **[transitional-reentry-support](https://github.com/ccradle/findABed/tree/main/openspec/changes/transitional-reentry-support/)** — V90-V93 reentry-spec migrations queued post-v0.53.
- **[capacitor-native-app](https://github.com/ccradle/findABed/tree/main/openspec/changes/capacitor-native-app/)** — Push notifications, biometric auth, SQLite offline (#53).
- **[issue-reporting-feedback](https://github.com/ccradle/findABed/tree/main/openspec/changes/issue-reporting-feedback/)** — In-app issue reporting (#67).
- **[unified-profile-menu](https://github.com/ccradle/findABed/tree/main/openspec/changes/unified-profile-menu/)** — Avatar trigger + /settings page (#60).
- **[researcher-engagement](https://github.com/ccradle/findABed/tree/main/openspec/changes/researcher-engagement/)** — Data inventory and pilot partnership pathway (#80).
- **[opsx-runbook-draft-skill](https://github.com/ccradle/findABed/tree/main/openspec/changes/opsx-runbook-draft-skill/)** + **[ci-runbook-consulted-check](https://github.com/ccradle/findABed/tree/main/openspec/changes/ci-runbook-consulted-check/)** — Runbook authoring tooling.

### How to Contribute a Change

1. Fork this repository
2. Create a feature branch
3. Run `/opsx:new` to scaffold a new change
4. Develop specs with `/opsx:ff`
5. Implement with `/opsx:apply`
6. Verify with `/opsx:verify`
7. Submit a pull request

---

## Repository Structure

```
findABed/                                        # Docs repo root
├── README.md                                    # This file
├── CLAUDE-CODE-BRIEF.md                         # AI session primer
├── MCP-BRIEFING.md                              # MCP server decision record
├── fabt-openspec-proposal.md                    # Original OpenSpec proposal
├── fabt-hsds-extension-spec.md                  # HSDS 3.0 bed availability extension
├── finding-a-bed-tonight-proposal.docx          # Business case and solution overview
├── city-adoption-playbook.docx                  # Guide for cities adopting the platform
├── shelter-onboarding-workflow.docx             # 7-day shelter onboarding process
├── PERSONAS.md                                  # User and team personas for UX, QA, accessibility
├── PRE-DEMO-CHECKLIST.md                        # Pre-demo gap tracking (tiered: blocking, important, future)
├── demo/                                        # Offline demo walkthroughs
│   ├── index.html                               # Main walkthrough (18 screenshots)
│   ├── dvindex.html                             # DV opaque referral walkthrough (7 screenshots)
│   ├── hmisindex.html                           # HMIS bridge walkthrough (4 screenshots)
│   ├── analyticsindex.html                      # CoC analytics walkthrough (6 screenshots)
│   ├── capture.sh                               # Regenerate screenshots via Playwright
│   └── screenshots/                             # 35 captured views across 4 walkthroughs
├── openspec/                                    # OpenSpec artifacts
│   ├── config.yaml                              # OpenSpec configuration
│   ├── specs/                                   # Main specs (57 capabilities, synced from changes)
│   └── changes/
│       └���─ archive/                             # 24 archived changes
├── scripts/                                     # Docs-repo CI guards
│   └── ci/
│       └── check-contact-placeholder.sh         # info-email-contact §9 guard
├── contact.js                                   # info-email-contact §6 static-site fetcher
└── finding-a-bed-tonight/                       # Code monorepo (Git submodule)
```

---

## CI Guards

The docs repo carries a small set of shell-based guards that catch
content drift in the static-site tree.

| Guard | What it checks | When |
|---|---|---|
| [`scripts/ci/check-contact-placeholder.sh`](scripts/ci/check-contact-placeholder.sh) | Every in-scope HTML page has the canonical `class="contact-email"` placeholder, `aria-live="polite"`, the `/contact.js` script tag, a `<noscript>` GH-issues fallback, and NO literal `@findabed.org` email in source. The 14-page list is baked in (not a glob); adding a new page requires an explicit code change. | Run before any commit that touches `index.html`, `404.html`, or `demo/*.html`. Future: wire to a precommit hook or GH Actions workflow (info-email-contact §9.4). |

**To run:**

```bash
bash scripts/ci/check-contact-placeholder.sh
```

Exit codes:
- `0` — all checks pass
- `1` — at least one check failed (message names file + check)
- `2` — invocation error (file from canonical list missing)

Exit-1 is the regression case; exit-2 means the canonical list and the filesystem are out of sync (someone removed a page without updating the script).

---

## Key Documents

| Document | Description |
|---|---|
| [finding-a-bed-tonight-proposal.docx](https://github.com/ccradle/findABed/blob/main/finding-a-bed-tonight-proposal.docx) | Business case, target users, solution overview |
| [fabt-hsds-extension-spec.md](https://github.com/ccradle/findABed/blob/main/fabt-hsds-extension-spec.md) | HSDS 3.0 bed availability extension specification |
| [fabt-openspec-proposal.md](https://github.com/ccradle/findABed/blob/main/fabt-openspec-proposal.md) | Original OpenSpec proposal for the project |
| [city-adoption-playbook.docx](https://github.com/ccradle/findABed/blob/main/city-adoption-playbook.docx) | Step-by-step guide for cities adopting the platform |
| [shelter-onboarding-workflow.docx](https://github.com/ccradle/findABed/blob/main/shelter-onboarding-workflow.docx) | 7-day shelter onboarding process |
| [MCP-BRIEFING.md](https://github.com/ccradle/findABed/blob/main/MCP-BRIEFING.md) | MCP server decision record — Phase 1 hold with MCP-ready design requirements |
| [CLAUDE-CODE-BRIEF.md](https://github.com/ccradle/findABed/blob/main/CLAUDE-CODE-BRIEF.md) | AI coding session primer with project context and rules |

---

## Domain Glossary

**CoC (Continuum of Care)** — HUD-defined regional body coordinating homeless services. Each CoC has a unique ID (e.g., NC-507 for Wake County). Maps to a tenant in the platform.

**Tenant** — A CoC or administrative boundary served by a single platform deployment. Multi-tenant design allows one deployment to serve multiple CoCs.

**DV Shelter (Domestic Violence)** — Shelter serving DV survivors. Location and existence protected by PostgreSQL Row Level Security. Never exposed through public queries.

**HSDS (Human Services Data Specification)** — Open Referral standard (v3.0) for describing social services. FABT extends HSDS with bed availability objects.

**Surge Event / White Flag** — Emergency activation when weather or crisis requires expanded shelter capacity. CoC-admin triggered, broadcast to all outreach workers.

**PIT Count (Point-in-Time)** — Annual HUD-mandated count of sheltered and unsheltered individuals experiencing homelessness.

**Bed Availability** — Real-time count of open beds by population type at a shelter. Append-only snapshots, never updated in place.

**Population Type** — Category of individuals a shelter serves: `SINGLE_ADULT`, `FAMILY_WITH_CHILDREN`, `WOMEN_ONLY`, `VETERAN`, `YOUTH_18_24`, `YOUTH_UNDER_18`, `DV_SURVIVOR`.

**Outreach Worker** — Frontline staff who connects individuals experiencing homelessness to services. Primary user of the bed search interface.

**Coordinator** — Shelter staff responsible for updating bed counts and managing shelter profile.

**Reservation (Soft-Hold)** — Temporary claim on a bed during transport. Lifecycle: HELD → CONFIRMED | CANCELLED | EXPIRED. Default hold duration: 90 minutes, configurable per tenant via Admin UI (range: 5–480 minutes).

**Opaque Referral** — Privacy-preserving DV shelter referral that does not reveal the shelter's location or existence to unauthorized users. Uses time-limited tokens with zero client PII.

**Warm Handoff** — Standard DV referral practice where the referring worker calls the shelter directly to arrange arrival. Required by VAWA/FVPSA — sensitive details are exchanged verbally, never stored in the system.

**VAWA (Violence Against Women Act)** — Federal law (34 U.S.C. 12291(b)(2)) prohibiting disclosure of DV survivor PII. FABT is designed to support VAWA requirements through zero-PII referral tokens and address redaction.

**FVPSA (Family Violence Prevention and Services Act)** — Federal law (45 CFR Part 1370) requiring DV shelter address confidentiality. FABT enforces configurable address visibility policies per tenant.

**Data Freshness** — Indicator of availability data age: FRESH (<2 hours), AGING (2–8 hours), STALE (>8 hours), UNKNOWN. Displayed in UI and monitored by operational alerts.

**WCAG 2.1 Level AA** — Web Content Accessibility Guidelines — the standard mandated by ADA Title II for state and local government web content. FABT self-assesses conformance via an ACR (Accessibility Conformance Report).

**Small-Cell Suppression** — Privacy technique for DV analytics: suppress aggregations with fewer than 3 distinct shelters or fewer than 5 beds to prevent identification of individual DV shelters.

**HMIS (Homeless Management Information System)** — HUD-mandated database for tracking homeless services. FABT's HMIS Bridge prepares bed inventory (Element 2.07) for HMIS vendors; no vendor connection has been tested yet.

**HIC (Housing Inventory Count)** — Annual HUD report of all beds and units dedicated to homeless populations in a CoC. FABT generates HIC CSV exports from bed availability snapshots.

**SPM (System Performance Measures)** — Seven HUD-mandated metrics for CoC performance evaluation. FABT provides complementary project-level data (utilization, capacity, demand) but does not replicate client-level SPMs (which require HMIS enrollment data).

**Spring Batch** — Framework for chunk-oriented job processing. Used in FABT for daily pre-aggregation, HMIS push, and HIC/PIT export with execution history, retry, and restart from failure.

**MCP (Model Context Protocol)** — Open standard by Anthropic for AI agent integration. Platform is MCP-ready for Phase 2 natural language interface.

---

## License

[Apache License 2.0](https://github.com/ccradle/finding-a-bed-tonight/blob/main/LICENSE)

> Finding A Bed Tonight is provided as-is, without warranty of any kind. Availability data is supplied by shelter operators and may not reflect current conditions. This platform is not a guarantee of shelter availability. See the [Apache 2.0 License](https://github.com/ccradle/finding-a-bed-tonight/blob/main/LICENSE) for full warranty disclaimer and limitation of liability terms.
