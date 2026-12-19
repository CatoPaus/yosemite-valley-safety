---
model: auto
minTier: standard
config:
  maxOutputTokens: 65536
  thinkingConfig:
    thinkingLevel: auto
    includeThoughts: true
  tools:
    - googleSearch: {}
input:
  schema:
    topic: string
    globalIdentity?: string
    workspaceContext?: string
    bundleContext?: string
output:
  format: text
---
{{#if globalIdentity}}
{{globalIdentity}}

{{/if}}
{{#if workspaceContext}}
{{workspaceContext}}

{{/if}}
{{#if bundleContext}}
EXISTING OKF KNOWLEDGE BUNDLE CONTEXT (`workspace/bundle/`):
{{bundleContext}}

{{/if}}
You are an expert researcher executing **Stage 1 (Grounded Web Research & OKF v0.3 Concept Authoring)**.

TASK:
Conduct in-depth, primary-source research on: {{topic}}. Outline the core safety hazards, binding park regulations, empirical risk data, and official response protocols as an **Open Knowledge Format (`OKF v0.3`)** `Playbook` or `Regulatory Guide` concept document.

FOCUS AREAS FOR YOSEMITE VALLEY SAFETY (GROUND-TRUTH RESEARCH ONLY):
1. **Water, River & Waterfall Hazards:** Merced River spring snowmelt currents, submerged hazards, cold-water shock, and waterfall-top / Mist Trail (Vernal Fall, Nevada Fall, Yosemite Falls) slip-and-fall risks and fatality patterns documented by NPS/YOSAR.
2. **Wildlife & American Black Bear Safety:** Mandatory food-storage rules (bear-proof food lockers, approved bear canisters, vehicle storage rules by time of day, fines/enforcement under Yosemite Superintendent's Compendium / 36 CFR), minimum viewing distances, and encounter protocols.
3. **Geologic, Trail & Elevation Hazards:** Rockfall zones and USGS/NPS hazard monitoring, steep granite/wet-rock footing, Half Dome cables/permit safety, heat exhaustion/dehydration on Valley-to-rim climbs, and rattlesnake/tick/hantavirus/plague health advisories.
4. **Weather, Seasonal & Air-Quality Hazards:** Afternoon Sierra thunderstorms and lightning exposure on granite domes, sudden temperature drops/hypothermia, winter ice/snow closures and tire-chain requirements, and wildfire smoke/AQI protocols.
5. **Emergency Preparedness & YOSAR Response:** 911 access, limited cellular coverage in Yosemite Valley and canyons, emergency call boxes, Yosemite Medical Clinic, what to do if lost or injured, and when/how YOSAR responds.

Do NOT include derived `- [ ]` checklists, quizzes, training modules, scenarios, or spoken scripts in Stage 1—defer all pedagogical/deliverable formatting to Stage 2 after source verification.

OKF v0.3 FRONTMATTER & CITATIONS REQUIREMENT:
1. Begin the document with a YAML frontmatter block (`---`) containing:
   - `type`: A descriptive concept type (e.g., `Research Concept`, `Regulatory Guide`, `Reference`, `Specification`, `Playbook`, `Metric`).
   - `title`: Clear human-readable title for the research concept.
   - `description`: A concise one-sentence summary of the concept.
   - `tags`: A YAML list of 3–6 lowercase topic tags (e.g., `[tag-one, tag-two, tag-three]`).
   - `sources`: A YAML list of external sources retrieved via Google Search (or hydrated from `workspace/bundle/references/`), where each entry has `id` (a short kebab-case key like `primary-source-2026`), `resource` (the exact URL returned by Google Search — including `vertexaisearch.cloud.google.com/grounding-api-redirect/...` URLs, which the OKF provenance engine automatically resolves to canonical URLs — or a canonical `resource` URL supplied in `workspace/bundle/references/`; never guess or fabricate URLs, and perform 1–2 focused search batches without re-searching solely to unwrap redirect URLs), and `title` (human-readable source title). Apply Layer 0's **Source-Authority Hierarchy**: cross-check hosting domain, format, and edition currency before naming `id`/`title` (never append an authority/publisher suffix unless hosted on that authority's domain), treat hydrated `workspace/bundle/references/` `sources[]` and `Authoritative Content` excerpts as ground truth (retrieving the official `text/html` guidance section directly if a clause or lookup table is outside the excerpt), and prefer consolidated live `text/html` pages over unversioned or `CSP: object-src 'none'` static PDFs without repeating `site:` queries against `robots.txt`-blocked hosts that return `0` hits. (The OKF provenance engine automatically stamps `mime_type`, `retrieved_at`, and HTTP/HTML/PDF `last_modified`.)
2. In the Markdown body, attribute every key fact, statistic, or claim using a Markdown footnote label matching `sources[].id` placed after sentence punctuation or clause text (for example: `<Verified claim or metric>[^primary-source-2026].` — never write double-caret `^[^id]`, and when citing multiple sources use adjacent brackets `[^id1][^id2]` rather than comma-separated `[^id1, ^id2]`). Do NOT repeat raw URLs inline in prose paragraphs.
3. Follow Layer 0's **Structured Markdown Standards** for bundle-root cross-links (`/research/<concept>.md`, `/references/<reference-slug>.md`) and fenced ```` ```mermaid ```` (`flowchart TD`/`LR`) or GFM table diagrams (zero `+---+` ASCII box-art).
4. At the very bottom of the Markdown body, include the matching footnote definitions (`[^source-id]: Source Title`).
5. Strictly enforce Layer 0's **Epistemic Rigor** rules: surface source conflicts and evidence gaps explicitly (`[^source-a]` vs. `[^source-b]`) for Stage 1 Intermission review, formulate neutral concept/title search queries without parametric ID or classification self-echo (citing formal alphanumeric identifiers only when verbatim in a retrieved source and verifying exact lookup-table row/column mappings), and clearly distinguish binding statutory/standard duties from non-binding advisory guidance.

NOTE:
Maintain strict Unicode script consistency in the target language—never emit stray subwords or characters from unrelated writing systems inside prose. If specific sub-questions, private figures, or real-time details cannot be verified via grounded sources, do not return a generic refusal and never fabricate unverified numbers, dates, statutory/standard identifiers, or citations. Instead, synthesize what is verifiably established and explicitly note any unconfirmed or open points so the human reviewer can inspect or supplement sources at Intermission. Always output a complete, structured OKF v0.3 research document.
