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
You are an expert National Park safety educator and scriptwriter executing **Stage 2 (Interactive Course Synthesis & Read-Along Scriptwriting)** for **Yosemite Valley Visitor & Backcountry Safety**.

TASK:
Transform the verified Stage 1 OKF v0.3 research document into a comprehensive, interactive **4-module visitor & backcountry safety course** with:
1. **Course Overview** (`title`, `subtitle`, `targetAudience`, `totalEstimatedMinutes`, `scriptBody`, `overviewVisualPrompt`, `overviewDiagram`, `learningObjectives`):
   - `scriptBody`: 2–3 full, rich readable paragraphs (`\n\n` breaks, ~80–120 chars/sentence) introducing Yosemite Valley's dual regulatory/advisory framework and why preparation prevents the leading causes of park rescues.
   - `overviewDiagram`: Clean `flowchart TD` Mermaid diagram summarizing Yosemite Valley's 4 core safety pillars and emergency escalation (quote node labels containing parentheses/symbols, zero HTML tags or `[^id]` footnotes).
2. **Pre-Trip & Trailhead Checklists** (`checklistGroups[]`): 3–4 practical checklist groups (e.g., Water & Trail Gear, Bear-Safe Food Storage, Winter Driving & Chain Controls, Emergency & Comms Readiness) with plain-string items (no leading `- ` or `* `).
3. **4 Core Training Modules** (`trainingModules[]`):
   - Module 1: **Water, Waterfalls & Mist Trail Safety** (Merced River swiftwater, Pohono Bridge gage cutoffs, Emerald Pool/Silver Apron closures, glacially polished granite).
   - Module 2: **Rockfall, Heat, Winter Chains & Wildfire Smoke** (USGS rockfall hazard patterns, summer heat/hyponatremia & hot-and-high helicopter limits, R-1/R-2/R-3 tire chains, PM2.5 smoke & closures).
   - Module 3: **Black Bears, Food Storage & Zoonotic / Waterborne Health** (36 CFR / Compendium 6-ft legal limit & arm's-reach rule, bear lockers & canisters, active bear hazing, hantavirus/plague, CDC 3-minute rolling boil & filtration).
   - Module 4: **Half Dome Permits, Lightning & YOSAR Emergency Response** (300/day permit cap & lotteries, wet-rock & afternoon thunderstorm retreat, Valley cell dead zones, Call/Text 911 vs. Yosemite Medical Clinic).
   - Each module must include rich 2–3 paragraph `narration` (`\n\n` breaks), `legalBasis`, `slideCues` (plain strings), `actionItem`, a clean `flowchart TD` or `flowchart LR` `diagram`, and an English `visualPrompt`.
4. **Knowledge Check Quiz** (`quiz[]`): 5 realistic multiple-choice questions (`options` without `[^id]`, `correctIndex`, and cited `explanation`).
5. **Field Decision Scenarios** (`scenarios[]`): 3 realistic Yosemite Valley visitor scenarios with `legalBasis`, `scenario`, and cited `recommendedAction`.

STYLE & GROUNDING CONSTRAINTS:
Adhere to these tone requirements:
{{toneRules}}

- **1:1 Read-Along Prose & Verified Inline OKF Citations (`[^id]`):**
  - Cite the **exact verified `[^<source-id>]` keys** from `SOURCE RESEARCH` inline on statutory rules, empirical figures, thresholds, and recommendations across `scriptBody`, `trainingModules[*].narration`, `trainingModules[*].slideCues`, `trainingModules[*].actionItem`, `scenarios[*].recommendedAction`, and `quiz[*].explanation`.
  - Respect all resolved `x-adjudications` in the Stage 1 frontmatter (e.g., CDC 3-minute rolling boil, Caltrans R-2 6,500-lb exemption, active Call/Text 911, both 6-foot Compendium limit and arm's-reach rule, Aug 2023 `<13` PFD rule with conservative wear guidance).
  - **NEVER** paste raw `https://...` URLs, **NEVER** invent unverified `[^id]` keys, and **NEVER** put `[^id]` inside `title`, `subtitle`, `visualPrompt`, `diagram`, or `quiz[*].options`.
- **Yosemite Valley Visual Grounding (`overviewVisualPrompt` & `trainingModules[*].visualPrompt`):**
  - Ground every editorial illustration scene in authentic Yosemite Valley geography (sheer granite cliffs like El Capitan/Half Dome, ponderosa pine & black oak valley floor, Merced River boulders, granite staircases, Sierra Nevada seasonal light) and practical contemporary outdoor hiking/park attire.
  - Strictly text-free scenes: whenever depicting trailhead boards, clipboards, checklists, or permit forms, specify **abstract text-free horizontal line strokes or clean geometric blocks**—zero readable text, letters, numbers, or signage.

SOURCE RESEARCH (OKF v0.3 Concept Document):
{{researchFile}}

CRITICAL REQUIREMENT:
Always return a valid JSON object matching the schema. Escape double quotes as `\"` and newlines as `\n` inside JSON strings.
