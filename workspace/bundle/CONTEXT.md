# Yosemite Valley Visitor and Trail Safety Guide — Portable OKF v0.3 + ICM Routing Map (`CONTEXT.md`)

> Primary-source regulatory and empirical safety reference covering water hazards, black bear food-storage law, geologic and trail risks, seasonal weather and smoke protocols, and YOSAR emergency response in Yosemite Valley.

Portable, vendor-neutral **Open Knowledge Format (`OKF v0.3`, `okf_version: "0.3"`)** bundle (1 concept: 1 `human-reviewed`, 0 `machine-confirmed`, 40 cited source entry/entries · License: `Apache-2.0`). Consumable by **any** AI agent, LLM, IDE, or RAG pipeline (Gemini, Claude, ChatGPT, Grok, Cursor, local Gemma/Llama, or deterministic code) with **zero runtime dependencies**.

---

## Consumer Rules (`OKF v0.3` §§5 & 11.2)

1. **Progressive Disclosure:** Start at [`index.md`](index.md) or [`llms.txt`](llms.txt) and load only the concept files needed for the user query.
2. **Current Lifecycle (`status`):** Treat `stable` (or omitted `status`) concepts as current. Treat `draft`, `deprecated` (follow `superseded_by`), and unknown `status` values as non-current.
3. **Current-Only Trust (`trust_tier`):** Compute trust strictly from `verified[]` events where `verified[].at >= generated.at` (`human:<id>` -> `human-reviewed`; `<producer>/<version>` -> `machine-confirmed`; none or older than `generated.at` -> `unverified`).
4. **Freshness & Verbatim Provenance:** Treat `now >= stale_after` (or unparseable `stale_after`) as stale ("re-check upstream"), and preserve inline `[^source-id]` citations bound to `frontmatter.sources[]`.

---

## Concept Routing Table

| Concept | Type | Status | Trust Tier | Freshness | Sources |
| :--- | :--- | :--- | :--- | :--- | ---: |
| [Yosemite Valley Visitor and Trail Safety Guide](research/yosemite-valley-visitor-and-trail-safety-guide.md) | `Regulatory Guide` | `stable` | `human-reviewed` (`human:Cato-Paus-Skrede`) | fresh (until `2027-01-18T12:53:06Z`) | 40 |

---

## Bundle Entrypoints & Surfaces

* [`index.md`](index.md) — Official OKF v0.3 progressive-disclosure directory index (`okf_version: "0.3"`).
* [`llms.txt`](llms.txt) — Standard `llms.txt` machine-readable index for web crawlers and external LLMs.
* [`log.md`](log.md) — Chronological OKF v0.3 bundle audit log (`## YYYY-MM-DD`).
* [`a2ui.html`](a2ui.html) — Self-contained offline A2UI v1.0 interactive Studio surface.
* [`viz.html`](viz.html) — Self-contained offline Cytoscape.js OKF v0.3 provenance graph explorer.
