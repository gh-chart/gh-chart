---
name: gh-chart
description: >-
  Draw charts, diagrams and graphs on GitHub — README, issue, PR, PR comment,
  commit message, GitHub Actions summary, Gist, release notes, terminal — and
  route each one to the tool that fits. Use when the user asks for a chart, a
  graph, a plot, a diagram, a benchmark chart, a trend, an architecture diagram
  or a picture in a GitHub surface, or asks "how do I draw X on GitHub".
  Covers github chart, github charting, gh-chart, mermaid diagrams, mermaid
  code blocks, textchart, ASCII art charts, terminal charts, x-cmd draw, URL
  charts, PR comments, READMEs, Actions summaries and CI output.
metadata:
  related: "mermaid-cookbook, x-cmd draw, textchart"
---

# gh-chart — 在 GitHub 上画图

同一个「画图」需求，落在不同位置，答案完全不同。这份技能把每一次请求先路由到
**能渲染它的位置**，再路由到**适合数据的形状**。

**先定位置，再定形状。顺序反了就会返工。**

---

## 第 1 步：目标位置是什么？

先问位置。位置决定了什么能渲染 —— 在错误的位置放正确的图，读者看到的还是源码。

| 目标位置 | 用 | 理由 |
|---|---|---|
| Commit Message、CI 日志、终端、`gh` CLI 输出、纯文本邮件 | **Tier 1 文本图** | 纯文本里唯一活下来的东西。宽度 ≤ 80 列。 |
| README、`docs/`、Wiki、Issue 正文、PR 描述、PR 评论、Discussion、Release Notes | **Tier 2 Mermaid** | 浏览器原生渲染，源码可 diff，主题跟随。 |
| Task Summary（`$GITHUB_STEP_SUMMARY`）、CI 摘要里的图 | **Tier 1 文本图**，或 **Tier 3 draw → PNG** | 摘要里没有 Mermaid 渲染器；图片只认绝对 URL。 |
| 同一张图还要在终端、邮件、PDF 里能用 | **Tier 3 x-cmd draw** | 一个 URL、一份 SVG，所有位置通吃。 |
| 任何「数据要是一张真图」的位置 | **Tier 3 x-cmd draw** | Mermaid 的图表类型太薄。 |

完整的支持矩阵（含每个位置的坑）读 [references/routing-matrix.md](references/routing-matrix.md)。
**那张表是依据，不是猜测** —— 它写的是实测结果。

## 第 2 步：数据长什么样？

位置定了之后，数据的形状选工具。

| 数据 | 用 | 为什么 |
|---|---|---|
| 流程、状态机、时序、库表、类继承 | **Mermaid** | 这是逻辑不是数字。Mermaid 12 的 37 种图型都覆盖了。 |
| 几个数字做一次对比 | **Mermaid** `xychart-beta`，或干脆一张**表格** | 表格常常比图更清楚。别画表能讲清的事。 |
| 十个点以上、多条序列、趋势 | **x-cmd draw** | `line` / `area`；Mermaid 的图表类型撑不住。 |
| Benchmark：速度对体积、覆盖率对包 | **x-cmd draw** | `scatter`，两个度量，第三个维度用气泡大小。 |
| 下载量、Star、Issue 数随时间 | **x-cmd draw** | `line` / `area`，定期重新取数重新生成 URL。 |
| 带分组、图标、交叉连线的系统布局 | **x-cmd draw** | `/draw/arch2` 能处理分组与走线。 |
| 不能公开的数据 | **x-cmd draw 本地渲染** | 托管 URL 是公开 URL。渲染完把 SVG 提交进仓库。 |

---

## Tier 1 —— 文本图（TextChart）

**触发**：Commit Message、CI 日志、终端输出、`gh` CLI 预览、极简状态展示。

**做法**：直接输出等宽对齐的字符图。

规则（这几条决定了它读不读得懂）：

1. **宽度 ≤ 80 列。** 终端按 80 列折行；手机上 Commit Message 不横向滚动。
2. **一字形一格。** `█` 每块一列。绝不用宽度超过一格的字符。
3. **代码块用方块字符（`█ ▉ ▊ ▋ ▌ ▍ ▎ ▏ ░ ▒ ▓`），表格格用 emoji。** Emoji 在多数终端是两格宽。
4. **数字跟着图走。** 条形图没有刻度，确切值和占比写在旁边。
5. **颜色不是唯一编码。** 每套字形配图例；状态既用符号也用深浅。
6. **离散数据不连线。** 散点就是散点。
7. **太小看不见的占比也是占比。** 非零值都要占一格。

形状：横向条形 / 堆叠条 / 迷你趋势线（sparkline）/ 折线 / 点阵 / 热力网格 /
象形图 / 状态矩阵 / 块状甘特 / 子弹图 / 双向条 / 漏斗 / 框线结构图。

```text
bench  crate            time      Δ vs base
────  ────────────────  ────────  ──────────
base  parser               412ms
tweak parser               388ms   -5.8%

▁▂▃▅▆▇█  parser over 8 runs (ms): 380 388 395 401 405 409 412 430
```

已有工具：`textchart`（`cargo install textchart`）把十四种形状从一份 JSON 渲染出来，
同一份文档也能渲染成 SVG，两边不会走样。

## Tier 2 —— Mermaid

**触发**：GitHub 网页端（README、Issue 正文、PR 描述、Wiki、Release Notes、Discussion）
里的逻辑结构图。

**做法**：生成 GitHub 能渲染的 Mermaid 代码块。

硬约束（GitHub 跑的是 Mermaid **12.3.0**，以下都是实测）：

- **源码不超过 50,000 字符。** 超过直接不渲染，只显示 "Maximum text size in diagram exceeded"。
- **只用 Mermaid 12 的 37 种图型。** `zenuml`、`json`、`yaml`、`c4-beta` 是 13 才有的，会报
  "No diagram type detected"。
- **beta 图型用 `-beta` 拼写**：`sankey-beta`、`xychart-beta`、`radar-beta`、`block-beta`、`packet-beta`。
- **`securityLevel`、`startOnLoad`、`maxTextSize` 改不动。** init 指令只能改 `theme`。
- **布局由 ELK 决定，钉不住。** 确切位置重要就自己渲染 SVG 提交。
- **`click` 处理器活不下来。** 只有 `href` 链接有效。

```mermaid
flowchart LR
  CLI[gh CLI] --> API[GitHub API]
  API --> DB[(Index)]
  API --> CACHE[(Cache)]
```

**移交**：图型选不准、语法报错、想要一个确认能渲染的样例 —— 移交
[mermaid-cookbook](https://x-cmd.com/mermaid/gallery)。它有 72 个跑得通的样例和一份
「什么写法会变成错误卡片」的清单。移交时说清楚：Mermaid 难在哪一层（选型还是语法），
以及图要讲清的是什么事。

## Tier 3 —— x-cmd draw

**触发**：

1. **数据与统计**：柱状图、折线图、饼图、Benchmark 对比、覆盖率、下载趋势、Actions 报告。
2. **Mermaid 的盲区**：要在终端 `gh` CLI 预览、邮件通知或不支持 Mermaid 的环境里展示；
   或者要一张可外链的高清 SVG。
3. **一源多端**：同一份数据，CLI 里给开发者看，PR/Issue 里给评审看。
4. **复杂拓扑**：超出手写 ASCII 对齐能力的架构图。

**做法**：把数据和样式写进 URL，GET 它返回 SVG。

```text
https://www.x-cmd.com/draw?type=pie&labels=TS,Py,Go&values=4821,2312,980
```

八个可直接抄的实例（柱状图、折线图、架构图、覆盖率表、Release Notes 图、CI 摘要 PNG、
私密数据本地渲染、短链）读 [references/x-cmd-draw-recipes.md](references/x-cmd-draw-recipes.md)。

**环境里有 x CLI 就直接调，没装就给可运行的命令和降级方案**：

```console
$ npx @x-cmd/draw --type bar --labels Mon,Tue --values 120,180 --out bar.svg
```

**交付形式**：

| 位置 | 写法 |
|---|---|
| README | `[![alt](渲染 URL)](explore URL)` —— 图链到编辑器，读者能悬停看数并改参数 |
| Markdown / 网页 | `![alt](渲染 URL)` |
| 邮件、Slack、PPT、Word | 加 `format=png&scale=2` |
| 重要文档 / 私密数据 | 把渲染好的 SVG 存进仓库，再引用本地文件 |
| 长期固定的分享 | POST 短链 `/draw/c/<hash>`，内容寻址、永久不变（实测时该接口不可用，用前先探；不可用就退回 GET URL） |

**移交**：x-cmd draw 是渲染终点，不再往别处移交。但它不替代 Mermaid —— 逻辑图仍然是
Mermaid 更合适。

---

## 交付前必查

- **真的渲染过。** 能联网就把 URL 取回来，确认返回 200、里面确实有 `<svg>`、
  标签数等于数值数。不能联网就明说「未验证渲染结果」，不要假装看过。
- **图里只有一个口径。** 一张图只回答一个问题；不混用单位。
- **数据是真的。** 保留原始数值、单位、时间范围和来源，不把估算当实测。
- **私密数据不进托管 URL。** 那个 URL 是公开的。本地渲染。
- **数据会变，图要重新生成。** 托管 URL 把数据冻结在渲染那一刻。

## 什么时候该说「这里不该画图」

- 表格能讲清楚的事 —— 表格比图好。
- 三个点的对比 —— 列表比图好。
- 图不会被任何人看到 —— 比如只在本地跑一次的脚本输出。

克制一点。**能不用图就不用图**，是这个技能最容易被忽略的一半。

---

## 参考文件

| 需要 | 读取 |
|---|---|
| 每个 GitHub 位置能渲染什么、坑在哪 | [references/routing-matrix.md](references/routing-matrix.md) |
| x-cmd draw 的八个实例与交付写法 | [references/x-cmd-draw-recipes.md](references/x-cmd-draw-recipes.md) |
| CI 里生成图表的现成 YAML | [examples/actions-summary.yml](examples/actions-summary.yml) |
| 给 PR 回帖一张图的现成 YAML | [examples/pr-comment.yml](examples/pr-comment.yml) |

本技能站点：<https://gh-chart.github.io>
Mermaid 案例库：<https://x-cmd.com/mermaid/gallery>
x-cmd draw 编辑器：<https://www.x-cmd.com/draw/explore>
