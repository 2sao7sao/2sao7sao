<img src="assets/profile-hero.png" alt="7SAO — 只在证据之上演进的 Agent 能力栈：EvolveMemory、EvolveKB、Lean-4-Agent-Eval" width="100%" />

<p align="center">
  <a href="README.md"><strong>English</strong></a> ·
  <a href="#agent-能力栈">能力栈</a> ·
  <a href="#愿景如何构建自进化的-agent-系统">愿景：自进化系统</a> ·
  <a href="#当前状态与明确边界">当前状态</a> ·
  <a href="#这里不证明什么">边界</a> ·
  <a href="#工作原则与视觉识别">工作原则</a>
</p>

<p align="center">
  <a href="https://github.com/2sao7sao/EvolveMemory"><img src="https://img.shields.io/badge/01_记忆层-EvolveMemory-F2A2C7" alt="Layer 01 EvolveMemory" /></a>
  <a href="https://github.com/2sao7sao/EvolveKB"><img src="https://img.shields.io/badge/02_知识层-EvolveKB-A3D5C6" alt="Layer 02 EvolveKB" /></a>
  <a href="https://github.com/2sao7sao/Lean-4-Agent-Eval"><img src="https://img.shields.io/badge/03_判据层-Lean--4--Agent--Eval-E8B78D" alt="Layer 03 Lean-4-Agent-Eval" /></a>
  <a href="#愿景如何构建自进化的-agent-系统"><img src="https://img.shields.io/badge/闭环-受治理的自进化-B8B3F2" alt="受治理的自进化" /></a>
</p>

---

<a id="agent-能力栈"></a>

## Agent 能力栈

一个能与人长期协作数周乃至数月的 Agent，同时受三件事限制：**它认为协作者是谁（记忆）**、**它被允许执行哪些经过审查的知识（编排）**、以及**有什么独立证据能证明任务真的做对了（判据）**。

下面三个仓库各占一层，遵循同一条铁律：**测试变绿、回答流畅、或单次碰巧跑通，都不能证明它表面上看起来具备的能力。**

<p align="center">
  <a href="https://github.com/2sao7sao/EvolveMemory"><img src="assets/pcard-memory.png" alt="01 Memory — EvolveMemory" width="32%" /></a>
  <a href="https://github.com/2sao7sao/EvolveKB"><img src="assets/pcard-knowledge.png" alt="02 Knowledge — EvolveKB" width="32%" /></a>
  <a href="https://github.com/2sao7sao/Lean-4-Agent-Eval"><img src="assets/pcard-verdict.png" alt="03 Verification — Lean-4-Agent-Eval" width="32%" /></a>
</p>

<a id="当前状态与明确边界"></a>

### 当前状态与明确边界

| 层级 | 仓库 | 已核验的当前状态 | 证明停在哪里 |
| --- | --- | --- | --- |
| **01 · 人的记忆** | [**EvolveMemory**](https://github.com/2sao7sao/EvolveMemory) | 研究原型（[`v0.5.0`](https://github.com/2sao7sao/EvolveMemory/releases/tag/v0.5.0)，[在线文档站](https://2sao7sao.github.io/EvolveMemory/)）：v2 治理写入、读取硬控制、分级使用门控、真实 24 轮 DeepSeek 宿主已合入 `main`；**263** 项单元/HTTP 测试 + **11** 组确定性套件通过 | `2026-11-18` 复跑已修复 T13「否定偏好变正支持」，但 T23 持久项目事实仍受语义复核波动影响（[#19](https://github.com/2sao7sao/EvolveMemory/issues/19)），体验验收 `U01–U08` 尚未通过（[#14](https://github.com/2sao7sao/EvolveMemory/issues/14)） |
| **02 · 可执行知识** | [**EvolveKB**](https://github.com/2sao7sao/EvolveKB) | 本地原型（[`v0.5.0`](https://github.com/2sao7sao/EvolveKB/releases/tag/v0.5.0)，[在线文档站](https://2sao7sao.github.io/EvolveKB/)）；**104** 项 pytest、**12/12** 种子评估、原文子串引用门控、实测 `0.60` 编排覆盖增益 | 首次真实语料评测（`2026-11-27`）中，朴素分块 BM25 仍优于当前仅索引摘要的 KB（recall@4 `8/9` vs `4/9`；`pass^5` `0.10` vs `0.00`）——根因追踪于 [#20](https://github.com/2sao7sao/EvolveKB/issues/20) |
| **03 · 验证判据** | [**Lean-4-Agent-Eval**](https://github.com/2sao7sao/Lean-4-Agent-Eval) | M0–M2 离线已实现（[`v0.3.0`](https://github.com/2sao7sao/Lean-4-Agent-Eval/releases/tag/v0.3.0)，[在线文档站](https://2sao7sao.github.io/Lean-4-Agent-Eval/)）：**70** 项 Python 测试、**55** 个分层 CSV 场景（`19/18/18` 切分）、Decimal + SQLite 双独立参考复算、**60** 个判分器反例对照、**11** 条 Lean 4 定理 | Lean 定理仅覆盖必选判定聚合语义；真实 Agent 运行、工具边界 trace 采集与真实 `.pptx` 检查属于 M3（[#1](https://github.com/2sao7sao/Lean-4-Agent-Eval/issues/1)），尚未建设 |

### 分层速览

- **01 · EvolveMemory —— 会自我修正的记忆：** 写入经规则/模型提取、极性与留存策略及语义复核后落库；读取经作用域硬控制与使用门控（直接引用、风格约束、追问线索、隐藏约束、澄清、抑制）后才允许进入 prompt。**检索不等于使用。**
  [仓库](https://github.com/2sao7sao/EvolveMemory) · [在线文档站](https://2sao7sao.github.io/EvolveMemory/) · [24 轮真机实测结果](https://github.com/2sao7sao/EvolveMemory/blob/main/docs/live-evaluation-results.md) · [Release v0.5.0](https://github.com/2sao7sao/EvolveMemory/releases/tag/v0.5.0)
- **02 · EvolveKB —— 可执行的知识，而不只是被检索的片段：** 把制度、SOP 与手册编译为带原文引用的 claim、usage playbook 与 `SKILL.md` 过程并保留步骤级 trace；知识更新以带影响范围、门控校验与回滚路径的 proposal 进入审查。
  [仓库](https://github.com/2sao7sao/EvolveKB) · [在线文档站](https://2sao7sao.github.io/EvolveKB/) · [2026-11-27 真实语料评审](https://github.com/2sao7sao/EvolveKB/blob/main/docs/code-review-2026-11-27.md) · [Release v0.5.0](https://github.com/2sao7sao/EvolveKB/releases/tag/v0.5.0)
- **03 · Lean-4-Agent-Eval —— 把模糊验收变成可核对的合同：** 从简短沟通澄清并生成绑定哈希摘要的验收合同，构建防泄漏分层评估集与双独立复算基线，并用 Lean 4 核对必选判定组合规则，防止 `UNKNOWN` 或缺失回执静默混过验收。
  [仓库](https://github.com/2sao7sao/Lean-4-Agent-Eval) · [在线文档站](https://2sao7sao.github.io/Lean-4-Agent-Eval/) · [验证边界说明](https://github.com/2sao7sao/Lean-4-Agent-Eval/blob/main/docs/verification-boundary.md) · [Release v0.3.0](https://github.com/2sao7sao/Lean-4-Agent-Eval/releases/tag/v0.3.0)

---

<a id="愿景如何构建自进化的-agent-系统"></a>

## 愿景：如何构建自进化的 Agent 系统

大多数号称「自我进化 / Self-Improving」的 Agent 最终都会悄然劣化，根源在于结构性越权：**让产生错误的那同一个未验证回路，直接去改写自己的提示词、记忆或技能。** 当系统仅凭单次模型自信度或平均打分就原地修改自身状态时，误差会逐轮放大——一句否定被记成正向偏好、一次碰巧答对（`pass@1`）掩盖了五次全过为零（`pass^5 = 0.00`）、一个未经回归的技能补丁为了修当前一轮而悄悄破坏三个旧流程。

这套能力栈的核心主张是：**自进化不是无约束的自我改写，而是一条受治理的工程闭环（Governed Evolution Loop）。** 只有同时满足以下三条约束，Agent 才拥有更新自身的资格：

1. **状态外化为可审查的显式工件，拒绝黑盒提示词漂移。** 对人的理解落在带来源轮次与有效期的记忆记录里（`EvolveMemory`）；领域做事方式落在带原文引用的 claim、playbook 与 `SKILL.md` 过程里（`EvolveKB`）。
2. **每一次候选更新都由生成器之外的独立判据裁决。** `Lean-4-Agent-Eval` 把需求确认、双独立参考复算、多次采样稳定性（`pass^k`）与经形式化证明的必选判定聚合（`PASS` / `FAIL` / `UNKNOWN` / `ERROR`）严格拆开。
3. **变更必须穿过可回滚门控，否则闭环立即停机。** 失败运行不会原地涂改指令，而是生成类型化的**记忆撤回/修正提案**或 **Playbook 补丁提案**；只有通过历史回放回归、原文子串门控与验收合同复核，且保留一键回滚路径时，演进才真正生效。

<img src="assets/profile-loop.png" alt="受治理的自进化闭环：Run、Trace、Judge、Propose、Gate" width="100%" />

### 原型实测中已暴露的故障，恰恰定义了闭环必须守住的护栏

| 原型实测暴露出的真实故障 | 若采用无约束「自进化」会发生什么 | 能力栈对应的结构性护栏 |
| --- | --- | --- |
| 否定表达（`“这次别展开讲”`）曾被记作 `+0.78` 正向偏好支持（`EvolveMemory` T13） | 下一轮朝反方向迎合，并把用户的纠正当成新的活跃信号继续强化 | 原文极性校验 + `ephemeral_only` 单轮边界 + 可追溯撤回审计链 |
| 偶发答对（`pass@1 = 0.16`），但连续 5 次采样稳定性为零（`pass^5 = 0.00`，`EvolveKB`） | 单次自评把偶然猜对的脆弱流程固化为「新学到的技能」 | 用 `pass^k` 重复一致性与分块原文门控替代单次打分作为晋升门槛 |
| 关键证据缺失或 `UNKNOWN` 被流畅总结掩盖（`Lean-4-Agent-Eval`） | 加权平均分让文采掩盖 1 分钱计算偏差或缺失的工具执行回执 | Lean 证明的必选判定优先律：任一必选项为 `FAIL`、`UNKNOWN` 或缺回执即阻断 `PASS` |

### 从三层独立原型走向自进化系统的四阶段路线

<img src="assets/profile-roadmap.png" alt="从 Stage 0（三层独立原型）到 Stage 3（受治理的自进化）的四阶段路线图" width="100%" />

| 阶段 | 里程碑 | 验收出口条件 |
| --- | --- | --- |
| **Stage 0 · 当前** | **三层独立原型** | 记忆（`EvolveMemory`）、可执行知识（`EvolveKB`）、合同化判据（`Lean-4-Agent-Eval`）各自建立可复现基线与明确证明边界。 |
| **Stage 1 · 下一步** | **统一 Trace 与 M3 真机运行器** | 打通记忆门控与 Playbook 步骤的统一 `RunTrace` 协议，让 `Lean-4-Agent-Eval` M3 对真实 Agent 执行、工具回执与交付物做端到端裁决。 |
| **Stage 2** | **闭环归因与受控提案** | 验收合同未通过项自动归因至缺失分块证据、过期 Playbook 或越界记忆，自动起草补丁并跑通历史回放门控。 |
| **Stage 3** | **受治理的自进化** | 在长期真实任务中提炼候选 `SKILL.md` 过程与记忆结构演进，仅在双独立复算、`pass^k` 稳定性与回滚不变量同时成立时准予合入。 |

---

<a id="这里不证明什么"></a>

## 这里不证明什么

- **三个仓库目前还不是一套已经跑通的线上闭环运行时。** 它们当前共享统一的设计准则与证据观，Stage 1–3 的跨仓联调尚待建设。
- **单元测试全绿不等于自然理解已经过关。** `EvolveMemory` 在 `main` 上通过 263 项测试，但 T23 持久项目事实仍存在模型复核波动，`U01–U08` 体验验收尚未通过。
- **结构化 Playbook 框架不自动优于朴素检索。** 在 `EvolveKB` 自身文档的 `2026-11-27` 实测中，补齐正文分块索引（[#20](https://github.com/2sao7sao/EvolveKB/issues/20)）与证据充分性门控之前，分块 BM25 仍然更准、更稳。
- **形式化定理只证明它写下的那一层模型。** `Lean-4-Agent-Eval` 的 11 条定理只覆盖必选判定聚合，不证明 Python 解析器、PPT 视觉质量或真实 Agent 表现。
- **所有公开原型均未做生产级加固：** 不含鉴权、多租户隔离、静态加密存储或纵向真实用户研究。

---

<a id="工作原则与视觉识别"></a>

## 工作原则与视觉识别

| 原则 | 在每个仓库里的具体落法 |
| --- | --- |
| **先能复现，再谈结论** | 每个对外引用的数字都写明命令、日期与所属 commit；未重跑的付费模型实验一律如实注明。 |
| **分层报告证据** | 确定性单测、真机多轮对话、形式化定理与人工体验验收分开记录，绝不加权揉成一个总分。 |
| **写清证明停在哪里** | 每份 README、Release 与评估报告都单列「不证明什么」，把已知短板留在台面上。 |

各仓库横幅与卡片中的薄荷围巾小企鹅（**童童 / Tongtong**）来自我的私有个人设计系统仓库（`7sao-design`）：同一套角色母版在开发者侧采用这套深墨证据配色，在陪伴型产品侧采用温暖绘本界面规范与自动化浏览器／音频验收。

- **在线文档站：** [EvolveMemory](https://2sao7sao.github.io/EvolveMemory/) · [EvolveKB](https://2sao7sao.github.io/EvolveKB/) · [Lean-4-Agent-Eval](https://2sao7sao.github.io/Lean-4-Agent-Eval/)
- **交流方式：** 请在对应主题的仓库提交 Issue；我只在 Issue 中集中回复。

<p align="center">
  <img src="assets/profile-strip.png" alt="7SAO 设计系统中的 8 组已确认童童原画姿势" width="92%" />
</p>
