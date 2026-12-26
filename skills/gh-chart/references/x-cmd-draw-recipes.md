# x-cmd draw 实例 —— 八个能直接抄的图

> 全部基于 x-cmd draw 的公开接口。参数与 URL 一一对应。
> 完整参考：<https://github.com/x-cmd/draw/tree/main/skills/x-cmd-draw>

## 先记住三件事

**1. URL 就是那张图。** 数据和样式都在 query string 里，所以 diff 显示的是数据的变化，
Agent 读得懂链接里的数字并能改。

**2. 托管 URL 是公开的。** 不要放密码、令牌、个人数据、内部架构或未经批准的内部统计。
这类数据走第 7 个实例。

**3. 编码分两类。**
- **URL 层的字符**（空格 `+` `&` `#` `%` `<` `>`）—— 要编码。用环境自带的编码函数，
  别手写百分号，也别编码两次。
- **draw 的结构字符**（`,` `;` `:` `=` `/` `@` `>`）—— **编码救不了**，因为 URL 是解码之后
  才被切分的。列表参数改用重复参数（`labels=A&labels=B`）；结构图的标签里避开 `;` 和 `:`；
  复杂数据改用 `?d=` 加 JSON。

---

## 1 · 分类对比（横向条形）

标签长就用 `hbar`，不要用 `bar`。

```text
https://www.x-cmd.com/draw?type=hbar&labels=core,cli,docs,tests&values=10192,2044,3180,1420
```

## 2 · 趋势（折线，两条序列）

```text
https://www.x-cmd.com/draw?type=line&labels=Jan,Feb,Mar,Apr&series=downloads:900,1200,1050,1600&series=issues:120,90,140,110
```

定期更新的数据不会自己刷新 —— 重新取数、重新生成 URL。

## 3 · Benchmark（散点，两个度量 + 气泡大小）

速度对体积，第三个维度用气泡大小。

```text
https://www.x-cmd.com/draw/echarts?d={"title":{"text":"Compression: speed vs ratio"},"xAxis":{"name":"Speed MB/s"},"yAxis":{"name":"Ratio"},"series":[{"type":"scatter","data":[{"name":"zstd","value":[510,2.896]},{"name":"brotli","value":[290,2.883]},{"name":"lz4","value":[675,2.101]}]}]}
```

ECharts 的 `?d=` 只在一次性数据时用；URL 超过 16,000 字符就本地渲染。

## 4 · 系统架构（结构图）

节点格式 `id;类型;标签;说明;位置`，连线格式 `from;to;标签`。类型只能是 `ext` `fe` `be` `db` `cloud` `sec` `bus` `svc` 之一，写错会返回 400。标签里不能有 `;` 和 `:`。

```text
https://www.x-cmd.com/draw/arch2?n=cli;fe;The+gh+CLI;Your+terminal;r0c0&n=api;be;The+GitHub+API;Cloudflare+Worker;r0c1&n=db;db;The+Index;Postgres;r0c2&e=cli;api;GET+/repos&e=api;db;query
```

没有事实依据的服务调用关系，不要凭空连线。

## 5 · 覆盖率表（表格图型）

```text
https://www.x-cmd.com/draw?type=table&cols=Service,Errors,Coverage&rows=api:12:94.2&worker:9:88.7
```

## 6 · Release Notes 里的图

发版说明用图回答「这个版本长什么样、健不健康、欠了什么债」，而不只是「改了什么」。

- 顶部一张「这一版有多大」：改了多少文件、加了多少行 —— 用 `hbar`。
- 中间一段「性能有没有变」：Benchmark 前后对比 —— 用 `combo` 或 `scatter`。
- 结尾一张「还欠着什么」：未关闭的 issue 按标签分布 —— 用 `bar`。

图要配一句人话结论。读者先看结论，再决定要不要看图。

## 7 · 私密数据（本地渲染）

托管 URL 公开，所以敏感数据在本地渲染，把 SVG 提交进仓库。

```console
$ npm i -g @x-cmd/draw
$ draw --type bar --labels Mon,Tue,Wed --values 120,180,90 --out reports/throughput.svg
$ npx @x-cmd/draw echarts '<option json>' --out reports/bench.svg
```

`--out x.png` 出 PNG。ECharts 层接受内联 JSON、文件或 stdin，没有 URL 长度限制。
Deno 从 JSR 引库（`deno add jsr:@x-cmd/draw`），JSR 版没有 CLI。

渲染完在 README 里引用本地文件：

```markdown
![Throughput](reports/throughput.svg)
```

## 8 · 长期固定的分享（短链）

内容寻址、永久不变。适合贴在 issue 或 release 里、不想每次改数据就换链接的地方。

```console
$ curl -s -X POST "https://www.x-cmd.com/draw?type=pie" \
    -H 'Content-Type: application/json' \
    -d '{"data":[{"label":"TS","value":4821},{"label":"Py","value":2312}]}' -i
```

body 要的是 `data` 数组，每个元素是 `{"label":string,"value":number}` —— 不是
`labels`/`values` 两个平行的键。返回的 `location` 指向 `/draw/c/<hash>`。

**这个接口在 2026-12 实测时返回 502**（GET 一切正常）。用之前先探一次；不可用就退回
GET URL —— 长一点，但永远在。数据变了就再 POST 一次，拿新的 hash。

---

## 交付写法对照

| 位置 | 写法 |
|---|---|
| README | `[![alt](渲染 URL)](explore URL)` |
| 编辑器链接 | 参数不变，`/draw` 换成 `/draw/explore` |
| Markdown / 网页 | `![alt](渲染 URL)` |
| 邮件、Slack、PPT、Word | 加 `format=png&scale=2` |
| 私密或长期 | 本地渲染后提交文件 |
| 永不变的链接 | POST 短链 |

`v=N` 固定渲染器版本参数，但不承诺部署演进之后输出还一模一样。

## 常见错误

| 症状 | 原因 | 怎么办 |
|---|---|---|
| 数据被切成两半 | 值里有 `,` `;` `:` | 用重复参数，或改用 `?d=` 加 JSON |
| 返回 4xx | 参数拼错 | 响应正文带修正示例，按提示重拼，最多重试两次 |
| URL 太长 | 参数太多 | 改用 POST 短链，或本地渲染 |
| 标注整层消失 | 类别太多 | 先聚合再画；`pie` 超过 9 类会并进 Other |
| 图里出现意料之外的东西 | `sankey` 漏了流向 | 检查 `links=` 是否引用了已定义的节点 |
| 图和数对不上 | 标签数 ≠ 数值数 | 对一遍；不要把估算当实测 |

## 语义检查比 200 更重要

- 桑基的流向符合真实业务方向；没有真实流量数据就别画桑基。
- 时序图的请求/响应、分支与实际调用一致。
- ER 图的主外键关系真实存在。
- 时间序列用 `line`/`area`，不用 `pie`。
- 一个图只回答一个问题，不混用单位。
