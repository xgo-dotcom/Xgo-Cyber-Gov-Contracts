© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

# Xgo Cyber Security Government Smart Contracts Suite

A suite of **10 original Solidity smart contracts** for government cyber
security — incident reporting, threat intelligence, vulnerability
disclosure, security audits, access control, compliance, breach
notification, certifications, supply chain security and incident response.

> **Status: unaudited / educational only. Testnet first. No mainnet deployment.**
> **Defensive / protective only.** No offensive hacking, no weapons, no
> targeting, no surveillance of people, no exploit code. No real funds are
> held or moved. No personal data is stored on-chain — only hashes, opaque
> reference IDs and addresses. No live threat feeds, no real network
> monitoring — records are hashes and references to off-chain material.

## Contracts

| # | Contract | File | Purpose |
|---|----------|------|---------|
| 01 | `XgoCyberIncident` | `contracts/01_XgoCyberIncident.sol` | Cyber incident reporting and response log |
| 02 | `XgoCyberThreatIntel` | `contracts/02_XgoCyberThreatIntel.sol` | Threat intelligence records: indicator hashes, severity, source, expiry |
| 03 | `XgoCyberVuln` | `contracts/03_XgoCyberVuln.sol` | Vulnerability disclosure: responsible disclosure, triage, fix, closure |
| 04 | `XgoCyberAudit` | `contracts/04_XgoCyberAudit.sol` | Security audit log: audits, findings, remediation, auditor |
| 05 | `XgoCyberAccess` | `contracts/05_XgoCyberAccess.sol` | Access control registry: roles and permissions for government systems |
| 06 | `XgoCyberCompliance` | `contracts/06_XgoCyberCompliance.sol` | Compliance: standards, checks, evidence hashes, pass/fail, deadlines |
| 07 | `XgoCyberBreach` | `contracts/07_XgoCyberBreach.sol` | Breach notification records: scope hash, notification dates, remediation |
| 08 | `XgoCyberCert` | `contracts/08_XgoCyberCert.sol` | Security certifications: issuer, scope, expiry, revocation |
| 09 | `XgoCyberSupplyChain` | `contracts/09_XgoCyberSupplyChain.sol` | Supply chain security: vendors, component hashes, risk, approval |
| 10 | `XgoCyberResponse` | `contracts/10_XgoCyberResponse.sol` | Incident response: playbooks, team assignments, actions, after-action review |

See [`INDEX.md`](INDEX.md) for a per-contract function and event index, and
[`dictionary/INDEX.md`](dictionary/INDEX.md) for plain-English entries.

## Design principles

- **Original contracts only** — written from scratch for this suite, no copied
  code, no external dependencies (ownership and pausing are implemented inline
  in each contract).
- **Solidity `^0.8.20`**, compile-checked clean with **solc 0.8.26** (10/10 pass,
  0 errors, 0 warnings).
- **NatSpec** on every contract and on every public/external function.
- **Events for every state change** — every mutation emits an event so all
  activity is publicly auditable.
- **Access control** — each contract has an owner plus a role holder (responder,
  analyst, coordinator, auditor, admin, officer, issuer, assessor, commander)
  with explicit modifiers.
- **Pausable** — every contract exposes `pause()` / `unpause()`; pausing halts
  new state-changing activity while leaving reads open.
- **No real personal data on-chain** — names, addresses, ID numbers and
  document contents are never stored. Only hashes, opaque reference IDs and
  wallet addresses appear on-chain.
- **No real funds, no deployment** — contracts are `payable`-free; there is no
  `receive`/`fallback` that accepts value, and no deployment script is included.

## How the suite fits together

1. **Threat Intel (02)** records indicator hashes; **Vuln (03)** records
   vulnerabilities through responsible disclosure and fix.
2. When something happens, **Incident (01)** is reported, a **Response (10)**
   playbook is activated and actions are assigned and completed.
3. **Access (05)** controls who may act on a government system;
   **Compliance (06)** checks the system against a standard with evidence
   hashes; **Audit (04)** records audits, findings and remediation.
4. If data is exposed, **Breach (07)** records the scope hash, notification
   date and remediation.
5. **Cert (08)** records security certifications and their expiry/revocation;
   **SupplyChain (09)** records vendor components, risk and approval.

## Compile

Requires solc **0.8.26**. A static binary is kept at `.bin/solc` (official
ethereum/solidity v0.8.26 release).

```bash
# compile one contract
./.bin/solc --bin --optimize -o /tmp/cyber-out contracts/01_XgoCyberIncident.sol

# compile all contracts
for f in contracts/*.sol; do ./.bin/solc --bin --optimize -o /tmp/cyber-out "$f"; done
```

See [`COMPILE-REPORT.md`](COMPILE-REPORT.md) for the per-contract results.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.

## 🎬 Promo video

[Watch the 5-second Xgo promo for this package](promo.mp4)


## Package picture

Xgo Cyber Gov Contracts uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `the package picture pack`. Image: AI-generated realistic picture — not a photograph. Honest limits: Status: unaudited / educational only.
