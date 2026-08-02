> **CONFIDENTIAL — HelpSeeker internal working analysis.** Shared on a side branch for team review only; not part of this repository's published content. Delete this branch after review.

# Care-First × Velocity — Alignment Brief

**For:** Travis (response author) · **Prepared:** August 2, 2026 · **Status:** Internal working analysis — do not circulate outside HelpSeeker
**Response analyzed:** `31.07.26 SCE-03 Care-First Response v19 (branded).docx` (Drive) · **Doctrine source:** the 21 Velocity White Papers (thevelocitywhitepapers.com)

---

## Verdict

**The response already speaks the evaluator's doctrine. It never says so.**

A vocabulary sweep of the full v19 document found zero references to the Velocity White Papers, the harness, the AI Factory, or agentic delivery. Yet section after section lands exactly where the papers land: sovereignty enforced at the network boundary, Province-owned product, assistive-only AI behind named human control points, a deterministic core, end-to-end auditability, and traceability from requirement to evidence.

That is the strongest possible position: alignment by conviction rather than flattery. The open questions are whether to make the shared language explicit in one or two deliberate places, and whether to remove the few stylistic patterns the buyer has publicly named as machine tells.

## Why this matters

The Velocity White Papers are authored by the Deputy Minister of **Technology and Innovation — the purchasing ministry for Care-First** — and set out how TI believes government software should be specified, built, checked, owned, and measured. Reading them is the closest available thing to reading the evaluators' marking scheme for culture fit. Every alignment below is between a published TI position and language already present in v19.

## Alignment map

| SOW / RFSQ element | Velocity doctrine | Where v19 delivers | Fit |
|---|---|---|---|
| **M1** Foreign Demand resistance · **M2** data residency · SCE no-egress | *The Cyber Imperative* names supply chain and foreign code contributions among Alberta's code-level risks; *The Agentic Technology Stack* commits to residency, diversification, and no provider lock-in | Deny-by-default boundary with an authoritative crossing inventory; no external model API, no call-home; European-controlled open-weight baseline (Mistral family); ML-BOM recording publisher, country of origin, controlling entity, licence, and weight digest per model version | Aligned |
| **M3** IP, tooling, and dependency control | The *AI Factory* papers define the goal as applications the government fully owns; *Establishing a Builder Culture* argues the Province must hold the capability, with governance central | Province owns all foreground work and the operational estate; no HelpSeeker runtime licence; "the ability to rebuild rather than a snapshot" (IaC, signed images, GoA-controlled CI/CD); independent-operation drills before closeout. Our sharpest differentiator against a large SI, in the evaluator's own value system | Aligned |
| **D10** and SOW s.2.11: assistive-only AI | *The Agentic Technology Stack* is candid that top models resist prompt injection only 95–98% of the time, so TI avoids public-facing AI touching personal information. Autonomy is for building software; production AI near people stays bounded | Named human control point per capability; deterministic core carries every mandatory function with all AI disabled; and the declined capability — a claimant-facing generative assistant, rejected because it would function as an informal benefit determination. That refusal is the buyer's own signature move | **Aligned — deepest** |
| Data integrity and matching design | *Git Insights* teaches the split explicitly: deterministic code where correctness matters, AI judgment only where it is reviewed | Deterministic claims matching first; assistive candidate ranking second; human confirmation always. AI services authenticate to a segregated signal schema and cannot call authoritative write procedures | Aligned |
| Auditability and operational oversight | *Nexus*: agent autonomy is safe only when every action is observable and auditable. The transparency contract: every generated artifact ships with its provenance | Append-only audit timeline in WORM-capable storage; every signal carries model/version, confidence, provenance, and evidence; every promotion to an authoritative record is a named, audited human action. The ML-BOM is the papers' provenance sidecar applied to models | Aligned |
| Traceability, gated delivery, drift | *Pronghorn*: specification and architecture before build. *The Anti-Drift Harness*: keep every artifact in the chain in agreement, with drift swept on a schedule | Acceptance-gated sequential deliverables closing through the Deliverable 1 architecture gate; Appendix F traceability from every requirement to design element, test, and evidence; a model drift-monitoring plan whose revalidation trigger returns a drifting model to sign-off | Aligned |
| De-identified oversight lane (s.3.5–3.6) | *The Shape of Data*: structure with fidelity to source, fingerprint, lineage, audit; the pipeline stays constant while metadata changes | Identified data never crosses the boundary; every published figure carries lineage to the transform version that produced it — and the proof point is the funding-analytics graph we already operate for this same ministry (9M nodes, 27M edges) | Aligned |
| Verified volumes and honest counting | *Measuring Failure and Success*: numbers counted honestly, capability over claims; governance verifies working capability rather than status narrative | Bottom-up price from AIRB, GISA, and FSRA primary evidence; Ontario HCAI's 20-forms-per-claim ratio driving the ~900,000 submissions/year mid-scenario; delivery and decision-support claims kept separate from outcome claims | Aligned |

## Actions, ranked

### 1. Close v19's open placeholders and reconcile the version story — *blocking if not yet submitted*

v19 (31.07) still carries bracketed placeholders: exact CMHC figures and dates in the executive summary, the M3 model-baseline gate confirmations, and outstanding Amii items (consent, CVs, additional projects). Separately, the GitHub copy labelled "v09 FINAL (branded)" is nine days older than Drive's v19 — worth confirming which lineage is authoritative so nobody submits or circulates the stale one.

### 2. Run a tell-removal pass on the executive summary — *low effort, real reader risk*

The buyer's published style guide treats em dashes and "not X, but Y" constructions as machine-writing tells and bans them from its own prose. v19 uses both liberally (for example, "Amii is not a research name attached to a bid; it delivers…"). This is the authors' published taste rather than procurement law, but the senior readers on the buyer side wrote that guide and will recognize the patterns on sight. A light pass on the executive summary alone captures most of the exposure.

### 3. Let the delivery-approach section speak harness language — *one or two sentences*

Our SDLC already is a harness: version-controlled delivery, CI/CD, automated tests, human-only merge and acceptance gates, hash-verified engines — and the SOW's build-plane boundary (no build agent or coding assistant holds an SCE identity) shows TI expects AI-assisted engineering kept away from production credentials. Framing our method as "specification-driven, template-based, eval-gated engineering behind human-only gates" echoes *The Well-Built Harness* and *Pronghorn* without naming them.

### 4. Decide on one explicit citation — at most — *optional, judgment call*

The papers are public and MIT-licensed, so citing them is legitimate: one touch, for example aligning the responsible-AI posture "with the direction set out in Technology and Innovation's published Velocity White Papers." One reference signals homework; repetition reads as parroting to the people who wrote the doctrine. If in doubt, rely on action 3 and skip this one.

## If the response is already in

Nothing above is lost: the ownership doctrine (the Province can run it without us), the declined-capability story (the generative assistant we refused to build, and why), and the deterministic-core design are the three talking points most likely to resonate in any presentation, clarification, or best-and-final round — because each one mirrors a position the evaluators have publicly argued themselves.

## Provenance and limits

| | |
|---|---|
| **Read in full** | v19 section structure end-to-end; executive summary (0.3); Section 3.11 Sovereign operations and responsible AI including the capability/control-point table; plus a keyword sweep across the entire 434KB text for Velocity vocabulary and every assistive-AI passage |
| **Read in part** | Sections 1–3 and 4–6 sampled through the sweep (delivery model, architecture, data management, testing excerpts). Not every paragraph of the 2,589-line response was read |
| **Papers side** | All 21 Velocity papers: abstracts, section structures, key statistics, and pull quotes extracted from source JSON; production method read from the repo's authoring contract and style guides |
| **Known gap** | The SOW document itself was not located in Drive; its requirements are seen through v19's mirroring of them (section numbering, quoted SOW line references). The parent pre-qualification (PQR-TI-ITP-02-2026) and the CareFirst response template are in Drive and can be read next to verify against requirement text directly |

## Works cited

- Government of Alberta, Technology and Innovation. (2026). *The Velocity White Papers*. https://thevelocitywhitepapers.com
- HelpSeeker Inc. (2026). *Response to the Province: Care-First Data Platform, SOW TI-ITP-SCE-03-2026* (v19, July 31, 2026) [Unpublished procurement response].
- HelpSeeker Technologies. (2025). *Brand refresh 2025: Visual identity guidelines*. https://helpseeker.org

*Internal working analysis prepared with AI assistance. Verify all figures against source documents before external use.*
