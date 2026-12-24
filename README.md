# Yosemite Valley Visitor & Backcountry Safety Studio (`en-US`)

> ### 🌐 Live Interactive Deployment
> - **🚀 Interactive A2UI v1.0 Studio (Visuals + Audio + Quizzes + 48 KB PDF Verifier):** [https://catopaus.github.io/yosemite-valley-safety/](https://catopaus.github.io/yosemite-valley-safety/)
> - **🕸️ OKF v0.3 Compounding Provenance Graph:** [https://catopaus.github.io/yosemite-valley-safety/viz.html](https://catopaus.github.io/yosemite-valley-safety/viz.html)
> - **📦 Portable OKF v0.3 Bundle (Any AI Agent / Crawler):** [`llms.txt`](https://catopaus.github.io/yosemite-valley-safety/llms.txt) · [`bundle/CONTEXT.md`](https://catopaus.github.io/yosemite-valley-safety/bundle/CONTEXT.md) · [`bundle/index.md`](https://catopaus.github.io/yosemite-valley-safety/bundle/index.md)
> - **🧬 Portfolio & Architecture Overview:** [`CatoPaus/open-knowledge-studio`](https://github.com/CatoPaus/open-knowledge-studio) (`ICM` · `OKF v0.3` · `A2UI v1.0`)

Autonomous **OKF v0.3 + A2UI v1.0** federal regulations & wilderness safety studio for **Yosemite National Park** covering **`36 CFR` & Superintendent's Compendium mandates**, Merced River swiftwater thresholds, granite rockfall awareness, black bear food-storage law (`36 CFR § 2.10`), Half Dome cable-route permits & lightning safety, seasonal tire chains, and YOSAR emergency response.

---

## Contents of This Portable Showcase Bundle

This repository contains **only open-standard, vendor-neutral output artifacts** (zero runtime dependencies, zero proprietary viewer lock-in):

| Path | Standard | Purpose |
| :--- | :--- | :--- |
| `workspace/bundle/a2ui.html` | **A2UI v1.0** | Self-contained offline interactive Studio (16:9 visuals, locked studio narration, architecture diagrams, checklists, quizzes & inline 48 KB PDF source verifier) |
| `workspace/bundle/viz.html` | **OKF v0.3** | Interactive Cytoscape.js knowledge & citation provenance graph |
| `workspace/bundle/llms.txt` | **llmstxt.org** | Crawler- & LLM-ready index for zero-lock-in ingestion by any AI agent or IDE |
| `workspace/bundle/CONTEXT.md` | **ICM + OKF v0.3** | Progressive-disclosure routing table & consumer provenance rules for downstream AI agents |
| `workspace/bundle/index.md` | **OKF v0.3** | Canonical Knowledge Bundle concept & primary-registry reference catalog |
| `workspace/bundle/research/` & `references/` | **OKF v0.3** | Human-reviewed concept synthesis & SHA-256-stamped primary-registry reference records |
| `SPEC.md` | **OKF v0.3** | Vendored Open Knowledge Format v0.3 specification |

---

## Epistemic Chain of Custody — Five "Zero Silent Invention" Gates

1. **Pre-Synthesis Primary-Registry & Open-Data Hydration:** Statutory archives, legal-entity hierarchies, sectoral REST/OpenAPI feeds, cadastral parcels, and LiDAR elevation endpoints are queried directly, verified against OpenAPI schemas, and stamped with normalized `SHA-256` digests.
2. **Algorithmic Provenance, Liveness & Supersession Auditing:** Every claim binds to a live `HTTP 2xx` source audited for publisher provenance, link rot, `last_modified` metadata, and historical-archive supersession.
3. **Explicit Conflict Quarantine & Human Sign-Off (`human-reviewed`):** Discrepancies between primary sources and unpublished local items are quarantined for explicit human adjudication rather than averaged or guessed.
4. **Cross-Modal Schema, Visual & Prosody Locks:** Downstream synthesis runs inside a web-sealed schema bound strictly to verified sources; visuals pass multimodal embedded-text QA; and numbers, dates, and statutory sections compile deterministically for verbatim 1:1 read-along narration.
5. **Cryptographic Drift & Staleness Tracking (`stale_after` + `SHA-256`):** Machine-readable freshness boundaries and content digests detect upstream regulatory changes at zero LLM token cost.

See the full architecture overview and live showcase portfolio at [`CatoPaus/open-knowledge-studio`](https://github.com/CatoPaus/open-knowledge-studio).
