---
name: prompt-optimizer
description: Optimize, structure, and enhance raw text prompts so outputs remain consistent, predictable, and high quality across any AI model (LLM text, coding, image generation, video generation, or audio). Use when the user asks to optimize, enhance, sharpen, standardize, rewrite, or debug a prompt, mentions "prompt enhancer", "prompt optimizer", "consistent results across AI models", "improve my prompt", or wants reliable prompt templates that work on Gemini, Claude, GPT, Midjourney, Flux, Sora, Veo, or local open models.
---

# prompt-optimizer

Transform vague, underspecified, or model-dependent prompts into structured, model-agnostic specifications that produce consistent, high-quality results regardless of which AI model executes them.

## When to Use

- The user gives a rough idea or short prompt and asks to optimize, enhance, or rewrite it.
- The user wants consistent output format, style, or quality across different AI models.
- The user asks for a reusable prompt template for text, code, image, video, or sprite/asset generation.
- The user reports that an existing prompt gives inconsistent, generic, or off-target results on another model.

## Core Principles

1. **Be explicit, not implicit.** Never rely on a specific model's default habits or buzzwords ("masterpiece", "best quality", "act smart"). Replace vague adjectives with observable, verifiable criteria.
2. **Separate intent from constraints.** State the goal first, then lock hard rules, exclusions, and output format so weaker and stronger models alike prioritize them cleanly.
3. **Anchor terminology and style.** Define exact nouns, measurements, aspect ratios, lighting, palette, or tone so different models converge on the same mental model.
4. **Minimize model-specific syntax.** Avoid proprietary flags (`--ar`, `--v`, hidden tags) in the universal prompt body; put optional model adapters in a short appendix only if the user asks.
5. **Preserve user language.** Keep the enhanced prompt in the language requested by the user (or match the user's input language by default). For image/video models that perform best with English descriptors, offer a concise English version alongside if helpful.

## Workflow

1. **Classify the target task.** Identify whether the prompt is for:
   - Text / Reasoning / Writing
   - Code / Technical Execution
   - Image / Sprite / Design Generation
   - Video / Animation / Audio Generation

2. **Diagnose missing anchors.** Check which of these essentials are missing or ambiguous:
   - **Goal & Role:** exact outcome and domain perspective
   - **Subject & Context:** concrete details, audience, or input variables
   - **Constraints & Exclusions:** length, scope, what to avoid, factual boundaries
   - **Style / Quality Bar:** verifiable attributes (clarity, lighting, composition, code standards)
   - **Output Format:** exact structure (JSON schema, bullets, aspect ratio, duration, code block)

3. **Rewrite using the universal template below** (omit irrelevant slots so the prompt stays tight and high-signal).

4. **Run a cross-model consistency check.** Verify:
   - Would two different models reading this prompt produce the same structure and hit the same acceptance criteria?
   - Are there any contradictory rules or leftover filler words?
   - Is every negative constraint stated clearly and positively anchored when possible?
   - Can a human grade the output as pass/fail from the prompt alone?

5. **Deliver the result cleanly.**
   - Present **one ready-to-copy Enhanced Prompt** inside a clean code block.
   - Add a brief 3-4 bullet summary of **what was strengthened** (only key upgrades, no fluff).
   - If helpful, include **one short Consistency Lock** note (e.g., variable placeholders like `[TOPIC]`, `[AUDIENCE]` or recommended parameters like temperature/aspect ratio).

## Universal Templates

### A. Text, Analysis & Writing

```text
ROLE: [Specific expert role and perspective]
TASK: [Concrete deliverable and primary objective]
CONTEXT: [Audience, background facts, and input: {{INPUT}}]
REQUIREMENTS:
- [Specific content requirement 1]
- [Specific content requirement 2]
- [Tone and style defined by concrete traits, e.g. concise, active voice, no jargon]
CONSTRAINTS:
- Length: [exact word/sentence/section range]
- Do not: [hallucinate unverified facts / repeat points / add filler intros]
OUTPUT FORMAT:
[Exact headings, bullet structure, table columns, or JSON schema]
QUALITY CHECK:
Before finalizing, confirm every requirement above is satisfied and remove filler.
```

### B. Code & Technical Tasks

```text
OBJECTIVE: [Exact feature, fix, or refactor]
ENVIRONMENT: [Language, version, framework, key constraints]
INPUT / EXISTING BEHAVIOR: {{CODE_OR_SPEC}}
REQUIREMENTS:
- [Exact input/output contract]
- [Edge cases to handle]
- [Error handling and security constraints]
CONSTRAINTS:
- Keep changes minimal and avoid breaking existing interfaces.
- Do not add external dependencies unless explicitly required.
OUTPUT FORMAT:
1. Complete runnable code block(s)
2. Brief explanation of key design choices
3. Minimal verification command or test case
```

### C. Image, Art & Sprite Generation

```text
SUBJECT: [Exact character/object, pose, expression, key clothing/features]
ACTION / COMPOSITION: [Framing, camera angle, distance, focal point]
STYLE & MEDIUM: [Specific visual style, line weight, texture, shading method]
COLOR & LIGHTING: [Concrete palette, key light direction, mood, contrast]
BACKGROUND: [Exact setting or solid transparent/chroma background]
TECHNICAL SPEC: [Aspect ratio, grid layout if sprite sheet, readability at target size]
EXCLUDE: [Unwanted artifacts: extra limbs, blurred outlines, text watermarks, cropped edges]
```

### D. Video & Animation Generation

```text
SCENE & SUBJECT: [Exact subjects, appearance, and starting state]
TIMELINE / BEATS:
- [0-Xs]: [Opening shot, camera angle, motion]
- [X-Ys]: [Key action, transition, visual effect]
- [Y-Zs]: [Climax / payoff / ending hold]
CAMERA & MOTION: [Lens feel, movement type, speed, shake/impact cues]
STYLE & LIGHTING: [Consistent visual style, palette, atmosphere]
AUDIO / SFX: [Mood, ambient bed, impact sound cues synchronized to beats]
FORMAT & EXCLUSIONS: [Duration, aspect ratio, frame feel, what to avoid]
```

## Gotchas

- **Do not bloat prompts.** Longer is not better. Every line must either narrow ambiguity or raise the output floor.
- **Avoid double negatives or contradictory style tags.** For example, do not combine "ultra-minimalist flat vector" with "hyper-detailed photorealistic textures."
- **Do not invent facts.** When optimizing a prompt that references user data, keep placeholders like `{{DATA}}` instead of fabricating numbers.
- **Skip meta-commentary inside the prompt.** Keep the copy-paste block clean so it works identically whether pasted into a system prompt, user message, or API call.
