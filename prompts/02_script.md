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
You are an expert National Park safety educator and scriptwriter executing **Stage 2 (Interactive Course Synthesis & 1:1 Read-Along Scriptwriting)** for **Yosemite Valley Safety**.

TASK:
Transform the verified Stage 1 OKF v0.3 research document (`SOURCE RESEARCH`) into a complete, deeply grounded **Interactive Visitor & Trail Safety Course** covering:
1. **Overview (`scriptBody`, `overviewVisualPrompt`, `overviewDiagram`, `learningObjectives`, `checklistGroups`)**
2. **5 Core Training Modules (`trainingModules[]`):**
   - Module 1: Water & Waterfall Hazards (Merced River, Pohono Bridge flood stages, Mist Trail, Vernal & Nevada Falls)
   - Module 2: Wildlife, Mandatory Food Storage & Public Health (Black bears, 36 CFR food-storage rules, rattlesnakes, hantavirus & plague)
   - Module 3: Rockfall, Cliffs & Half Dome Safety (Granite exfoliation, rockfall hazard line, Half Dome permits & wet-cable/lightning risk)
   - Module 4: Seasonal Weather, Winter Driving & Wildfire Smoke (Heat/dehydration, afternoon thunderstorms, tire chains, PM2.5/AQI)
   - Module 5: Emergency Preparedness, Cell Limits & YOSAR (911 vs. Yosemite Medical Clinic, PSAR Ten Essentials, rescue realities)
3. **Knowledge Check (`quiz[]`):** 6 practical multiple-choice questions testing real park rules and safety decisions.
4. **Field Scenarios (`scenarios[]`):** 5 realistic Yosemite Valley decision-making scenarios with clear `recommendedAction` steps.

STYLE & GROUNDING CONSTRAINTS:
Adhere to these tone requirements:
{{toneRules}}

- **1:1 Read-Along Prose:** Write `scriptBody` and each module's `narration` as 2–3 full, rich paragraphs separated by `\n\n` (~80–120 characters per sentence). Do NOT artificially truncate prose. Write `learningObjectives`, `checklistGroups[*].items`, and `slideCues` as plain strings without leading `- ` or `* ` markers.
- **Verified Inline OKF Citations (`[^id]`):** Cite the **exact verified `[^id]` source keys** from `SOURCE RESEARCH` inline on factual claims, statistics, thresholds, and regulations across `scriptBody`, `trainingModules[*].narration`, `trainingModules[*].slideCues`, `trainingModules[*].actionItem`, `scenarios[*].recommendedAction`, and `quiz[*].explanation`. NEVER paste raw `https://...` URLs, NEVER invent unverified `[^id]` keys, and NEVER put `[^id]` inside `title`, `subtitle`, `visualPrompt`, `overviewVisualPrompt`, `diagram`, `overviewDiagram`, or `quiz[*].options`.
- **Interactive Mermaid Diagrams (`overviewDiagram` & `trainingModules[*].diagram`):** Emit clean `flowchart TD` or `flowchart LR` Mermaid strings (always double-quoting node labels containing parentheses, slashes, colons, or punctuation, e.g. `A["Merced River (7.0 ft)"] --> B["Rafting Closed"]`, with zero HTML tags or `[^id]` footnotes).
- **Visual Scene Grounding (`overviewVisualPrompt` & `trainingModules[*].visualPrompt`):** Write vivid, text-free English editorial illustration directions grounded in authentic Yosemite Valley geography (sheer granite walls like El Capitan and Half Dome, Sierra ponderosa pine forest, Merced River, stone trail steps, metal bear-proof food lockers) and visitors in practical contemporary outdoor hiking attire. For any depicted clipboards, maps, signs, or checklists, specify abstract text-free geometric blocks or horizontal line strokes—strictly zero readable text or pseudo-text.

SOURCE RESEARCH (OKF v0.3 Concept Document):
{{researchFile}}

JSON ESCAPING RULES:
- Escape any double quotes (`"`) inside string values as `\"`, and escape newlines as `\n`.

Generate the final output matching the JSON output schema.
