# Example: SaaS landing page → Figma

## Trigger prompt

```
Design a landing page for "Relay" — a async video messaging tool for remote teams.
Audience: startup founders and distributed engineering managers.
Push the result to Figma.
```

## Expected workflow

1. **Discovery** — plugin confirms brief is complete, asks for platform
   (web) and Figma destination.
2. **Generate** — produces `index.html`: hero section, feature grid,
   social-proof strip, CTA section, footer. Modern-minimal direction,
   teal accent, system sans.
3. **Critique** — scores ≥ 3/5 on all five dimensions; fixes any gap.
4. **Figma push** — calls `mcp__figma-pat__generate_figma_design` with
   the HTML context; returns a `figma.com/file/…` URL.

## Expected output files

```
index.html            ← standalone HTML prototype
figma-push.json       ← { "fileUrl": "https://figma.com/file/...", "pushedAt": "..." }
```

## Notes

- If a `figmaFileUrl` is provided, the landing page is added as a new
  page inside the existing file rather than creating a new one.
- The Figma MCP connection must be active. If `mcp__figma-pat__whoami`
  fails, the workflow stops at stage 4 and reports the auth error.
