---
name: "ui-smokecheck"
description: "Use when the user asks to smoke test a URL, open a page and check console errors, or take a screenshot. Uses Playwright MCP and spawns two subagents (browser_check + content_check) in parallel, then synthesizes a final report."
---

# UI Smokecheck

Goal: provide quick, evidence-based confidence that a given URL loads and is broadly healthy.

## Workflow

### 1. Parse target URL

- Extract a single URL from the user's request.
- If none provided, default to `https://example.com` for demo purposes.

### 2. Prepare output folder

Create an `artifacts/ui-smokecheck/<timestamp>/` folder under the current working directory.

Store outputs here:

- `browser_check.md`
- `content_check.md`
- `screenshot.png` (or any Playwright MCP screenshot artifact)
- `console.log` / `network.log` if available

### 3. Spawn two subagents in parallel

Launch in parallel:

- `browser_check` (uses Playwright MCP)
- `content_check` (content heuristics)

Give both agents:

- the URL
- the artifacts output folder path

### 4. Synthesize results

Return a final markdown report with:

- URL tested
- high-signal findings (console errors, failed requests, obvious broken states)
- screenshot path
- links/paths to both subagent reports
- recommendation: `ok` / `needs_attention`

## Output shape

```markdown
## UI Smokecheck Report

- URL: ...
- Status: ok|needs_attention
- Screenshot: artifacts/.../screenshot.png

### Browser signals
- ...

### Content signals
- ...

### Raw reports
- artifacts/.../browser_check.md
- artifacts/.../content_check.md
```

