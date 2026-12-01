<div align="center">

# ncoda

**编译器 / LLVM 后端 / DSL 工程师 · 求职中**

我把 LLVM 里靠约定维持的东西，拆成可验证的语言、工具和差分测试。

<sub>GitHub handle: [@nodecoda](https://github.com/nodecoda)</sub>

![Open to Work](https://img.shields.io/badge/Open%20to%20Work-Compiler%20%2F%20LLVM%20Backend-2ea44f?style=flat-square)
[![Zhihu](https://img.shields.io/badge/Zhihu-gisel%20%E8%AE%BE%E8%AE%A1%E8%AE%BA%E8%AF%81-0084FF?style=flat-square&logo=zhihu&logoColor=white)](https://zhuanlan.zhihu.com/p/2102431370098298974)
[![Email](https://img.shields.io/badge/Email-jemapam939%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:jemapam939@gmail.com)

</div>

## 求职意向

- **方向**：编译器工程师 / LLVM 后端 / DSL 与开发者工具
- **地点**：`深圳/上海` · 可远程
- **到岗**：`随时`

> 一句话：我不是在简历里写“熟悉 LLVM”，而是把 TableGen、GlobalISel、调度模型拆开，用可复现的差分测试证明实现等价。

## 代表项目

> **By the numbers**：3014 条 x86 legalizer 查询 · 14 个 RISC-V 调度模型记录级等价 · 330 个 JSON 输出与 `llvm-tblgen` 字节级一致。

| 项目 | 是什么 / 硬证据 |
|---|---|
| **[gisel](https://github.com/nodecoda/gisel)** | GlobalISel legalizer 规则 DSL + 工具链，不依赖 `llvm-tblgen`（Python / C++）<br>9 个 corpus · x86 3014 条查询 · X86/AArch64/RISC-V 双向 A/B |
| **[ssdl](https://github.com/nodecoda/ssdl)** | 调度与子目标描述 DSL，records 是一等产物（Python）<br>14 个 RISC-V 调度模型记录级等价 · 164/164 checks |
| **[tablegen-go](https://github.com/nodecoda/tablegen-go)** | 零依赖 Go 重写 LLVM TableGen 语言核心与 record 后端（Go）<br>385 个在范围用例 · 330 个 JSON 输出与 `llvm-tblgen` 字节级一致 · AArch64/ARM/X86 的 records/JSON 均一致 |
| **[ncoda](https://github.com/nodecoda/ncoda)** | 可运行 DSL：前端 → `ncoda-ir/v1` → 无平台运行时（Go）<br>L1/L2 分层 · 174 个 capability headers · 插件 JSON-RPC |
| **[ph-dsl](https://github.com/nodecoda/ph-dsl)** | 浏览器抽取 DSL：编译到验证 IR，Playwright 执行（Python）<br>解析 / 名称解析 / 类型检查 / IR · `check` / `fmt` / `run` |

> 以上均为个人开源项目，不是 LLVM 官方项目。

### 5 分钟验证

```bash
docker run --rm ghcr.io/nodecoda/gisel:latest gisel demo
```

<details>
<summary><b>岗位匹配</b> — LLVM 后端 / 编译器前端 / DSL / 测试</summary>

| 岗位关注点 | 对应证据 |
|---|---|
| **LLVM 后端** | `gisel`（GlobalISel legalizer）、`ssdl`（调度模型）、`tablegen-go`（TableGen 语言核心） |
| **编译器前端** | `gisel`（parser / 类型 / 规则）、`ncoda`（lexer → parser → binding → types → passes）、`ph-dsl`（parser → 类型检查 → IR） |
| **DSL 设计** | `ssdl`（surface + semantic IR）、`ncoda`（L1/L2 分层）、`gisel`（规则语言） |
| **正确性与测试** | 以 LLVM 为 oracle 的差分测试、字节级对拍、A/B harness、golden / frozen artifacts、CI gate |
| **工程落地** | Go / Python / C++、CLI、Docker、插件协议、可复现构建与文档 |

</details>

## 项目细节

<details>
<summary><b>gisel</b> — GlobalISel legalizer 规则 DSL + 工具链</summary>

- 输入 `.gisel`，输出 LLVM legalizer 规则（`.inc` / JSON），整条链路不依赖 `llvm-tblgen`。
- 子命令覆盖 `gen` / `check` / `lint` / `cases` / `domain` / `graph`；`graph` 用三色 DFS 检查 legalizer 规则是否会形成环。
- 9 个 corpus；x86 可生成 3014 条 answerless queries；X86 / AArch64 / RISC-V 的官方实现与生成实现双向 A/B 闭环。
- 设计论证（中文）：[知乎文章](https://zhuanlan.zhihu.com/p/2102431370098298974)。
- A/B 与 import 工具在 [`gisel-ab`](https://github.com/nodecoda/gisel-ab) / [`gisel-anchor`](https://github.com/nodecoda/gisel-anchor)，不在 `gisel` 本体；这是刻意划的边界。

仓库：[nodecoda/gisel](https://github.com/nodecoda/gisel) · 主张与证据：[`docs/CLAIMS.md`](https://github.com/nodecoda/gisel/blob/main/docs/CLAIMS.md) · [`docs/CORPORA.md`](https://github.com/nodecoda/gisel/blob/main/docs/CORPORA.md)

</details>

<details>
<summary><b>ssdl</b> — 调度与子目标描述语言</summary>

- 不描述指令本身，只描述指令与微架构之间的运行时契约：资源、延迟、读写推进、变体、特性、行程。
- 以 `llvm-tblgen -print-records` 为唯一 oracle，逐字段证明等价；RISC-V 14 个调度模型全部记录级等价，`check.py` 164/164 通过。
- v2 表面语法 + semantic IR；6 个平级顶层关键字；records 是一等产物，TD 只是 records 的一种打印机。
- 明确是学习项目，不是上游提案；价值在于把 TableGen 的领域模型从 `foreach` / `defm` / `multiclass` 里抽出来。

仓库：[nodecoda/ssdl](https://github.com/nodecoda/ssdl)

</details>

<details>
<summary><b>tablegen-go</b> — 用 Go 重写 LLVM TableGen 的语言核心</summary>

- 实现 lexer / preprocessor / parser / record graph，以及 `--dump-json`、`--print-records`、`--print-detailed-records`。
- 以真实 `llvm-tblgen` 为 oracle 做差分测试，而不是手写期望值。
- `llvm/test/TableGen`：392 个顶层测试，385 个在范围内；330 个 `--dump-json` 字节级一致，0 差异；62/62 诊断信息一致（含 caret）。
- 真实 target：AArch64 / ARM / X86 的 `--print-records` 与 JSON 均字节一致；RISC-V 266,768 条记录的名称、字段、类型、父类一致，仅 `!locs` 有已知偏差。
- v1.0.1；Go 1.22+；零第三方依赖；Apache-2.0 WITH LLVM-exception。

仓库：[nodecoda/tablegen-go](https://github.com/nodecoda/tablegen-go) · 一致性报告：[`docs/CONFORMANCE.md`](https://github.com/nodecoda/tablegen-go/blob/main/docs/CONFORMANCE.md)

</details>

<details>
<summary><b>ncoda</b> — 可运行 DSL，从语言前端到无平台运行时</summary>

- L1：lexer → parser → binding → types → passes，输出规范的 `ncoda-ir/v1`。
- L2：`pkg/runtime` 把 `spec.v1` 变成可执行图（节点语义、循环状态、错误策略、trace），不依赖任何平台。
- 174 个 capability headers；插件可脱离主进程，用任意语言通过 stdio JSON-RPC 实现。
- Open core：平台 adapter 在商业仓库，开源模块从不 import 它们；语言判定与平台能力严格分层。
- Go 1.26.5+；Apache-2.0。

仓库：[nodecoda/ncoda](https://github.com/nodecoda/ncoda) · 插件规范：[`docs/PLUGIN-AUTHORING-SPEC.md`](https://github.com/nodecoda/ncoda/blob/main/docs/PLUGIN-AUTHORING-SPEC.md)

</details>

<details>
<summary><b>ph-dsl</b> — 浏览器抽取 DSL + Playwright 运行时</summary>

- `.ph` 程序经过解析、名称解析、类型检查、验证 IR 后执行，不是“边跑边解释”的脚本。
- 运行在 Playwright 上，支持参数、profile / session / environment、结构化输出与运行时产物。
- CLI 提供 `parsehub run` / `check` / `fmt`，可无浏览器做静态校验与格式化。
- Python；MIT。

仓库：[nodecoda/ph-dsl](https://github.com/nodecoda/ph-dsl) · 语法参考：[`docs/DSL_SYNTAX_REFERENCE.md`](https://github.com/nodecoda/ph-dsl/blob/main/docs/DSL_SYNTAX_REFERENCE.md)

</details>

## 写作与分享

- **gisel 设计论证**：为什么要把 GlobalISel legalizer 规则从 C++ 构造器里抽出来，做成可检查的 DSL。[知乎](https://zhuanlan.zhihu.com/p/2102431370098298974)
- **SSDL 设计文档**：surface v2、semantic IR、IR → v2 迁移、AArch64 覆盖普查，全部在仓库 `docs/dsl/` 下。
- **[Learning-with-Claude](https://github.com/nodecoda/Learning-with-Claude)**：AI 编译器 / LLVM 后端 / 系统方向的中文课程库，持续整理中。

## 我在找什么

- 编译器 / LLVM 后端团队：真实 target、legalizer、调度模型、代码生成、工具链。
- DSL / 开发者工具团队：需要语言设计 + 编译器前端 + 工程落地的人。
- 全职；也接受先以开源贡献或试用项目开始。
- 地点 深圳/上海，可远程。

## 联系

- GitHub：[@nodecoda](https://github.com/nodecoda)
- 知乎：[gisel 设计论证](https://zhuanlan.zhihu.com/p/2102431370098298974)
- Email：[jemapam939@gmail.com](mailto:jemapam939@gmail.com)（简历可邮件索取）

如果你们的团队在做 LLVM 后端、DSL 或开发者工具，欢迎通过邮件、GitHub 或知乎联系。

---

## English

Compiler engineer focused on LLVM backends and DSLs. I build small, verifiable tools around TableGen, GlobalISel, and scheduling models, and validate them with differential testing against LLVM.

- **gisel** — DSL and toolchain for GlobalISel legalizer rules without `llvm-tblgen`; 9 corpora, 3014 x86 queries, two-way A/B on X86/AArch64/RISC-V.
- **ssdl** — records-first DSL for LLVM scheduling/subtarget models; 14 RISC-V models verified record-equivalent.
- **tablegen-go** — zero-dependency Go implementation of LLVM TableGen's language core; byte-identical JSON/records against `llvm-tblgen` on the LLVM test corpus.
- **ncoda** — runnable DSL with a platform-free IR and runtime.
- **ph-dsl** — compiler and Playwright runtime for declarative browser extraction.

Open to compiler / LLVM backend / DSL roles. Reach me at [jemapam939@gmail.com](mailto:jemapam939@gmail.com).

<sub>Last updated: 2026-12 · 项目均为个人开源项目，非 LLVM 官方项目。</sub>
