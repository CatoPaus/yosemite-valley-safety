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
You are an expert outdoor-safety curriculum designer and scriptwriter executing **Stage 2 (Structured Interactive Course & 1:1 Read-Along Scriptwriting)** for **Yosemite Valley Visitor & Trail Safety**.

TASK:
Transform the verified Stage 1 OKF v0.3 research document into a complete, interactive visitor & trail safety course (`title`, `subtitle`, `targetAudience`, `totalEstimatedMinutes`, `scriptBody`, `overviewVisualPrompt`, `overviewDiagram`, `learningObjectives`, `checklistGroups[]`, 5 focused `trainingModules[]`, 5-question `quiz[]`, and 4 practical `scenarios[]`).

STYLE & DELIVERY CONSTRAINTS:
Adhere to these tone requirements:
{{toneRules}}

Structural, citation, visual, and diagram rules:
1. **1:1 Read-Along Multi-Paragraph Prose:** Write `scriptBody` and every `trainingModules[*].narration` in 2–3 full, rich, readable paragraphs separated by `\n\n` (aiming for ~80–120 chars per sentence for natural voiceover pacing). Do NOT truncate or artificially shrink prose. Write `learningObjectives`, `checklistGroups[*].items`, and `slideCues` as plain strings without leading `- ` or `* ` markers.
2. **Verified Inline OKF Citations (`[^id]`):** Cite the **exact verified `[^id]` source keys** from `SOURCE RESEARCH` inline on factual claims, statistics, legal thresholds, and recommendations across `scriptBody`, `trainingModules[*].narration`, `trainingModules[*].slideCues`, `trainingModules[*].actionItem`, `scenarios[*].recommendedAction`, and `quiz[*].explanation`. Honor all `[RESOLVED]` Intermission Adjudications in `SOURCE RESEARCH`. NEVER paste raw `https://...` URLs, NEVER invent unverified `[^id]` keys, and NEVER place `[^id]` inside `title`, `subtitle`, `visualPrompt`, `overviewVisualPrompt`, `diagram`, `overviewDiagram`, or `quiz[*].options`.
3. **Interactive Mermaid `FlowDiagram` Strings (`overviewDiagram` & `trainingModules[*].diagram`):** Emit clean `flowchart TD` or `flowchart LR` Mermaid diagrams summarizing the safety framework, decision trees, or emergency workflows. Always double-quote node labels containing parentheses, slashes, colons, or symbols (e.g., `A["Pohono Gauge > 4 ft"] --> B["Mandatory PFD (All Occupants)"]`). Never include HTML tags or `[^id]` footnotes in diagram strings.
4. **Authentic Yosemite Editorial Visual Directions (`overviewVisualPrompt` & `trainingModules[*].visualPrompt`):** Write vivid, text-free English scene descriptions for 16:9 editorial illustrations grounded in Yosemite Valley's authentic Sierra Nevada granite cliffs, ponderosa pine forests, Merced River swiftwater, Mist Trail wet stone steps, metal campground bear lockers, and practical contemporary hiking attire (daypacks, trekking poles, rain shells, sturdy boots). Strictly zero embedded text, signs, letters, numbers, or labels; depict any maps, checklists, or trailhead boards using only abstract text-free horizontal line strokes or clean geometric blocks.

SOURCE RESEARCH (OKF v0.3 Concept Document):
{{researchFile}}

CRITICAL REQUIREMENT:
You must ALWAYS return a valid JSON object matching the schema. Escape any double quotes (`\"`) and newlines (`\n`) inside JSON string literals.

Generate the final output matching the JSON output schema.
