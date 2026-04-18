# Supercharging Dev Workflows with OpenCode and AI

Slide deck for the GDG 2026 talk by **Norbel Ambanumben**.

Covers how OpenCode eliminates AI tooling fragmentation — BYOK architecture, model freedom, privacy-first design, and practical workflow patterns.

## Slides

| # | Slide |
|---|-------|
| 1 | Meet Your Presenter |
| 2 | The Fragmentation Problem |
| 3–6 | Enter OpenCode — Where It Runs · Built for Developers · How It Works · Beyond the Basics |
| 7–9 | Any Model. Any Provider. Unlocked (1/2, 2/2) · Local & Offline |
| 10 | OpenCode Zen & GitHub Actions |
| 11–12 | Collaboration — Share Links · Zero Data Retention |
| 13 | Solving "Context Rot" with GSD |
| 14–15 | By the Numbers — Community · Productivity |
| 16–18 | Head-to-Head: Openness · Editor Freedom · Power Features |
| 19–20 | Pricing: OpenCode · The Competition |
| 21–23 | The Cost of Staying Locked In · The Verdict · Get Started Tonight |

## Files

```
unlocked-unified-opencode.md   — Marp source
unlocked-unified-opencode.pdf  — Export for distribution
unlocked-unified-opencode.html — Export for browser presentation
assets/                        — SVG diagrams and illustrations
```

## Editing

The deck is authored in [Marp](https://marp.app/) markdown.

**Preview in VS Code** — install the [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) extension, then open `unlocked-unified-opencode.md`.

**Export to PDF**

```bash
node ~/.nvm/versions/node/v20.20.2/bin/node $(which marp) \
  --pdf --allow-local-files \
  unlocked-unified-opencode.md \
  --output unlocked-unified-opencode.pdf
```

**Export to HTML**

```bash
node ~/.nvm/versions/node/v20.20.2/bin/node $(which marp) \
  --html --allow-local-files \
  unlocked-unified-opencode.md \
  --output unlocked-unified-opencode.html
```
