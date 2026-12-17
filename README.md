<p align="center"><img src="assets/matrix-banner.gif" width="100%" alt="matrix rain" /></p>

<h1 align="center">mr-hrydarie</h1>

<p align="center">
  <b>Security Researcher — Smart Contract, Web Application &amp; Open Source Security</b>
</p>

<p align="center">
  I find vulnerabilities in production systems, prove them with working exploits,<br/>
  and quantify the impact before I report. No scanner noise. No theoretical findings.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/EVM%20%2F%20Solidity-smart%20contract%20auditing-1f6feb?style=flat-square" alt="EVM / Solidity" />
  <img src="https://img.shields.io/badge/Solana%20%2F%20Anchor-program%20security-1f6feb?style=flat-square" alt="Solana / Anchor" />
  <img src="https://img.shields.io/badge/Soroban%20%2F%20Rust-Stellar%20contracts-1f6feb?style=flat-square" alt="Soroban / Rust" />
  <img src="https://img.shields.io/badge/API%20%26%20Web-application%20security-1f6feb?style=flat-square" alt="API and Web" />
  <img src="https://img.shields.io/badge/C%20%2F%20C%2B%2B-memory%20safety%20patching-1f6feb?style=flat-square" alt="C / C++ memory safety" />
</p>

<p align="center"><img src="assets/terminal.svg" width="100%" alt="terminal session" /></p>

---

### About

Independent bug bounty hunter working directly with project teams and public programmes. My reports are built to survive triage: a root-cause trace to the exact code path, a self-contained proof of concept that reproduces the issue end to end, and a loss figure derived from the programme's own severity rubric.

My method is surface-first. I map the complete attack surface before testing anything, then work the *interactions* between features, roles, and backend processes — the states a system reaches when individually safe components combine. An HTTP 200 is not proof an operation succeeded, and an error message is not proof a system is safe; I verify state changes, side effects, and downstream consequences.

### Expertise

- **Smart contract security** — EVM/Solidity, Solana/Anchor, Soroban (Stellar), Cosmos SDK (Go), Move
- **Accounting & invariant breaks** — share-price and oracle manipulation, solvency drift, cap/rate-limit accounting flaws, reward and fee miscalculation
- **Authorization & trust boundaries** — missing or mis-scoped access control, IDOR, API-key and agent-key scope excess, session and signature replay
- **Web & API security** — cross-account data exposure, unauthenticated read layers, webhook and payment-flow trust, business-logic abuse
- **Open-source security patching** — C/C++ memory safety in widely deployed libraries (DNS resolvers, data parsers, media codecs); fixes validated by fuzzing and merged upstream through Google's Patch Rewards Program

### Public record

- **c-ares (Google Patch Rewards Program, Tier 1) — upstream contributor, 4 patches merged December 2026:** [PR #1489](https://github.com/c-ares/c-ares/pull/1489) — FD_SETSIZE overflow in `ares_fds()` (memory safety); [PR #1506](https://github.com/c-ares/c-ares/pull/1506) — deferred connection errors delivered instead of dropped, without touching recycled fds; [PR #1507](https://github.com/c-ares/c-ares/pull/1507) — hosts-file change detection fix; [PR #1515](https://github.com/c-ares/c-ares/pull/1515) — O(1) addrinfo append with a tracked tail
- **OpenEXR (Google Patch Rewards Program, Tier 2) — upstream contributor:** [PR #2945](https://github.com/AcademySoftwareFoundation/openexr/pull/2945) — reject negative sizes in `scratch_seq_skip`, merged December 2026; [PR #2946](https://github.com/AcademySoftwareFoundation/openexr/pull/2946) — tile-count accumulation widened to 64-bit, approved and awaiting merge
- Security patches under maintainer review at libjxl, nsjail, libgit2, jansson, zstd and TF-PSA-Crypto
- **Open-source security contributions — 45+ GitHub Security Advisories filed through private vulnerability reporting** across widely used open-source projects (Osmosis, Abelian/pqabelian, DCP-AI, Zama, Nosana, Priors, Recoup), each with a working proof of concept and maintainer-reproducible steps. Index and methodology: [oss-security-research](https://github.com/mr-hrydarie/oss-security-research)
- **Osmosis (Cosmos SDK) — [GHSA-8xph-f2w2-wp39](https://github.com/osmosis-labs/osmosis/security/advisories/GHSA-8xph-f2w2-wp39) validated by the maintainers, December 2026:** incentives per-lock reward receiver issue, accepted as a valid finding and the fix merged for the next network upgrade
- **Priors (Robinhood Chain) — 5 of 5 filed reports validated by the vendor, bounties paid in USDG:**
  - [GHSA-6qf8-mhpm-jqf6](https://github.com/priors-agents/priors/security/advisories/GHSA-6qf8-mhpm-jqf6) — AutoRepay plan misdirection — Medium, paid
  - [GHSA-pr4v-mc2c-995x](https://github.com/priors-agents/priors/security/advisories/GHSA-pr4v-mc2c-995x) — x402 double-signing on retry, @priors/agentkit — Medium, paid
  - [GHSA-98wp-7ghc-6f3w](https://github.com/priors-agents/priors/security/advisories/GHSA-98wp-7ghc-6f3w) — `line_send` broadcasts without verifying the offer signature, @priors/mcp — Medium, $50 USDG bounty
  - [GHSA-8pvh-wx87-mf7x](https://github.com/priors-agents/priors/security/advisories/GHSA-8pvh-wx87-mf7x) — payment cap read from message body, plugin-elizaos — Low, published; fixed in 0.3.2
  - [GHSA-f65r-wprp-x48q](https://github.com/priors-agents/priors/security/advisories/GHSA-f65r-wprp-x48q) — parser masking bypass in the same payment-cap family — Low
- **Ticko (perpetuals exchange) — report validated and rewarded, November 2026:** price-match bypass (check 13161) — 100 USDT bounty awarded, plus the Ticko Paladin researcher role
- **Blazecoin — 5 reports validated, 2,000 BLZ paid:** credited as Hrydarie in the Core 2.1.2 release notes
- **Recoup — [GHSA-jphp-xggr-5948](https://github.com/thedelph/recoup-contracts/security/advisories/GHSA-jphp-xggr-5948) validated Low:** `depositBonds` custody shortfall, added to the vendor's KNOWN_RISKS.md
- **Platforms:** HackerOne · Bugcrowd · YesWeHack · HackenProof — identity-verified accounts
- **Self-hosted programmes:** direct engagements under each project's own SECURITY.md; reports are private by default and disclosed only in coordination with the vendor

### How I work

1. **Reproduce** — every claim is demonstrated live or on a local fork/validator, never inferred from code reading alone
2. **Quantify** — impact stated in concrete terms: funds at risk, accounts affected, preconditions an attacker actually needs
3. **Report responsibly** — through the programme's own channel, with reproduction steps a maintainer can run in minutes

### Tooling

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Foundry-1C1C1C?style=flat-square" alt="Foundry" />
  <img src="https://img.shields.io/badge/Slither-1C1C1C?style=flat-square" alt="Slither" />
  <img src="https://img.shields.io/badge/Echidna-1C1C1C?style=flat-square" alt="Echidna" />
  <img src="https://img.shields.io/badge/Anchor-1C1C1C?style=flat-square" alt="Anchor" />
</p>

### Contact

- Security reports & research inquiries: **hrydarie@gmail.com**
- Bug reports for a specific project go through that project's programme channel first

<p align="center"><i>Prove it. Quantify it. Then report it.</i></p>
