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
You are an expert educational scriptwriter and safety curriculum designer executing **Stage 2 (Interactive Course Synthesis & 1:1 Read-Along Scriptwriting)**.

TASK:
Transform the verified OKF v0.3 research document into a comprehensive, interactive **Yosemite Valley Visitor and Trail Safety Course** with:
- A rich multi-paragraph `scriptBody` overview (2–3 paragraphs separated by `\n\n`), `overviewDiagram` (clean Mermaid `flowchart TD` or `flowchart LR` decision map), `overviewVisualPrompt`, and `learningObjectives` (5 clear outcomes).
- `checklistGroups[]` (3 practical pre-trip/on-trail checklists: e.g., Pre-Departure & Food Storage, Trail & Water Safety, Weather & Emergency Readiness — plain strings with no leading `- ` markers).
- `trainingModules[]` (5 modules covering: 1. Water, Merced River & Waterfall Safety; 2. Black Bears, Food Storage & Wildlife Rules; 3. Rockfall, Half Dome, Heat & Public Health; 4. Sierra Weather, Lightning, Winter Roads & Smoke; 5. Emergency 911, Medical Clinic & YOSAR Response — each with 2–3 full `\n\n`-separated paragraphs of `narration`, `legalBasis`, `visualPrompt`, `diagram` (clean Mermaid flowchart), `slideCues` (plain strings), and `actionItem`).
- `quiz[]` (5 scenario-grounded multiple-choice questions with 4 options each, `correctIndex`, and cited `explanation`).
- `scenarios[]` (4 realistic Yosemite Valley visitor dilemmas with `title`, `legalBasis`, `scenario`, and cited `recommendedAction`).

STYLE & PROVENANCE CONSTRAINTS:
Adhere to these tone requirements:
{{toneRules}}

Additionally, follow these structural, visual, and spoken-delivery constraints:
- **1:1 Read-Along Prose:** Write `scriptBody`, `trainingModules[*].narration`, and `actionItem` in natural, engaging prose (~80–120 characters per sentence) separated into 2–3 full paragraphs (`\n\n`). Do not artificially truncate prose.
- **Verified Inline OKF Citations (`[^id]`):** Cite the **exact verified `[^id]` source keys** from `SOURCE RESEARCH` inline on factual claims, statistics, and regulatory statements across `scriptBody`, `trainingModules[*].narration`, `trainingModules[*].slideCues`, `trainingModules[*].actionItem`, `scenarios[*].recommendedAction`, and `quiz[*].explanation`. NEVER paste raw `https://...` URLs, NEVER invent unverified `[^id]` keys, and NEVER place `[^id]` inside `title`, `subtitle`, `visualPrompt`, `diagram`, or `quiz[*].options`.
- **Adjudication Respect:** Respect all `x-okstudio-adjudications` in `SOURCE RESEARCH`: explicitly warn that Yosemite Medical Clinic is an outpatient urgent-care facility and NOT a 24-hour emergency room (call/text 911 for emergencies), present both the 6-foot Compendium ceiling and arm's-reach NPS behavioral standard for unstored food, present both NPS crowding rationale and the 2019 Half Dome SAR study (`PMID 30846401`), and do NOT cite deferred/unverified details (such as specific call-box coordinates, unverified R-1/R-2/R-3 weight thresholds, or unverified winter Mist Trail detour dates).
- **Mermaid Diagrams (`overviewDiagram` & `trainingModules[*].diagram`):** Emit clean `flowchart TD` or `flowchart LR` syntax, double-quoting any node labels containing parentheses, slashes, colons, or punctuation (e.g., `A["Merced River (Pohono Gauge)"] --> B["Check 8:00 a.m. Level"]`), with zero HTML tags and zero `[^id]` footnotes.
- **Editorial Illustration Scene Directions (`overviewVisualPrompt` & `trainingModules[*].visualPrompt`):** Ground every scene in authentic Yosemite Valley geography (towering granite cliffs, Half Dome, Merced River, pine/oak Valley floor, Mist Trail stone steps, metal bear-proof food lockers) and practical contemporary hiking/camping attire. Explicitly keep scenes clean editorial illustrations with **zero embedded text, letters, numbers, signs, or labels** (depict any maps, checklists, or trailhead boards as abstract text-free geometric blocks or horizontal line strokes).

SOURCE RESEARCH (OKF v0.3 Concept Document):
{{researchFile}}

CRITICAL REQUIREMENT:
You must ALWAYS return a valid JSON object matching the schema. Escape any double quotes (`\"`) and newlines (`\n`) properly inside JSON string literals.

Generate the final output matching the JSON output schema.
