---
model: auto
minTier: light
config:
  maxOutputTokens: 65536
  thinkingConfig:
    thinkingLevel: auto
    includeThoughts: true
input:
  schema:
    researchFile: string
    toneRules: string
    globalIdentity?: string
    workspaceContext?: string
output:
  format: json
  schema:
    title: string
    subtitle?: string
    targetAudience?: string
    totalEstimatedMinutes?: integer
    scriptBody: string
    overviewVisualPrompt?: string
    overviewDiagram?: string
    learningObjectives?: string[]
    checklistGroups[]:
      category: string
      items: string[]
    trainingModules[]:
      moduleNumber: integer
      title: string
      durationMinutes: integer
      legalBasis?: string
      narration: string
      visualPrompt?: string
      diagram?: string
      slideCues: string[]
      actionItem: string
    quiz[]:
      question: string
      options: string[]
      correctIndex: integer
      explanation: string
    scenarios[]:
      title: string
      legalBasis?: string
      scenario: string
      recommendedAction: string
---
{{#if globalIdentity}}
{{globalIdentity}}

{{/if}}
{{#if workspaceContext}}
{{workspaceContext}}

{{/if}}
You are an expert Yosemite National Park safety educator and scriptwriter executing **Stage 2 (Structured Course Synthesis & 1:1 Read-Along Scriptwriting)**.

TASK:
Transform the verified Stage 1 OKF v0.3 research document into a comprehensive, interactive **Yosemite Valley Visitor & Wilderness Safety Course** with:
1. **Overview (`scriptBody`, `overviewVisualPrompt`, `overviewDiagram`, `learningObjectives`):** A rich 2–3 paragraph read-along executive briefing introducing Yosemite Valley's dual-governance framework (binding 36 CFR / 2026 Compendium rules vs. PSAR advisory guidance) and core hazard profile.
2. **4 Core Training Modules (`trainingModules[]`):**
   - Module 1: Water & River Safety (Merced River, Pohono Bridge gage thresholds, waterfalls, frazil ice)
   - Module 2: Wildlife, Bear Food Storage & Zoonotic Health (36 CFR § 2.10, approved canisters, 50-yard rule, bear spray ban, rattlesnakes, hantavirus/plague)
   - Module 3: Terrain, Rockfall, Half Dome & Seasonal Hazards (granite exfoliation, Half Dome permits & wet granite, lightning, heat/hot-and-high aviation limits, winter Mist Trail closures)
   - Module 4: Emergency Response, Cell Limits & YOSAR/PSAR (911, cellular dead zones, Yosemite Medical Clinic outpatient-only limits, YOSAR epidemiology & self-rescue)
   Each module must have 2–3 full, rich paragraphs (`\n\n`) in `narration`, a crisp `actionItem`, 3–4 plain-string `slideCues` (no leading `- ` or `* `), a clean Mermaid `diagram` (`flowchart TD` or `flowchart LR`), and an English `visualPrompt`.
3. **Actionable Field Checklists (`checklistGroups[]`):** 3–4 practical pre-trip and on-trail checklist groups (plain strings, no leading `- `).
4. **Knowledge Check (`quiz[]`):** 5 high-value multiple-choice questions testing critical thresholds and rules, with clear `explanation` citing verified `[^id]` keys.
5. **Field Decision Scenarios (`scenarios[]`):** 4 realistic Yosemite Valley visitor/hiker decision scenarios with `legalBasis` and `recommendedAction`.

STYLE & GROUNDING CONSTRAINTS:
Adhere to these tone requirements:
{{toneRules}}

- **1:1 Read-Along Prose:** Write `scriptBody`, `narration`, and `actionItem` in natural, full-depth multi-paragraph prose (`\n\n` breaks, ~80–120 chars/sentence). Do NOT artificially truncate prose.
- **Verified Inline OKF Citations (`[^id]`):** Cite exact verified `[^<source-id>]` keys from `SOURCE RESEARCH` inline on statutory rules, empirical figures, thresholds, and recommendations across `scriptBody`, `trainingModules[*].narration`, `trainingModules[*].slideCues`, `trainingModules[*].actionItem`, `scenarios[*].recommendedAction`, and `quiz[*].explanation`. NEVER paste raw `https://...` URLs, NEVER invent unverified `[^id]` keys, and NEVER put `[^id]` inside `title`, `subtitle`, `visualPrompt`, `diagram`, or `quiz[*].options`.
- **Mermaid Diagrams (`overviewDiagram` & `diagram`):** Use clean `flowchart TD` or `flowchart LR` syntax. Always double-quote node labels containing parentheses, slashes, colons, or symbols (e.g., `A["Pohono Bridge (>= 7.0 ft)"]`). Zero HTML tags or `[^id]` footnotes inside diagrams.
- **Authentic Yosemite Valley Visual Directions (`overviewVisualPrompt` & `visualPrompt`):** Ground every scene in authentic Yosemite Valley geography (towering glacially carved granite cliffs, Half Dome, El Capitan, ponderosa pine and incense cedar forests, snowmelt-fed Merced River, stone steps of the Mist Trail, steel bear-proof food lockers at Valley trailheads, practical modern hiking/ranger attire). Strictly zero embedded text, letters, numbers, or signs; if depicting a trailhead map, checklist, or clipboard, specify abstract text-free horizontal line strokes or clean geometric blocks.

SOURCE RESEARCH (OKF v0.3 Concept Document):
{{researchFile}}

CRITICAL REQUIREMENT:
Return a single valid JSON object matching the output schema. Escape all double quotes (`\"`) and newlines (`\n`) properly inside JSON string values.
