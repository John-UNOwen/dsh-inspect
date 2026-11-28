# dsh-inspect (fork)

Fork of [omdsh-dev/dsh-inspect](https://github.com/omdsh-dev/dsh-inspect): the `checkup` / `fix` / `review` tools for DeepSeek Harness (dsh), updated for dsh 0.1.6–0.2.x.

## What this fork changes

- **English prompts and reports.** Every agent prompt, report, tool description and error message is in English. Severity levels are `critical` / `major` / `minor`; issue lists from the original Chinese version (`严重` / `一般` / `建议`) are still accepted by `fix` and `review` and mapped automatically.
- **Current workflow engine.** The official engine registers as `workflowEngine` (dsh ≥ 0.1.6); the old `workflows` name is kept as a fallback.
- **Works in every mode.** The tools are registered host-wide, so they appear in every agent preset (Standard, PTC, Minimal, Creator, …) and in sessions that already exist, with no mode switch. On the dsh web app each preset has its own isolated workflow engine that host plugins cannot reach, so the bundle re-enables the host `workflow-ptc` engine for dsh-inspect. It raises that engine's concurrency limit to 1000, so how many sub-agents run at once is set by dsh-inspect's own `maxConcurrentAgents` setting (see [Settings](#settings); default: no limit).
- **Optional "Standard + inspect" preset.** Earlier fork versions mounted the tools inside this preset; it remains as a copy of Standard whose own engine runs one sub-agent at a time, so sessions created with it keep working.
- **Long reports survive pruning.** dsh's tool-result pruner cuts the middle out of tool results over ~8,192 characters once a conversation nears compaction; in a long checkup, that middle is the issue list. Reports over 6,000 characters are now saved in full through dsh's spill storage, and the tool returns a compact result instead: the summary, one line per issue (issue text is shortened so that as many as possible fit; a very long list ends with a count of the rest), and the path to the full report (the agent can `read` or `grep` it for evidence and red-team notes). Without spill storage the full report is returned as before.
- **Slash commands.** Type `/` in the dsh web app: `/checkup` (find problems; empty checks the whole project), `/fix` (empty fixes the latest checkup/review findings) and `/inspect-review` (empty reviews the uncommitted changes). Each takes free-form input and hands the request to the agent, which calls the tool. `/review` is left to other review plugins such as @michengai/dsh-code-review; if another plugin already owns one of these names, that command is skipped and the rest still load.
- **No recursion.** Workflow sub-agents see the same tools as their parent; `checkup` / `fix` / `review` refuse to start from inside a workflow sub-agent, so a sub-agent cannot set off nested runs without bound.
- **Angle lists keep their details.** `angles` / `dimensions` split on the strongest separator present — one per line, else `;`, else `,` — and never inside brackets, so `accounting (cash, fees); data (panel, dates)` is two angles. Input that is ambiguous is rejected with a message instead of guessed: `;` and `,` both separating items on one line (`security, edge cases; performance`), text with no items left after splitting, or a non-string value. Put one angle per line to keep any `;` or `,` inside an angle.
- **A red team that checks with tools.** In `checkup` and `review`, every critical and major claim (or every claim, see [Settings](#settings)) gets its own attacker after deduplication, criticals first. The attacker sees the target, the context and that one claim, and tries to break it: does the cited code exist, can a real caller reach it, does a guard prevent it, is it intended, can it be reproduced. It returns confirmed / refuted / downgraded / unverified with what it checked and the deciding evidence. A verdict without both counts as unverified, a downgrade can only lower a level, and an unverified critical drops to major. Refuted claims are removed but stay listed in the report with their counter-evidence. Each returned issue carries its `verdict`. Up to `redteamMaxClaims` claims are attacked per run (default 6, `0` = no limit); criticals are always attacked. Attackers run in parallel, up to the `maxConcurrentAgents` setting.
- **Merging cannot lose or re-grade problems.** Findings are numbered and the merger returns the ids each merged item combines. A merged item takes the highest level of its sources, a finding the merger leaves out is added back, and an item that cites no finding is dropped. In `review`, a merger that drops a critical can therefore no longer make the review pass.
- **Results reach the engine.** Prompts tell agents to answer through the structured output tool instead of "JSON only" (a plain-text JSON answer is not recorded and counted as no result). Checkers and reviewers must give evidence, and every grading prompt uses a concrete severity rubric. The review brief says how to check a design or document, not only code.
- **`fix` is safer to run.** Implementers run one at a time, since they share the working tree. Every round sees the overall task and acceptance criteria, round 1 included. When an implementer returns nothing, only that step is implemented again; when the checker returns nothing, the same work is re-checked without re-implementing it. The result includes `converged` and `remaining` (an issue list that can be passed straight back to `fix`).
- **`review` verifies each fix separately.** Every entry in `fixed_issues` gets its own verifier, and the report records each fix as gone / still present / unverified. A fix that did not hold is a critical problem; an unverified fix leaves the verdict unconfirmed (`passed: false`).

## Settings

Every setting can be changed in dsh and applies to the next `checkup` / `fix` / `review` call, with no restart. In the dsh web app, open **Plugins**, then the **@dsh-external/dsh-inspect** bundle: its page has the form. **Save** checks the values and writes them to the profile's `cordis.patch.yml`. You can also edit that file by hand:

```yaml
- id: dsh-inspect
  config:
    redteamMinLevel: minor   # attack every claim, minor ones included
    redteamMaxClaims: 0      # no limit
    fixMaxRounds: 5
```

| Setting | Default | What it does |
| --- | --- | --- |
| `redteamMinLevel` | `major` | Which claims the red team attacks: `critical` (critical only), `major` (critical and major) or `minor` (every claim). Claims below it are kept without a verdict. |
| `redteamMaxClaims` | `6` | Most claims attacked per run; `0` = no limit. Criticals are always attacked, even over the limit; the rest go in order of level. Each attacked claim is one more sub-agent. |
| `fixMaxRounds` | `3` | Implement-and-check rounds before `fix` stops and returns what is left (1–20). |
| `maxConcurrentAgents` | `0` (no limit) | Sub-agents one `checkup` or `review` run may run at once: checkers, reviewers, red-team attackers and fix verifiers (0–1000). `fix` implementers always run one at a time, since they share the working tree. A baton or per-provider limit from another plugin, such as dsh-subagent-concurrency-limit, still applies on top. |
| `maxTotalAgents` | engine ceiling (1000) | Most sub-agents one run may start. It cannot exceed the engine's own ceiling (`workflow-ptc` `maxTotalAgents`, default 1000): a higher value makes every run fail with "exceeds the engine ceiling". Raise both together if you need more. |
| `subagentProvider` | engine default | Sub-agent provider for every run. |
| `checkerModel`, `reviewerModel`, `mergerModel`, `redteamModel`, `plannerModel`, `workerModel` | inherit | A model per role. A `redteamModel` different from `checkerModel` gives a more independent attack. |

To have the red team attack everything a large checkup finds, set **Claims to attack** to *Every claim* and **Most claims attacked per run** to `0`.

## Install

```powershell
dsh plugin --profile web add "@dsh-external/dsh-inspect@github:John-UNOwen/dsh-inspect"
```

dsh adds the package to the profile's bundles. The tools then appear in every session after a restart.

To update to the latest fork commit later: stop dsh, then in the profile folder run `pnpm update @dsh-external/dsh-inspect`.

## After a dsh update

The optional preset is a copy of dsh's Standard preset, so regenerate it when dsh changes:

```powershell
node scripts/gen-preset.mjs            # finds @deepseek-ai/dsh-web-app next to the global dsh install
node scripts/gen-preset.mjs --max-concurrent-agents 0   # engine default concurrency instead of 1
```

Then commit `presets/standard-inspect.patch.yml` and reinstall the plugin. The script stops with an error if the Standard preset's layout changed in a way it does not recognize.

`node scripts/gen-preset.mjs --mount-inspect` additionally mounts a copy of dsh-inspect inside the preset (next to that preset's own engine). Normal use does not need it.

## Tests

```powershell
node --test
```

## Build

dsh loads the compiled `lib/types/index.js`, not `src/index.ts`. After changing `src/index.ts`, run `pnpm run build` (it typechecks against a sibling `deepseek-harness` checkout, see `tsconfig.json`) and commit `lib/` with the change. `node --test` fails when `lib/` no longer matches `src/`.

---

The original (Chinese) documentation follows. Note that it predates this fork: levels and report text are now English.

# @dsh-external/dsh-inspect

**发现问题 → 修复交付 → 质量复查** 的简单闭环插件。

三个朴素工具，共享同一套"对抗式检查"机制：


| 工具        | 干什么  | 核心机制                                                                                 |
| --------- | ---- | ------------------------------------------------------------------------------------ |
| `checkup` | 找问题  | 对抗式检查员（各看一个角度）→ **红队攻击验证**（尝试推翻问题声明，推不翻的才保留）→ 汇总分级（严重/一般/建议）                         |
| `fix`     | 修复交付 | 拆解 → 并行实现（每个实现员按**找根因**（沿数据流找偏离源头）→ 实施 → **重跑复现验证**（反馈闭合））→ **对抗式检查** → 修复轮收敛 → 交付报告 |
| `review`  | 质量复查 | 对抗式审查员（各看一个角度）→ 汇总分级；可传 `fixed_issues` 逐条**重跑复现确认问题真的消失**                            |


## 理论内核：控制论的反馈机制

- **发现是怀疑，验证是定罪**：检查员/审查员一律对抗式（默认怀疑、找反例、只认可当场验证的证据）；
checkup 的红队环节就是负反馈——问题声明必须经受住攻击，推不翻才成立。
- **根据数据流定向判断状态**：判断问题前先按数据流理清系统（输入 → 处理 → 存储 → 输出，
谁写谁读）；**问题 = 数据流某处状态偏离预期**，而不是静态读代码猜。
- **互相校验**：每个问题必须给出可互相校验的验证方式（重跑复现 / 日志对照 / 输入输出对照 /
双路径对照），并写明预期状态与实际观测——**无法通过系统反馈验证的，不许报**。
- **修复要证伪**：先沿数据流找到状态偏离的**源头**（不许修表面）；修复后重跑原复现，
观测输出与预期比较（反馈闭合）——问题没消失 = 根因没找对，重新分析。
- **根据数据判断直接定方案**：根因找到后，方案由数据自然决定——实现员按"找根因 → 实施 → 验证"
三步直接做（根据数据判断选择最合理的方案，不空谈不犹豫，实施保持改动最小）。
- **闭环**：checkup 的问题清单 → fix 修复任务 → review 把关（可逐条验证修复是否真消失）；
复查不通过或人的反馈重新进入 fix。三个工具可单独用，也可串起来。

## 结构

```
dsh-inspect/
├── package.json    # @dsh-external/dsh-inspect (MIT)（声明 dsh.bundle.patch）
├── cordis.patch.yml  # bundle 补丁：按包名插入插件行
├── src/index.ts    # cordis 插件：注册 checkup/fix/review 三个工具（官方 workflow 引擎；TS 源码，dsh 加载编译产物 lib/types）
├── tsconfig.json   # typecheck 配置（project references 解析到 sibling deepseek-harness 源码）
├── test/
│   └── regression.test.mjs  # 回归测试：前两轮 10 项修复固化为可重跑用例（node:test）
└── README.md
```

## 开发与检查

```bash
pnpm install        # typescript/@types/node（typecheck 用）+ 运行时依赖 @deepseek-ai/schemastery
pnpm run typecheck  # tsc -b，类型从 sibling deepseek-harness checkout 解析
cd plugins/dsh-inspect && node --test   # 回归测试
```

包入口是编译产物 `lib/types/index.js`（随仓库提交），不是 `src/index.ts`：改动
`src/index.ts` 后须运行 `pnpm run build` 并一并提交 `lib/`；`lib/` 与 `src/` 不一致时
`node --test` 会失败。要求 erasable-only TS 语法（无 enum/命名空间等），测试的 vm 路径用
`node:module` 的 `stripTypeScriptTypes` 剥离类型，会挡住不可移植写法。

## 测试（回归）

```bash
cd plugins/dsh-inspect && node --test        # 零依赖，纯 node + node:test
# 或：node --test test/（Node ≤20 支持目录参数；Node 22+ 把位置参数当 glob，请用
#     node --test 或 node --test 'test/**'，见 nodejs/node 测试运行器 glob 语义）
```

`test/regression.test.mjs` 用与引擎相同的 `vm.Script '(async () => { body })()'` 包装 +
全局钩子（`agent`/`parallel`/`phase`/`log`/`args`，agent 按 label 出 mock 队列）求值
`src/index.ts` 里真实的三个脚本（vm 路径先经 `stripTypeScriptTypes` 剥离类型），把前两轮的
10 项修复固化为可重跑断言：

① 转义无字面 `'\n'`（提示词/报告用真实换行）；② 红队五态（有效/空数组/null/部分覆盖/
幻觉剔除）；③ 子代理失败（checker/reviewer/merger/worker）如实标注不假干净；④ passed
诚实三态；⑤ fix 假收敛防护（checker null、worker null 均不产生假「通过」）；⑥ 4 个问题
全部重修；⑦ 未收敛明细；⑧ runWorkflow 透传 issues/rounds/passed；⑨ 参数校验抛错
（非数组/条目非对象）；⑩ 输出 schema 编译通过（移植 dsh-tools 的 DSL 编译 + 受支持子集
断言 + 值校验）。

工具注册层（⑧⑨⑩）优先动态 import 真实模块（tsx/DSH 环境），纯 node 下依赖不可解析时
退化为 vm 求值模块源码（mock schemastery/defineTool），两条路径断言一致。

改动任何脚本行为后跑 `node --test`，回归立刻可见。

## 安装与使用方式

包声明了 `dsh.bundle.patch`（cordis.patch.yml），通过 `dsh plugin` 装进**任意** profile
（把 `<profile>` 换成 `tui` / `headless` / `web` 或自建 profile）：

```bash
dsh plugin --profile <profile> add git+https://github.com/dsh-external/dsh-inspect.git
dsh --profile <profile>        # 重启生效：checkup / fix / review 随 profile 注入
```

> 若 pnpm 把 https URL 重写成 git+ssh（本机全局 git `insteadof` 配置所致），用上面的
> `git+https://` 形式；`dsh plugin` 会提示需要 `allowBuilds` 时按提示在
> `$DSH_HOME/profiles/<name>/pnpm-workspace.yaml` 加一行即可。

三个工具由模型按工具描述自动触发，也可以直接说人话：

- **闭环（推荐）**：先 `checkup` 找问题 → 把问题清单原样交给 `fix` 修 → 用 `review`
  复查交付物。例：「用 checkup 检查 ./src，把问题清单喂给 fix 修复，修完 review 把关」。
- **单用**：只体检不修 → checkup（`angles` 指定角度）；只做交付 → fix（`acceptance`
  给总体验收标准）；只把关 → review（`fixed_issues` 传要逐条重跑验证的修复清单，
  没消失报「严重」）。
- **反复**：review 不过（或人对交付不满意）→ 把反馈作为新问题再进 fix，直到收敛。

**依赖要求**：profile 的组合必须包含官方 workflow 引擎与工具注册服务——`dsh` 官方
base 组合自带，无需额外安装；组合不含 workflow 引擎时（如标准 web 组合）本插件照常
加载注册，`checkup`/`fix`/`review` 被调用时报出清晰的指引错误（不挂起 profile）。peer 依赖
（`@deepseek-ai/dsh-tools` 等）由组合提供，profile 的 `autoInstallPeers: false` 可避免
向 registry 查找未发布的 `@deepseek-ai/*`。

**更新 / 卸载**：

```bash
dsh plugin --profile <profile> update
dsh plugin --profile <profile> remove @dsh-external/dsh-inspect
# 或：从 profile 的 package.json 移除依赖后 dsh plugin --profile <profile> update
```

## 工具参数

**checkup**：`target`（必填，检查目标）+ `angles`（可选，检查角度，逗号分隔，1 个起，数量不限，
建议 2-6 个，引擎 `maxTotalAgents`/`maxItemsPerCall` 兜底）+
`context`（可选背景）。输出问题清单（严重/一般/建议，含证据与验证方式）。

**fix**：`task`（必填）+ `issues`（可选，checkup 的问题 JSON 数组，作为修复任务）+
`acceptance`（可选验收标准）。
输出交付报告（完成情况 + 检查记录 + 交付说明）。

**review**：`target`（必填）+ `dimensions`（可选复查角度）+ `context` + `fixed_issues`
（可选，需要验证的修复清单 JSON）。输出分级复查报告 + `passed`。

## 配置（可选）


| Key                                                                                                | 默认           | 说明                                        |
| -------------------------------------------------------------------------------------------------- | ------------ | ----------------------------------------- |
| `subagentProvider`                                                                                 | 引擎默认 `spawn` | 子代理 provider                              |
| `maxTotalAgents`                                                                                   | 引擎上限         | 整次运行子代理总数上限                               |
| `plannerModel` / `workerModel` / `checkerModel` / `reviewerModel` / `mergerModel` / `redteamModel` | 继承父配置        | 角色级模型分层（规划/实现/检查/复查/汇总/红队建议用不同模型，异源对抗更有效） |
| `redteamMinLevel` / `redteamMaxClaims` / `fixMaxRounds` (fork)                                   | `major` / 6 / 3 | See [Settings](#settings) above. |


## 设计说明

- **plugin ≠ skill**：不注册进 `ctx.skills`；触发靠工具描述（找茬/审计/体检/交付/复查等）。
- **复用官方能力**：编排走官方 workflow 引擎；检查/实现/审查代理复用内置工具
（bash/fs/glob/…）检查真实产物。
- **简单优先**：用直白的"检查/问题/修复"语言，不堆砌术语；技能的价值在于激活正确的行为。
但对抗式、根因验证、反馈校验是硬要求，简化的是表达不是机制。
- **不碰 TUI**；取消传播（`exec.signal` 传入 workflow）；单点失败只在该处标注。


## Profile 兼容性

本插件运行时依赖 DSH 官方 workflow 引擎（`ctx.workflows`，peer：`@deepseek-ai/dsh-workflow`）
与 `schemastery`（**运行时依赖**，已从 peer 移入 dependencies——官方 Profile 的
`autoInstallPeers: false` 不会安装 peer）。请把它安装进**提供 workflows provider 的
Profile**（官方 base 组合自带）。

**缺失 workflows provider 的 Profile（如标准 web 组合）照常加载、调用时报错而不是挂起**：插件不在
静态 `inject` 里声明 workflows（cordis 对静态注入的服务做硬门禁，缺 provider 会让条目
永久停在 `pending (waiting for service: workflows)`，挂起整棵插件树直到宿主静默退出）；
改为在 `apply` 里运行时检查，缺失即抛出带指引的清晰错误——启动审计会把该条目报为
failed（附错误信息），Profile 其余插件照常激活。此时请改用提供 workflows 服务的组合，
或先安装 workflows provider 插件后再启用本插件。编译产物（`lib/types/index.js`）为官方
0810 生产入口，Node 原生可加载。
