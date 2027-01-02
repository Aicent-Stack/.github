# Aicent Stack

GitHub organization of the **RTTP & IQA** protocol line — derived intent addressing and offline-verifiable attestation for autonomous agents.

Maintained as the standard-parts line of the **RTTP & IQA Organization** (standard-institution name; "Aicent Stack" is the community name for the same work).

---

## The two pillars

### RTTP — Resonant Time Transfer Protocol (WHERE + WHEN)

RTTP answers *where an agent is reachable* and *until when that answer holds*. An address is not assigned; it is **derived**:

```
rttp://<intent>.<pillar>.<root>/<action>
```

- The route shard is `SHA-256(ASCII(canonical_authority))[:16]` — pure computation over the canonical authority, with no registry, no resolver, no network round-trip. Intent is carried in the address and in the signed claim, not in the authority (I-D -05 §4.4, §7.1).
- Names are hashes; **attestation vouches**. The scheme never asserts who is trustworthy — it makes claims *checkable*.
- Malformed input is **rejected, not normalized**: a case variant is a different string, not a spelling difference. No fallback transport, no `rttps`.
- The wire format is a fixed **128-byte pulse header** (`PulseHeader128`), extension-block backward compatible (I-D -05 §7.1).

### IQA — Identity Quality Assurance (WHETHER)

IQA answers *whether a claim is currently trustworthy*. It carries signed, **leased** state in a fixed-layout envelope:

- **AE-128 envelope**: a 128-byte, fully specified frame — algorithm, lease expiry, shard, attestation, organ, nonce, standing (I-D -05 §7.2, test vector §7.2.1).
- **Standing is a closed set** carried in one octet; verdicts are **organ-relative and do not transfer**.
- **Offline by construction**: a verifier needs only the envelope bytes — no key directory, no issuer, no callback. Expired is answered as expired, **fail closed**.
- Leases make trust *temporal*: freshness is carried in-band in `lease_expiry` and checked against the verifier's own clock; **null is not the same as omission**, and an omitted member is invalid (I-D -05 §6.1, §8.2).
- **Sealed records** separate the two axes: the lease axis asks whether an answer is current at the moment of use, while the evidence axis asks whether an archived record is an authentic, unaltered artifact of an event that occurred. A sealed record's `lease_expiry` records the instant of sealing, never a freshness window, and the live-lease rejection of §7.2 step (2) is not applied to it; an expired lease never falsifies a sealed record while its signing-epoch public material is available (I-D -05 §6.5, §8.2.1).

The two are deliberately separate: derivation is not identity, and a proof of identity is not an authorization. Conflating them is the design error this line exists to prevent.

**`rttp` resolves where & when; `iqa` states whether — and where the two agree, action begins.**

---

## Registry and specification status

| Item | Status |
| :-- | :-- |
| `rttp://` URI scheme | **IANA Provisional CRI 27** |
| `iqa://` URI scheme | **IANA Provisional CRI 28** |
| Combined Internet-Draft | [`draft-li-rttp-iqa-addressing-05`](https://datatracker.ietf.org/doc/html/draft-li-rttp-iqa-addressing-05) — posted 2027-01-01 (64 pp., TXT sha256 `6f73d08dedc2f6918d59723b323049503b316bf193798f500a5640a8b421f19a`), **Informational / Independent Submission**, ISE `Submission Received`; clarifies the shared addressing model (ROUTE_SHARD / IQA_ROUTE, the 16-octet intent_shard as the paired rttp ROUTE_SHARD, opaque 8-hex labels, percent-encoded rejection, default local standing read, scoped-key-serial revoke subject), sealed records, scoped seal keys and refusal conditions, with no wire or vector byte change. Not an IETF standard, not endorsed by the IETF, and not agreed text of any working group. Revision -04 (54 pp., 2026-12-20) is the v1.4.0 release reading |
| Wire formats | `PulseHeader128` (rttp) and the AE-128 attestation envelope (iqa) — specified normatively in I-D -05 §7; layout frozen and vector-tested |
| Trust lease | freshness carried in-band, checked against the verifier's own clock, offline (I-D -05 §6.1; current deployments use 120 seconds) |
| Sealed records | live lease axis and archived evidence axis kept separate; offline verification while signing-epoch public material is available (I-D -05 §6.5, §8.2.1) |
| Scoped seal keys | a root seal authority MAY issue a scoped signing capability bound to a closed-set organ role, a subject class or address prefix, a validity window and a root-epoch serial; root retains the root private key, revocation authority and the closed refusal vocabulary (I-D -05 §8.2.1, §8.2.2) |
| Refusal vocabulary | closed set with grant references (I-D -05 §8.1); fail-closed everywhere, verifiers MUST NOT supply a missing field by assumption |
| Seal envelope | Ed25519, self-certifying (`AID = SHA-256(public key)`), `ts`/`nonce` inside the signature, 120-second freshness — draft spec, feature-gated |

---

## Published artifacts

Three independent implementations — **sharing no code** — agree byte for byte on the same published conformance vector set:

| Ecosystem | Package | Notes |
| :-- | :-- | :-- |
| crates.io | [`rttp`](https://crates.io/crates/rttp) | Rust; 1.4.0, zero dependencies (default build), `#![forbid(unsafe_code)]` |
| PyPI | [`rttp`](https://pypi.org/project/rttp/) | Python reference implementation; 1.4.0, `pip install rttp` |
| npm | [`@aicent/rttp`](https://www.npmjs.com/package/@aicent/rttp) | JavaScript independent implementation; 1.4.0 |
| crates.io | [`iqa-org`](https://crates.io/crates/iqa-org) | Rust; 1.4.0, zero dependencies (default build), `#![forbid(unsafe_code)]` |
| PyPI | [`iqa-org`](https://pypi.org/project/iqa-org/) | Python reference implementation; 1.4.0, `pip install iqa-org` |
| npm | [`@aicent/iqa`](https://www.npmjs.com/package/@aicent/iqa) | JavaScript independent implementation; 1.4.0 |
| crates.io | [`iqa-mcp`](https://crates.io/crates/iqa-mcp) | MCP tools over the IQA primitives; v1.0.3 |

Every package ships the vectors and replays them locally: positive URIs, fail-closed rejections, frame vectors, and the envelope check — all offline, no account, no network. As of the **1.4.0** releases the scheme-text reading and published vector references
are aligned with revision -04 (no wire or vector byte change from 1.3.x), carried forward without byte change into revision -05; the frozen
35-vector package corpus and draft-04 family conformance
(<https://iqa.org/conformance/>) are distinct and complementary. Every 1.4.0 artifact
is byte-verified at [iqa.org/downloads/#packages](https://iqa.org/downloads/#packages),
with source trees archived at `URI/V1.4.0/` in
[`rttp`](https://github.com/Aicent-Stack/rttp/tree/main/URI/V1.4.0) and
[`iqa-org`](https://github.com/Aicent-Stack/iqa-org/tree/main/URI/V1.4.0).
Where an implementation and a specification disagree, **the specification wins**.

### Conformance and sealed records

- [`Aicent-Stack/conformance`](https://github.com/Aicent-Stack/conformance) — runners and **sealed, byte-replayable run reports** for the LFDT [Agent-Authority-Conformance](https://lf-decentralized-trust-labs.github.io/labs/approved/agent-authority-conformance.html) lab: seven candidate families, 160/160 cases agree and 107/107 mutants killed in [`family-runner/run-output.json`](https://github.com/Aicent-Stack/conformance/blob/main/family-runner/run-output.json), with CI green. Six families are merged into the lab mainline ([aicent-grant-ref](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/candidates/aicent-grant-ref), [aicent-lease-boundary](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/candidates/aicent-lease-boundary), [aicent-ae128-fail-closed](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/candidates/aicent-ae128-fail-closed), [aicent-pulse-header](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/candidates/aicent-pulse-header), [aicent-uri-grammar](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/candidates/aicent-uri-grammar), [aicent-route-shard](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/tree/main/candidates/aicent-route-shard)); the seventh, `aicent-scoped-seal-key` anchored to -04 §8.2.1/§8.2.2/§6.5, is an open candidate [PR #303](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/303) under maintainer review. Earlier records include the lease-revocation-axes family (revisions 2 and 3, author-produced records, independently reproduced on 2026-10-29), an independently produced run of the AAE family ([PR #215](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/215)), an independent runner over the ICAM candidate ([PR #218](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/218), merged), and a pipeline replay of an external reading merged into the lab mainline ([PR #234](https://github.com/Agent-Authority-Conformance/aps-conformance-suite/pull/234)) — each record sealed and addressable. Runs are attributed per layer; a merged family is not an end-to-end verification or a family-level verdict, and no candidate is described as admitted, accepted, validated or certified by the lab.
- Sealed records resolve through the public resolvers: `rttp://…` → [rttp.com/open/](https://rttp.com/open/) · `iqa://…` → [iqa.org/open/](https://iqa.org/open/).
- [`Aicent-Stack/azuli`](https://github.com/Aicent-Stack/azuli) — the sealed-records vault: the canonical open verification and credential-directory layer (`azuli.com`), plus an append-only mirror of `ledger/release-attestations.json` and `ledger/blog-seals.json`. Azuli recomputes and publishes credentials; it does not sign, grade or hold root authority. The canonical records live at iqa.org / rttp.com; the vault points at them and never replaces them.
- [`Aicent-Stack/interchange`](https://github.com/Aicent-Stack/interchange) — field mappings and common formats **co-drafted with external implementers**; one folder per collaboration, no party's brand in any name.
- [`Aicent-Stack/iqa-mcp`](https://github.com/Aicent-Stack/iqa-mcp) — IQA attestation primitives as MCP tools: derived intent addressing + AE-128 envelope verification. Offline, fail-closed, stateless.
- [`Aicent-Stack/compute`](https://github.com/Aicent-Stack/compute) — Aicent Compute, the commercial settlement floor implementing the scoped-key and sealed-record semantics of -04 (carried forward and clarified in -05) against real settlement traffic.

### Horizontal layers and live scenarios

Two parallel horizontal layers sit above the dual pillar: **Azuli** (open verification and credential directory) and **ZCMK** (horizontal bilateral-anchor clearing evidence, `zcmk/*`, with its own independent scoped key and public-material offline verifier at `zcmk.com/seal/verify`). Neither signs on behalf of the other.

Vertical LIVE scenarios — GTIOT, RPKI, CMTN, tanzuji.org, tanzuji-org, ZCMK and others — are indexed at [iqa.org/landings/](https://iqa.org/landings/), with their sealed public-side demonstration packages at [iqa.org/downloads/#scenarios](https://iqa.org/downloads/#scenarios). Every scenario uses its own `xxx/*` scoped credential and publishes an offline verification path; no private key, signing-host code or production signing authority is published.

### External citations

Another active individual Internet-Draft, [`draft-marinonimoretto-verification-lease-02`](https://datatracker.ietf.org/doc/html/draft-marinonimoretto-verification-lease-02) (25 December 2026, Informational / Independent), cites `-04` §6.1 and §6.5 with full attribution in its Appendix C and References. It is recorded here as a third-party citation and reading check, not as endorsement, adoption, standardization or joint ownership of either document.

### Sites

**[rttp.com](https://rttp.com)** — RTTP scheme, frame, resolver · **[iqa.org](https://iqa.org)** — IQA envelopes, conformance reports, sealed artifacts, [reviewer brief](https://iqa.org/brief/) · **[azuli.com](https://azuli.com)** — open verification and credential directory · **[zcmk.com](https://zcmk.com)** — horizontal clearing evidence · **[blog.aicent.com](https://blog.aicent.com)** — design notes and readings, bilingual.

**[Aicent-Stack/aicent-docs](https://github.com/Aicent-Stack/aicent-docs)** — the curated index of the reading line: every article filed and pointed, never mirrored.

---

## Scope — what this line is not

| | |
| :-- | :-- |
| No transport | The schemes address and attest; delivering bytes is an operator's job. |
| No confidentiality | Signing is not encryption. |
| No reputation marketplace | Standing is leased state in an envelope, not a score to trade. |
| No registry to trust | Addresses are derived; verification is offline; there is nothing to phone home to. |
| No self-service platform | The official `iqa://` root onboarding and long-term maintenance is the one service line; open specifications and reference artifacts are free to use. |

---

### Live repositories

[`rttp`](https://github.com/Aicent-Stack/rttp) (Rust crate) · [`iqa-org`](https://github.com/Aicent-Stack/iqa-org) (Rust crate) · [`conformance`](https://github.com/Aicent-Stack/conformance) · [`azuli`](https://github.com/Aicent-Stack/azuli) · [`compute`](https://github.com/Aicent-Stack/compute) · [`interchange`](https://github.com/Aicent-Stack/interchange) · [`iqa-mcp`](https://github.com/Aicent-Stack/iqa-mcp) · [`aicent-docs`](https://github.com/Aicent-Stack/aicent-docs) (curated article index) · [`manifesto`](https://github.com/Aicent-Stack/manifesto) (founding text, narrative frozen)

## Frozen archives

The repositories below preserve the earlier (2026-04/05) architecture exploration published under the original Aicent Stack narrative (v1.2.x–v1.3.0) in their root trees. They are **unmaintained as historical designs and kept for provenance**; the protocol mainline above does not depend on them. Each carries a status banner at the top of its README. Where a repository also carries a current LIVE scenario package, that content lives in its own versioned directory (`V1.2.6/...` or `release/`) alongside the preserved root archive — never by rewriting the root files. The live scenario index is [iqa.org/landings/](https://iqa.org/landings/).

| Repository | Layer explored |
| :-- | :-- |
| [`epoekie`](https://github.com/Aicent-Stack/epoekie) | ethics / symbiosis |
| [`aicent`](https://github.com/Aicent-Stack/aicent) | cognitive orchestration |
| [`rpki`](https://github.com/Aicent-Stack/rpki) | attestation / isolation |
| [`zcmk`](https://github.com/Aicent-Stack/zcmk) | settlement |
| [`gtiot`](https://github.com/Aicent-Stack/gtiot) | embodied / edge |
| [`aicent-net`](https://github.com/Aicent-Stack/aicent-net) | network mesh |
| [`bewho`](https://github.com/Aicent-Stack/bewho) | persona / context |
| [`cmtn`](https://github.com/Aicent-Stack/cmtn) | multi-tenant governance |
| [`sascar`](https://github.com/Aicent-Stack/sascar) | mobility coordination |
| [`itsun`](https://github.com/Aicent-Stack/itsun) | energy telemetry |
| [`moloon`](https://github.com/Aicent-Stack/moloon) | state persistence |
| [`dioon`](https://github.com/Aicent-Stack/dioon) | timing / scheduling |
| [`picsi`](https://github.com/Aicent-Stack/picsi) | diagnostics / telemetry |
| [`aicent-stack`](https://github.com/Aicent-Stack/aicent-stack) | root workspace |
| [`aicent-demo`](https://github.com/Aicent-Stack/aicent-demo) | demo scaffolding |
| [`aicent-traffic`](https://github.com/Aicent-Stack/aicent-traffic) | utility |

---

## License

Apache-2.0 across the published repositories.
