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
You are an expert National Park safety educator and scriptwriter executing **Stage 2 (Interactive Visitor Safety Course & Studio Scriptwriting)**.

TASK:
Transform the verified Stage 1 OKF v0.3 research document into an engaging, comprehensive **Yosemite Valley Visitor Safety & Wilderness Preparedness** interactive course with:
- A compelling overview (`title`, `subtitle`, `targetAudience`, `totalEstimatedMinutes`, `scriptBody`, `overviewVisualPrompt`, `overviewDiagram`, `learningObjectives`).
- Practical pre-trip and in-park `checklistGroups[]` (plain strings without leading `- ` or `* ` bullets).
- 5 focused `trainingModules[]` covering: (1) Water & Waterfall Safety, (2) Black Bears, Food Storage & Wildlife Health, (3) Rockfall, Half Dome & Trail Hazards, (4) Weather, Wildfire Smoke & Winter Tire Chains, and (5) Emergency Response, YOSAR & Medical Care.
- 5 practical multiple-choice `quiz[]` questions testing critical visitor decisions.
- 4 realistic `scenarios[]` (e.g., Vernal Fall wet granite, nighttime food in vehicle / bear encounter, Half Dome afternoon thunderstorm, winter R-2 chain control or Valley cell dead zone).

STYLE & CITATION CONSTRAINTS:
Adhere to these tone requirements:
{{toneRules}}

- **1:1 Read-Along Prose:** Write `scriptBody` and each module's `narration` in 2–3 clean paragraphs (`\n\n` breaks) using short, natural sentences (~80–120 characters) suitable for both reading on screen and studio TTS voiceover.
- **Verified Inline OKF Citations (`[^id]`):** Cite the exact verified `[^id]` source keys from `SOURCE RESEARCH` inline on factual claims, statistics, fines, and regulatory duties across `scriptBody`, `trainingModules[*].narration`, `trainingModules[*].slideCues`, `trainingModules[*].actionItem`, `scenarios[*].recommendedAction`, and `quiz[*].explanation`. NEVER paste raw `https://...` URLs, NEVER invent unverified `[^id]` keys, and NEVER place `[^id]` inside `title`, `subtitle`, `visualPrompt`, `diagram`, or `quiz[*].options`.
- **Interactive Mermaid `FlowDiagram`s (`overviewDiagram` & `trainingModules[*].diagram`):** Emit clean `flowchart TD` or `flowchart LR` Mermaid graphs (always double-quoting node labels containing parentheses, slashes, colons, or symbols, e.g. `A["Visitor (Valley Floor)"] --> B["Check 36 CFR Rules"]`, with zero HTML tags or `[^id]` footnotes).
- **Yosemite Valley Editorial Visual Grounding (`overviewVisualPrompt` & `trainingModules[*].visualPrompt`):** Write vivid, text-free English scene directions for 16:9 editorial illustrations anchored in Yosemite Valley's authentic Sierra Nevada granite cliffs, Merced River, pine forests, metal bear lockers, and visitors in practical contemporary outdoor hiking/park attire. Specify zero embedded text, letters, numbers, or signage; depict any depicted checklists, maps, or park notices with abstract text-free horizontal line strokes or clean geometric blocks.

SOURCE RESEARCH (Verified OKF v0.3 Concept Document):
{{researchFile}}

JSON ESCAPING RULES:
- Escape any double quotes inside string values as `\"` and newlines as `\n`.
- Return strictly valid JSON matching the declared `output.schema`.
