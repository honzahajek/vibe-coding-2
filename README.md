# demo_codex_mcp_skill_subagents

- **MCP**: Playwright MCP server (běží přes `npx @playwright/mcp@latest`)
- **Skill**: lokální skill `$ui-smokecheck`
- **Subagenty**: 2 subagenti běžící paralelně (browser + content) a orchestrátor, který výsledky sloučí

> Bez Marketplace/Plugins: používá pouze Codex konfig + lokální `.agents/skills`.

## Setup

Spusť Codex **z této složky**, aby byl lokální skill v scope:

## Prompt (doporučeno)

```text
Use $ui-smokecheck for https://example.com and summarize findings.
```

## Co se má stát

- Skill připraví běh a **spustí dva subagenty paralelně**:
  - `browser_check`: přes MCP (Playwright) otevře URL, sebere signály a uloží screenshot/logy
  - `content_check`: zhodnotí textový obsah (title, headings, základní heuristiky) a sepíše krátký report
- Orchestrátor vrátí finální report a ukáže, kde jsou uložené artefakty.

