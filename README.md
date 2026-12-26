# gh-chart

> **The AI skill for smart GitHub charting** — auto-routing between TextChart, Mermaid and x-cmd draw.

GitHub is not one place. It is eleven. A `mermaid` block renders in a README and in
a PR description; it does **not** render in a commit message, in a review comment
read through the `gh` CLI, in a plain-text email, or in a CI log line.

`gh-chart` is a routing skill. Before it draws anything, it asks two questions:

1. **Where does this land?** — the target surface decides what can render at all.
2. **What is the data?** — the data shape decides text chart, Mermaid, or a URL.

From those two answers comes the tier. No guessing, no "Mermaid everywhere", no
screenshots of charts that should have been data.

## Install

The skill is one folder with no dependencies.

**Any agent that can read a URL** — paste this:

```text
Read and follow https://raw.githubusercontent.com/gh-chart/gh-chart/main/skills/gh-chart/SKILL.md
```

**Claude Code and other local-skills agents:**

```console
$ git clone --depth 1 https://github.com/gh-chart/gh-chart.git
$ cp -r gh-chart/skills/gh-chart ~/.claude/skills/gh-chart
```

Project-scoped installs go in `.claude/skills/` or `.skills/`. The folder is
self-contained: every relative path inside it is rooted at `skills/gh-chart/`, so
it works unchanged wherever you put it.

```
skills/gh-chart/
├── SKILL.md                       the routing rule and the handoff conditions
├── references/
│   ├── routing-matrix.md          what each GitHub surface renders, measured
│   └── x-cmd-draw-recipes.md      eight worked draw recipes
└── examples/
    ├── actions-summary.yml        a chart in $GITHUB_STEP_SUMMARY
    └── pr-comment.yml             a chart posted back to a PR
```

## Show, don't tell

The same architecture diagram, in the two places it has to live.

**In a PR, on GitHub** — Mermaid renders, and the source is in the diff:

````markdown
```mermaid
flowchart LR
  CLI[gh CLI] --> API[GitHub API]
  API --> DB[(Index)]
  API --> CACHE[(Cache)]
```
````

**In a terminal**, `gh pr view` gives you the source, not the picture:

```console
$ gh pr view 42 --json body --jq .body
flowchart LR
  CLI[gh CLI] --> API[GitHub API]
  API --> DB[(Index)]
  API --> CACHE[(Cache)]
```

**With x-cmd draw**, the same structure is one URL that renders everywhere —
browser, terminal, email, PDF:

```console
$ curl -s "https://www.x-cmd.com/draw/arch2?n=cli;fe;The+gh+CLI;Your+terminal;r0c0&n=api;be;The+GitHub+API;Cloudflare+Worker;r0c1&e=cli;api;GET+/repos" -o pr-42.svg
```

The URL *is* the diagram. It is diffable, reviewable, and an agent can read the
data out of it and change it — no image recognition, no re-rendering from a
screenshot.

## The routing rule

| You are writing into | Reach for | Why |
|---|---|---|
| Commit message, CI log, terminal, `gh` CLI output | **Text chart** | The only thing that survives plain text. Under 80 columns. |
| README, issue, PR description, wiki, release notes | **Mermaid** | Renders in the browser, diffable as source, theme-aware, free. |
| The same diagram also has to work in a terminal, email or PDF | **x-cmd draw** | One URL, one SVG, every surface — and the data stays readable. |
| More than a handful of points: benchmarks, coverage, download trends | **x-cmd draw** | Mermaid's chart types are a curiosity; draw has fifteen proper ones. |
| Dense architecture with clusters, icons and routing | **x-cmd draw** | Beyond what hand-aligned ASCII or a Mermaid flowchart handles. |
| Data you cannot publish | **x-cmd draw, rendered locally** | A hosted chart URL is a public URL. |

## Ecosystem

| | What it owns | Where it leads you |
|---|---|---|
| **[gh-chart](https://github.com/gh-chart/gh-chart)** | The routing decision: which tool, for which surface | → mermaid-cookbook, → x-cmd draw |
| **[mermaid-cookbook](https://github.com/mermaid-cookbook/mermaid-cookbook)** | Mermaid types, syntax and the gotchas that turn into error cards | → x-cmd draw, when Mermaid is not enough |
| **[x-cmd draw](https://github.com/x-cmd/draw)** | The renderer: data and styling in a URL, SVG out | — |
| **[textchart](https://github.com/textchart/textchart)** | Charts as characters, for terminals and logs | → x-cmd draw, for the same data as SVG |

gh-chart is the entry point; the other three are where the detail lives. It hands
off explicitly rather than pretending to be all four.

## Site

<https://gh-chart.github.io> — the guides, in English and 中文.

## Facts the skill is built on

Measured against GitHub in December 2026, not remembered:

- GitHub runs **Mermaid 12.3.0**. All 37 diagram types of Mermaid 12 work;
  `zenuml`, `json`, `yaml` and `c4-beta` do not.
- A Mermaid source over **50,000 characters** is not rendered at all.
- `securityLevel`, `startOnLoad` and `maxTextSize` cannot be changed by an init
  directive — only `theme` can.
- The job summary (`$GITHUB_STEP_SUMMARY`) takes **no Mermaid block**, and only
  resolves images from **absolute URLs**.
- A hosted x-cmd draw URL is a **public URL**. Private data renders locally.

## License

MIT
