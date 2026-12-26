# 支持矩阵 —— GitHub 各位置能画什么

> 2026 年 12 月实测。**这张表是依据，不是记忆** —— 任何一条与实际不符时，
> 改的是这张表，而且要拿一次实测来改。

## 一张表看完

| 位置 | Mermaid 代码块 | `<img>` / Markdown 图片 | Unicode 文本 | 坑 |
|---|---|---|---|---|
| README.md、`docs/` | 能 | 能 | 能 | 相对路径只在默认分支上有效 |
| Wiki 页面 | 能 | 能 | 能 | 与 README 同一个渲染器 |
| Issue 正文 / 评论 | 能 | 能 | 能 | **相对路径不解析**，要绝对 URL |
| PR 描述 | 能 | 能 | 能 | 与 Issue 相同 |
| PR review 评论 | 能 | 能 | 能 | 网页端渲染；`gh` CLI 里显示源码 |
| Discussion 帖子 / 评论 | 能 | 能 | 能 | 与 Issue 同一个渲染器 |
| Release Notes | 能 | 能 | 能 | 就是 Markdown |
| Gist | **不可靠** | 能 | 能 | Gist 没有 Mermaid 渲染器 |
| **Commit Message** | **不能** | 不能 | **能** | 围栏代码块原样显示，就是源码 |
| **Actions 任务摘要** | **不能** | 能，只认绝对 URL | **能** | 相对路径不解析 |
| **Actions 日志行** | **不能** | 不能 | **能** | 等宽字体，80 列是安全宽度 |
| **`gh` CLI 输出** | **不能** | 不能 | **能** | 读到的是文本 |
| 纯文本邮件 / 不展开链接的 Slack | **不能** | 不能 | **能** | 用终端的规则 |

## 三条从表里推出来的规则

**1. Commit Message 里的 `mermaid` 围栏就是代码块。**

它不是图，也永远不会是。想在 Commit Message 里放结构，就放框线字符：

```text
add cache layer

  cli ──► api ──► cache
              └──► db
```

**2. Issue 和 PR 评论里的图片要用绝对 URL。**

`![chart](./chart.svg)` 在 README 里相对默认分支解析，在 Issue 评论里什么都不相对。
指向 `raw.githubusercontent.com`，或者指向一个托管的图表 URL。

**3. 任务摘要是一份没有 Mermaid 渲染器的 Markdown。**

它接受 HTML、表格、链接、围栏代码块和**绝对 URL** 的图片。摘要里放图只有三条路：

| 做法 | 怎么写 | 代价 |
|---|---|---|
| 文本图 | 追加一段围栏代码块，里面是字符 | 只有等宽字体，但永远能用，不用上传 |
| 托管图片 | `![alt](https://www.x-cmd.com/draw?type=…)` | URL 公开，数据冻结在渲染那一刻 |
| 提交进仓库的 SVG | 渲染 SVG，提交，链 raw URL | 工作量最大，但私密数据只能走这条 |

## 图片格式怎么选

| 格式 | 什么时候 |
|---|---|
| draw URL 的 SVG | README、docs、Issue、PR —— 最清晰，数据还能从 URL 里读出来 |
| PNG（`format=png&scale=2`） | 任务摘要、邮件、Slack、PPT、Word —— SVG 不保证能显示的地方 |
| 提交进仓库的 SVG | 长期有效的图，或数据不能公开的图 |

## Mermaid 在 GitHub 上的硬边界

GitHub 跑的是 Mermaid **12.3.0**（npm 的 `latest` 是 13.0.0，GitHub 落后三个月）。

| 约束 | 内容 |
|---|---|
| 源码长度 | 上限 50,000 字符，超过显示 "Maximum text size in diagram exceeded" |
| 图型 | Mermaid 12 注册的 37 种全部可用；`zenuml`、`json`、`yaml`、`c4-beta` 是 13 才有的，会失败 |
| beta 拼写 | `sankey-beta`、`xychart-beta`、`radar-beta`、`block-beta`、`packet-beta` —— 检测器就匹配这些 |
| 锁死的配置 | `securityLevel`、`startOnLoad`、`maxTextSize` —— init 指令改不动，只有 `theme` 能改 |
| 布局 | ELK 决定节点位置，钉不住 |
| 净化 | SVG 会被 DOMPurify 按白名单再洗一次；`click` 处理器活不下来，只有 `href` 链接有效 |
| 外部资源 | 渲染框不拉字体、图标包或图片 |
| 报错行号 | 是解析器卡住的位置，不是你写坏的位置；准确的是 `hash.loc.first_line`，GitHub 不给你看 |

可以改的是主题：

````markdown
```mermaid
%%{init: {"theme":"forest"}}%%
flowchart LR
  A --> B
```
````

## 37 种图型，按用途

**数据与比较** —— `pie`、`xychart`、`radar-beta`、`quadrantChart`、`treemap`、`venn-beta`、`ishikawa`

**关系与依赖** —— `erDiagram`、`classDiagram`、`requirementDiagram`、`sankey-beta`、`gitGraph`、`info`、`treeView-beta`、`railroad-beta`、`railroad-ebnf-beta`、`railroad-abnf-beta`、`railroad-peg-beta`

**流程与结构** —— `graph`（流程图）、`flowchart-elk`、`sequenceDiagram`、`stateDiagram`、`C4Context`、`architecture-beta`、`block-beta`、`packet-beta`、`usecase`、`swimlane`、`agentflow`、`eventmodeling`、`kanban`

**时间与节奏** —— `gantt`、`timeline`、`journey`

**思考与表达** —— `mindmap`、`wardley`、`cynefin`

## 自检

写完一张图，问自己三句：

1. 这个位置真的渲染我用的这个格式吗？（查上面的表）
2. 图里的数字是我测出来的吗？
3. 这张图是不是该用表格代替？
