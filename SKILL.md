---
name: prompt-to-figma
description: |
  Turn any design brief into a polished HTML prototype and push it directly
  into Figma via the Figma MCP. Covers discovery → HTML generation →
  critique → Figma handoff in one end-to-end workflow.
triggers:
  - "design to figma"
  - "prompt to figma"
  - "generate and push to figma"
  - "create figma design from prompt"
  - "push design to figma"
  - "send to figma"
od:
  kind: scenario
  taskKind: new-generation
  mode: prototype
  scenario: operation
---

# Prompt to Figma

Turn a plain-language design brief into a production-quality HTML prototype
and push the result directly into Figma using the Figma MCP server. The
workflow runs four stages automatically: **discovery → generate → critique →
figma-push**.

## When to use this plugin

- The user wants to design something from a text prompt and see it in Figma.
- The user has an existing Figma file and wants to push a new screen or
  variant into it.
- The user wants to prototype quickly in HTML (Open Design's native surface)
  and round-trip to Figma for further polish.

## Inputs

| Name | Required | Notes |
|------|----------|-------|
| `brief` | yes | Plain-language design brief: what to design, audience, tone |
| `figmaFileUrl` | no | `https://figma.com/file/…` — push into this existing file; if omitted a new file is created |
| `platform` | no | `web` (default) \| `mobile-ios` \| `mobile-android` \| `desktop` |

## Workflow

### Stage 1 — Discovery

Emit a `<question-form id="discovery">` that asks:
- `brief` — what to design (text, required unless already given in the prompt)
- `platform` — web / mobile-iOS / mobile-Android / desktop (radio, default web)
- `figmaFileUrl` — optional Figma destination URL (text)
- `brand` — pick a direction / have a brand spec / match a reference (radio)

Skip any question the user already answered in their opening prompt.

### Stage 2 — HTML Generation

After discovery answers arrive:

1. **TodoWrite** the full plan (discovery → design system → layout plan →
   build → checklist → critique → figma-push).
2. Bind the design-system tokens for the chosen direction or active design
   system to `:root`.
3. State the visual system aloud in one sentence before writing markup.
4. Write `index.html` to the project root — a complete, self-contained
   prototype that represents the brief faithfully.
5. For multi-screen briefs, write each screen to `screens/<name>.html`
   and compose them in `index.html` using the shared `/frames/` device
   wrappers.

HTML quality rules (apply all):
- No placeholder copy — every word specific to this brief.
- No emoji icon rows, no purple gradients, no beige AI-canvas backgrounds
  unless the brand explicitly requires them.
- Real interactive JS for any action verb in the brief (tabs, modals,
  filters, form validation, copy actions).
- Platform-appropriate layout — mobile screens must be redesigned for
  small viewports, not shrunk from desktop.

### Stage 3 — Critique

After `index.html` is written, run the five-dimension critique:

1. **Philosophy** — does the visual posture match the brief?
2. **Hierarchy** — one obvious focal point per screen?
3. **Execution** — typography, spacing, contrast correct?
4. **Specificity** — every value real and brief-specific?
5. **Restraint** — one accent, one decisive flourish?

Any dimension < 3/5 must be fixed before proceeding to Figma push.

### Stage 4 — Figma Push

**MANDATORY**: invoke the `figma:figma-use` skill BEFORE calling any
`use_figma` MCP tool. That skill documents the exact tool-call sequence
and GenUI surface required to authenticate.

Then execute the Figma push:

1. Call `mcp__figma-pat__whoami` to confirm the MCP connection is live.
   If it fails, report the error and stop; do NOT invent a fake push.
2. If `figmaFileUrl` was provided:
   - Call `mcp__figma-pat__get_design_context` with the file URL to read
     the existing file's structure.
   - Call `mcp__figma-pat__use_figma` to add the generated screen(s)
     as new frames in the appropriate page.
3. If no `figmaFileUrl` was provided:
   - Call `mcp__figma-pat__generate_figma_design` with the HTML artifact
     source and the brief as context to create a new Figma file.
4. Report the resulting Figma file URL to the user.

After the push completes, update the `ArtifactManifest.exportTargets[]`
with `surface: "figma"` and the returned file URL.

## Anti-patterns

- **Never fabricate a Figma URL** — if `whoami` fails or push errors, report
  the real error and ask the user to check their Figma MCP connection.
- **Never push without critique** — stage 3 must pass before stage 4 runs.
- **Never combine all screens into one long HTML page** when the brief asks
  for multiple distinct screens — use separate screen files + an index
  launcher.
- **Never expose designer controls** (viewport toggles, platform selectors,
  theme knobs) inside the product artifact.

## Output shape

```
project-cwd/
├── index.html            ← canonical entry point (or launcher)
├── screens/              ← one file per distinct screen (when multi-screen)
│   └── <screen>.html
└── figma-push.json       ← { fileUrl, nodeId, pushedAt } written after push
```

## Convergence

The workflow completes when:
- `index.html` exists and passes the checklist + critique, AND
- `figma-push.json` exists with a valid non-empty `fileUrl`.
