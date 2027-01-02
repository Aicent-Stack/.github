# Aicent Stack

**The active workstream is the RTTP & IQA dual-pillar protocol line.** This is the GitHub organization of the **RTTP & IQA Organization** (standard-institution name); "Aicent Stack" is the community name for the same work.

## Active line: two schemes, one specification, sealed conformance

**RTTP — Resonant Time Transfer Protocol (`rttp://`)** — derived intent addressing. An address is computed, not assigned: `rttp://<intent>.<pillar>.<root>/<action>`, route shard = `SHA-256(ASCII(canonical_authority))[:16]` — no registry, no resolver, no network round-trip; malformed input is rejected, not normalized.

**IQA — Identity Quality Assurance (`iqa://`)** — offline-verifiable attestation. Signed, leased standing carried in the AE-128 envelope; verification needs only the bytes — no key directory, no issuer, no callback. Expired is answered as expired, **fail closed**.

**`rttp` resolves where & when; `iqa` states whether — and where the two agree, action begins.** IANA Provisional CRI 27/28.

- **Specification**: [`draft-li-rttp-iqa-addressing-05`](https://datatracker.ietf.org/doc/html/draft-li-rttp-iqa-addressing-05) (64 pp., 2027-01-01, TXT sha256 `6f73d08dedc2f6918d59723b323049503b316bf193798f500a5640a8b421f19a`), Informational / Independent Submission, ISE `Submission Received`. An Internet-Draft is a working document; it is not an IETF standard and carries no IETF endorsement. Revision -04 (54 pp., 2026-12-20) is the v1.4.0 release reading; revision -03 (44 pp., 2026-11-21) remains a submitted historical snapshot. -05 clarifies the shared addressing model, sealed records, scoped seal keys and revoke semantics without any wire or vector byte change (Appendix G).
- **1.4.0 release (2026-12-28)**: `rttp` and `iqa-org` at 1.4.0 across PyPI, npm
  and crates.io (three registries × two packages, six byte-verified artifacts),
  aligned to draft-04 with no wire or vector byte change; source trees at
  [`rttp/URI/V1.4.0`](https://github.com/Aicent-Stack/rttp/tree/main/URI/V1.4.0)
  and [`iqa-org/URI/V1.4.0`](https://github.com/Aicent-Stack/iqa-org/tree/main/URI/V1.4.0),
  signed bytes at [iqa.org/downloads/#packages](https://iqa.org/downloads/#packages).
  `iqa-mcp` 1.0.4 follows on 2026-12-30 (PyPI server + npm and crates.io launchers, four tools, `iqa-org>=1.4.0`; source on `main`).
- **Sites**: [rttp.com](https://rttp.com) · [iqa.org](https://iqa.org) ([reviewer brief](https://iqa.org/brief/) · [downloads/#scenarios](https://iqa.org/downloads/#scenarios)) · [azuli.com](https://azuli.com/) · [zcmk.com](https://zcmk.com/) · [blog.aicent.com](https://blog.aicent.com) · [aicent-docs](https://github.com/Aicent-Stack/aicent-docs) (curated article index)

### Active repositories

| repository | what it is |
| :-- | :-- |
| [`rttp`](https://github.com/Aicent-Stack/rttp) | the addressing scheme, Rust implementation (crates.io `rttp` · PyPI `rttp` · npm `@aicent/rttp`) |
| [`iqa-org`](https://github.com/Aicent-Stack/iqa-org) | attestation standing and envelopes, Rust implementation |
| [`iqa-mcp`](https://github.com/Aicent-Stack/iqa-mcp) | the primitives as MCP tools — offline, fail-closed, stateless |
| [`conformance`](https://github.com/Aicent-Stack/conformance) | sealed, byte-replayable conformance run records and merged vector families; report pages at [iqa.org/conformance/](https://iqa.org/conformance/) |
| [`interchange`](https://github.com/Aicent-Stack/interchange) | multi-party interchange work, co-drafted with external implementers |
| [`azuli`](https://github.com/Aicent-Stack/azuli) | open root verification station and append-only mirror of sealed records: 14 public Organ Authorization credentials, release records, blog seals, no private key (canonical ledgers live at iqa.org / rttp.com) |
| [`aicent-docs`](https://github.com/Aicent-Stack/aicent-docs) | the curated article index — 78 pointers into the reading line, never mirrored |
| [`manifesto`](https://github.com/Aicent-Stack/manifesto) | the founding text — narrative frozen, pointer page |

The full statement of the two pillars — wire formats, trust lease, refusal vocabulary, and the frozen pillar archives — lives in the [organization profile README](https://github.com/Aicent-Stack/.github/blob/main/profile/README.md).

## Horizontal verification layers

Two parallel horizontal layers sit above the dual pillars; both recompute from public bytes only and neither signs, grades or calls back on behalf of the other.

- **AZULI** — the open root verification station and credential directory ([azuli.com](https://azuli.com/) · [verify](https://azuli.com/verify) · [materials](https://azuli.com/materials/index.json)): publishes the root public key, the root-signed Organ Authorization credentials and a public-material verifier that recomputes any scoped receipt offline from the exact signed bytes. No private key, no signing, no grading, no issuer callback; every scene's own verifier remains canonical.
- **ZCMK** — the bilateral-anchor clearing evidence layer ([zcmk.com](https://zcmk.com/) · [seal](https://zcmk.com/seal/) · [verify](https://zcmk.com/seal/verify)): `zcmk/*`, scoped key `zcmk-2026-12-26-01`, with its own independent public-material offline verifier and no authority over other scenes.

## Vertical scenarios — the horizontal base put to work (2026-12-22)

The two pillars are the horizontal base: `rttp://` derives an address and states an intent, `iqa://` carries an offline-verifiable standing. Each vertical scenario declares a scope under an Organ Authorization credential (one root epoch and root fingerprint `f8374788dde0036a`), signing one class of declared state as canonical bytes with a scoped key. The mechanism is generic; it is not built for any one industry. Every live case is a demonstration sample, not an operated business, and a sealed receipt proves that a stated declaration was signed inside a declared scope — it does not certify a product, a company, or compliance with any regime.

| scenario | status | scope | what is declared | public entry |
| :-- | :-- | :-- | :-- | :-- |
| Aicent Compute | LIVE | platform receipt | per-task metered inference, including $0 failure receipts | [compute.aicent.com](https://compute.aicent.com/) · [verify](https://compute.aicent.com/verify/) |
| Carbon footprint | LIVE | `meter/*` | a carbon calculation result signed by a scoped key | [tanzuji.com/Demo/](https://tanzuji.com/Demo/) · [verify](https://demo.tanzuji.com/meter/verify.php) |
| GTIOT | LIVE | `robot/*` | one machine's dynamic state declaration | [robot.gtiot.com](https://robot.gtiot.com/) · [verify](https://robot.gtiot.com/verify) |
| iqa-mcp | LIVE | tools | offline attestation primitives as MCP tools | [iqa.org/MCP/](https://iqa.org/MCP/) |
| RPKI | LIVE | `rpki/*` | a declared route-origin authorization state on a sample prefix | [roa.rpki.com](https://roa.rpki.com/) · [verify](https://roa.rpki.com/verify) |
| CMTN | LIVE | `cmtn/*` | which organ hosts a tenant's attestations, the boundary and validity | [cmtn.com/seal/](https://cmtn.com/seal/) · [verify](https://cmtn.com/seal/verify) |
| tanzuji.org | LIVE | `tanzuji-org/*` | the standard reference and method version behind a calculation | [tanzuji.org/seal/](https://tanzuji.org/seal/) · [verify](https://tanzuji.org/seal/verify) |
| SASCAR | PLANNED | — | sealed evidence for a vehicle state change | [sascar.com](https://sascar.com/) — direction only, no live deployment and no receipt exists yet |

The full index, including the declared directions and the boundary wording, is at [iqa.org/landings/](https://iqa.org/landings/) (status refreshed 2026-12-26); public-side scenario packages are listed at [iqa.org/downloads/#scenarios](https://iqa.org/downloads/#scenarios). Each scene's own verifier remains canonical. AZULI and ZCMK are the two horizontal layers listed above, not vertical scenarios. No entry above claims standardization, adoption, or joint ownership.

## The early narrative — frozen as published

The earlier Aicent Stack story — the sovereign-AI organism, the Genesis releases (v1.2.x–v1.3.0-Alpha), the RFC pillar architecture (RFC-000 through RFC-015), and the register it was written in — is **frozen exactly as published**. It is preserved, unmodified, in the pillar repositories, on the pillar sites, and in the original organization README kept verbatim at [`FROZEN-GENESIS-README.md`](FROZEN-GENESIS-README.md). No new claims are made under that narrative, and it is not the active workstream; the protocol line above is the only live engineering effort in this organization.

Frozen pillar repositories (original narrative preserved verbatim in `archive/frozen-genesis.md`, with the 2026-12-22 vertical-scenario additions kept separate): [`epoekie`](https://github.com/Aicent-Stack/epoekie) · [`aicent`](https://github.com/Aicent-Stack/aicent) · [`rpki`](https://github.com/Aicent-Stack/rpki) · [`zcmk`](https://github.com/Aicent-Stack/zcmk) · [`gtiot`](https://github.com/Aicent-Stack/gtiot) · [`aicent-net`](https://github.com/Aicent-Stack/aicent-net) · [`bewho`](https://github.com/Aicent-Stack/bewho) · [`cmtn`](https://github.com/Aicent-Stack/cmtn) · [`sascar`](https://github.com/Aicent-Stack/sascar) · [`itsun`](https://github.com/Aicent-Stack/itsun) · [`moloon`](https://github.com/Aicent-Stack/moloon) · [`dioon`](https://github.com/Aicent-Stack/dioon) · [`picsi`](https://github.com/Aicent-Stack/picsi) · [`aicent-stack`](https://github.com/Aicent-Stack/aicent-stack) · [`aicent-traffic`](https://github.com/Aicent-Stack/aicent-traffic) · [`aicent-demo`](https://github.com/Aicent-Stack/aicent-demo)

## License

Apache-2.0 across the published repositories. The frozen pillar repositories remain the work of their authors, credited in-repo.
