<div align="center">

<img src="assets/banner-v2.svg" alt="Kuashal — bug bounty hunter, web and API security researcher, SHIKARI builder" width="100%"/>

<img src="assets/typing-v2.svg" alt="Hunting IDOR BOLA XSS SSRF SQLi SSTI and building SHIKARI evidence-first security CLI" width="92%"/>

[![SHIKARI](https://img.shields.io/badge/featured-SHIKARI-0b1026?style=for-the-badge&logo=github&logoColor=22d3ee)](https://github.com/kuh4ff/shikari)
[![npm](https://img.shields.io/npm/v/shikari-cli?style=for-the-badge&logo=npm&label=shikari-cli&color=cb3837)](https://www.npmjs.com/package/shikari-cli)
[![Authorised only](https://img.shields.io/badge/testing-authorised--only-065f46?style=for-the-badge)](https://github.com/kuh4ff/shikari)

</div>

## `$ whoami`

I am a **bug bounty hunter and web/API security researcher**. I test
authorised targets manually, endpoint by endpoint, chase the **root cause**,
and write reports a triager can replay without guessing — proof first, no
inflated severity, no false positives dressed up as findings.

```text
focus      Web & API security · AppSec · responsible disclosure
method     recon → per-endpoint manipulation → benign control → clean PoC
rule       own accounts / in-scope targets only · confirmed ≠ candidate
building   SHIKARI — terminal-first, evidence-first security testing CLI
```

## Verified results

<img src="assets/stats-v2.svg" alt="Com Olho rank 55, Google Bug Hunters rank 2639, HackerOne Ascendant, SHIKARI 121 hunters and 152 tool catalog" width="100%"/>

- **Com Olho Rank #55** (99.7 percentile) · **Google Bug Hunters #2639**
- **HackerOne Ascendant** tier with valid findings

*Only verified numbers live here. Pending, duplicate and unproven work is never
counted as a win.*

## Featured project — SHIKARI

<div align="center">

### 🏹 [SHIKARI](https://github.com/kuh4ff/shikari) — the hunter's evidence ledger

**121 built-in hunters · 152-tool catalog · approval-gated exploitation ·
report bundles that separate confirmed findings from candidates**

```bash
npm i -g shikari-cli
shikari
```

</div>

SHIKARI is my open-source CLI/TUI for authorised bug bounty and AppSec work:
recon and endpoint discovery, per-tool flows, consent-based tool installs with
SHA-256 verification, hard scope guards, and a final report that accounts for
**every** tool — ran, blocked, skipped with a reason, or degraded. If it did
not prove it, it does not claim it.

## Featured project — NEXUS Scanner Pro

<div align="center">

### [NEXUS Scanner Pro](https://github.com/kuh4ff/website-scanner) — web security scanner

**Secret and misconfiguration pattern scanning · DOM XSS / CORS / SSRF /
GraphQL checks · browser-side security analysis**

</div>

NEXUS Scanner Pro is my website security scanner for fast first-pass checks:
exposed-secret patterns, common web misconfigurations and client-side risk
signals, presented as a clean scan report a hunter can triage quickly.
Authorised targets only.

## What I hunt

| Surface | Bug classes I test deeply |
|---|---|
| **Access control** | IDOR / BOLA, broken function-level authorisation, privilege boundaries |
| **Injection** | SQLi, SSTI, command injection — always with a benign control |
| **Client side** | XSS (stored / reflected / DOM), CORS, open redirect chains |
| **Server side** | SSRF, request smuggling signals, file upload, path traversal |
| **API & auth** | GraphQL, JWT, OTP / session binding, race conditions, rate limits |
| **Recon** | Subdomain enumeration, JS bundle mining, parameter discovery |

## Arsenal

`Burp Suite` · `Python` · `SQL (MySQL)` · `Go tooling` · `Linux` ·
`manual web & API testing` · `disclosed-report pattern study`

## How I work

1. **Study first** — disclosed fixed bugs teach the root-cause pattern.
2. **Tailor per endpoint** — one generic script never finds the real bug.
3. **Prove with a control** — a finding needs two signals and a benign
   comparison, or it stays a candidate.
4. **Report clean** — exact steps, real output, honest impact in plain prose.

## Connect

- SHIKARI: https://github.com/kuh4ff/shikari · npm: `shikari-cli`
- NEXUS Scanner Pro: https://github.com/kuh4ff/website-scanner

<div align="center">

*Authorised testing only. Stay in scope, prove it, report it clean.* 🛡️

</div>
