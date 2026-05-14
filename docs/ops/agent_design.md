# 代理与钩子设计 (agent_design.md)

本项目沿用 `../traffic-light/` 的代理 + 钩子工作模式,核心思路:**专门化代理负责具体角色,跨代理对抗循环保障关键交付物的质量,钩子在工具调用层强制执行流程门禁**。本文档定义计算标定项目的代理角色与钩子设计种子,实际落地时随项目演进按需新建 / 调整。

## 一、设计原则(承袭 traffic-light + 本项目增强)

1. **代理 = 角色 × 触发 × I/O**:每个代理职责单一、触发条件明确、输入与输出可审计。
2. **三方并行调研**(本项目新增):任何调研类任务(选型、综述、related-work、决策依据收集)必须由 **CC(本 Claude Code 主代理)+ codex-researcher + gemini-researcher** 三方独立并行进行,主代理负责整合,差异作为整合阶段的显式问题。
3. **迭代式对抗循环**(本项目增强):高风险交付物的反方评审 **不是一次性**,而是"草拟 → 评审 → 修订 → 再评审"循环,直到 **所有评审方**(全部相关 conflictor +(若涉及调研)三位 researcher)显式输出 `VERDICT: AGREED` 才视为可交付。**草拟者(主代理)本身不发 `VERDICT:`**;主代理的工作是出 draft + 收集每轮评审 + 修订,循环终止条件由评审方的 verdict 集合判定。硬上限 5 轮,触顶则升级给用户裁决。
4. **钩子做硬门禁**:容易遗忘的流程步骤(覆盖率检查、知识图谱更新)由 `.claude/hooks/` 在 `PreToolUse` / `PostToolUse` 阶段强制触发,避免人为漏检。
5. **per-machine 配置**:`.claude/` 整个目录(代理、钩子、settings.json)gitignored,设计文档(本文件)入仓,实现 = 本机配置,文档 = 团队共识。

## 二、代理角色(种子清单)

### 直接复用 traffic-light(职责与提示词只需小幅适配)

| 代理 | 职责 | 触发条件 | I/O |
|---|---|---|---|
| `codex-plan-conflictor` | 计划反方评审,封装 `codex-companion.mjs` (GPT-5.5),输出结构化批评(计划摘要 → 反方发现 → 遗漏的替代方案 → 隐藏风险 → 决策规则漏洞 → 总体判定) | `ExitPlanMode` 之前(非琐碎计划) | 输入:计划 markdown;输出:批评 markdown |
| `codex-report-conflictor` | 轮次报告反方评审 | `docs/reports/phase_*.md` 提交前 | 输入:报告草稿;输出:批评 markdown |
| `codex-review-conflictor` | 代码变更反方评审,在 `superpowers:code-reviewer` 之后做第二意见 | 关键代码变更合入前 | 输入:diff + 上下文;输出:批评 markdown |
| `codex-pm-planner` | PM 视角的中长期规划 | 范围锁定 / carry-forward 规划 | 输入:当前状态 + 历史报告;输出:规划草案 |
| `doc-manager` | docs/ 结构维护、索引刷新、归档迁移 | docs/ 重构 | 输入:目录现状;输出:迁移建议 + diff |
| `script-maintainer` | `scripts/` 下脚本的维护 | 脚本修复 / 重构 | 输入:脚本现状;输出:diff + 测试结果 |
| `report-codex-collaborator` | 报告关键决策章节的 Codex 协作合成(决策综合,**非**调研) | 报告关键章节起草 | 输入:证据 + 待决问题;输出:章节草稿 |

### 调研三方并行(每次调研都同时跑这三个,本项目设计语言核心)

| 代理 | 引擎 / 模型 | 职责 | I/O |
|---|---|---|---|
| **CC researcher** | 本 Claude Code 主代理(Claude Opus / Sonnet 当前会话) | 用 `WebSearch` / `WebFetch` / 本地代码 + 文档检索做调研;熟悉本项目上下文,擅长把调研落到具体 round 决策。 | 输入:调研问题 + 上下文;输出:独立调研 markdown(含引用) |
| `codex-researcher` | Codex 通过 `codex-companion.mjs`(GPT-5.5 系列;**只读** `--write` 关闭) | 异种模型的独立视角,主跑文献综述 / 工具选型的网搜与综合;不持有本项目上下文,需在 prompt 中显式注入。 | 同上 |
| `gemini-researcher` | Gemini CLI,固定到 `gemini-3.1-pro-preview`(当前 SOTA,2026-02-19 起,1M token 上下文,见 [Google 公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-pro/);先前 `gemini-3-pro-preview` 已于 2026-03-09 下线) | 主跑 related-work 类调研、跨模态(图 / 视频 / PDF)证据收集。 | 同上 |

**并行 + 整合协议**:任何调研任务由主代理(CC)拆出独立提示词,**同一时间(单条消息内并行)** 分派 codex-researcher 与 gemini-researcher,自己也跑一份。三份输出回收后,主代理整合为统一草稿,**显式列出三方分歧**(谁说什么、为什么不同),分歧逐项裁决,留下证据链。整合稿才进入下游的迭代对抗循环。

### 标定项目专属代理(新增)

| 代理 | 职责 | 触发条件 | I/O |
|---|---|---|---|
| `calibration-reviewer`(替代 traffic-light 的 `demo-reviewer`) | 评审 `runs/<sub_problem>/<run_id>/` 工件:残差图、矩阵合理性、与基线对比。维护持久化 ledger(`runs/_review/ledger.json`),记录(run_id × sub_problem × verdict × 复核时间)。具备 never / stale / current 三态识别(工件 mtime / size 与 ledger 比对) | 标定运行完成后 / phase 报告写入前 | 输入:run 目录路径列表;输出:per-run 评审笔记 + 滚动摘要 + ledger 更新 |
| `oss-tool-vetter`(新角色,与 OSS-first 原则配套) | 给定一个标定子问题,**调用调研三方并行协议**得到候选表;再加上许可证 / 维护状态 / 社区信号 / 兼容性(ROS 版本、Python 版本、aarch64 支持等)的二次审计;输出选型建议表。 | 进入一个新子问题前 / OSS 工具换代 | 输入:子问题描述 + 约束;输出:候选表 + 推荐 + 备选 + 风险 |

## 三、钩子设计

### 直接复用

#### `.claude/hooks/graphify_auto_update.py`(PostToolUse)

在每次 Write/Edit/MultiEdit 命中代码文件(`.py` / `.cpp` / `.cc` / `.h` / `.hpp` / `.c` / `.sh`)后,异步触发 `graphify update .` 刷新 AST + 推断边。30s 超时,`.graphifyignore` 不存在则跳过(防止意外吸入数据集)。完整重抽取仍走 `/graphify` skill。

#### Bash 工具的 graphify 上下文提醒(PreToolUse)

`grep` / `find` / `search` 类命令调用前,若 `graphify-out/graph.json` 存在,提醒 Claude 先读 `graphify-out/GRAPH_REPORT.md` 看 god nodes 再做原始文件搜索。

### 标定项目专属钩子

#### `.claude/hooks/check_calibration_coverage.py`(PreToolUse)

类比 traffic-light 的 `check_demo_coverage.py`,对 `docs/reports/phase_*.md` 的 Write/Edit 做门禁:当 `runs/_review/ledger.json` 存在 never / stale 状态的 `(sub_problem × run_id)` 时阻断。被阻断的应对路径:

1. 把按子问题分组的 never/stale/current 表面呈现给用户;
2. 让用户对每组做"现在评审 vs 推迟"决定;
3. 分派 `calibration-reviewer` 处理选中的 never / stale 路径;
4. 重试 Write —— 钩子用更新后的 ledger 重算。

**绕过审计**:`runs/_review/.gate_override` 一次性 sentinel,**消耗后必须**追加一行到 `runs/_review/bypass_log.csv`(timestamp, who, deliverable, deferred_groups, reason);phase 报告的 coverage-gaps 章节必须列出所有 deferral。审计日志入仓 review。

**触发条件**:**从第一个 calibration run 起立即启用** —— ledger schema 最小版本即可(单条目也是合法 ledger);R0 第一份内参试跑就走完"运行 → ledger 写入 → reviewer 评审 → ledger 状态变 current → 报告解锁"完整流程,验证流水线。**禁止**以"先攒几次再上线门禁"为理由推迟,因为最早期的工件是经验最少 / 错误风险最大的工件,正需要门禁保护。

## 四、迭代式对抗循环(本项目核心机制)

**关键原则:循环到所有参与代理都明确同意,而不是一次评审就结束。**

### 通用循环结构

```
[阶段 0] 调研(若适用)
  └─ 三方并行:CC researcher ∥ codex-researcher ∥ gemini-researcher
     → 主代理整合 + 显式列出三方分歧 + 裁决

[阶段 1] 草拟
  └─ 主代理基于整合调研写出 v0 draft

[阶段 2] 迭代对抗(本阶段是循环体,最多 5 轮)
  while True:
      → 相关 conflictor 评审(plan / report / review,可并行多人)
      → 每位 conflictor 末尾给出明确判定:`VERDICT: AGREED` 或 `VERDICT: REVISE — <理由列表>`
      if 所有 conflictor 都 AGREED:
          break    # 进入阶段 3
      else:
          → 主代理按 REVISE 理由修订 → v(n+1)
          → 进入下一轮再评审

      if 轮次 ≥ 5:
          → 升级给用户:列出残余分歧 + 主代理观点 + 各 conflictor 立场,请用户裁决

[阶段 3] researchers 复核(仅调研类任务)
  └─ 把通过对抗的最终稿回送三位 researcher,确认本人原始调研未被错误引用 / 误解
     → 任一 researcher 仍有具体问题 → 退回阶段 1 重新整改(算新一轮迭代)
     → 全部 AGREED → 交付

[阶段 4] 交付
  └─ 主代理把交付物提交用户审阅
```

`VERDICT:` 行是结构化标记,主代理用正则匹配判断循环终止条件,而不是靠人工解读语气。Conflictor agent 的 system prompt 必须在末尾强制要求 `VERDICT: AGREED|REVISE` 单行输出。

### 各类高风险交付物的迭代对抗映射

| 交付物 | 阶段 0 调研 | 阶段 2 conflictor 参与方 | 阶段 3 researcher 复核 |
|---|---|---|---|
| 非琐碎计划(round 范围、决策规则、架构) | ✅(决策需要外部依据) | `codex-plan-conflictor` | ✅(若有调研) |
| 轮次报告(`docs/reports/phase_*.md`) | ✅(related-work / 选型回顾) | `codex-report-conflictor` | ✅ |
| 关键代码变更(标定主路径、外参发布) | 通常 ❌ | `superpowers:code-reviewer` **+** `codex-review-conflictor`(两者**都**需 AGREED) | ❌ |
| OSS 工具选型(`oss-tool-vetter` 输出) | ✅(此即调研本身) | `codex-plan-conflictor`(把选型当作微计划评审) | ✅ |
| 琐碎 / docs-only 变更 | ❌ | 跳过 | ❌ |

### 循环边界情况与终止细则

**1. 不可用代理(timeout / crash / 网络失败)**

任一参与代理在一轮内未返回:
- 重试 1 次,带"上轮主代理修订要点"为前置上下文。
- 仍失败 → 当轮该代理记为 `UNAVAILABLE`,**不**等同于 AGREED;循环可在剩余代理 AGREED 时**暂停**(不交付),记入升级队列,等待用户裁决是否豁免该代理或重排。

**2. Researcher 异议范围(本项目核心规则)**

阶段 3 的 researcher 复核**只判定一件事**:"最终稿是否忠实引用了我此前的调研?"
- 是 → `VERDICT: AGREED`(即使 researcher 个人不同意主代理的最终结论)。
- 否(被错引 / 被遗漏关键证据 / 被曲解)→ `VERDICT: REVISE — <被错引点>`,**且必须**指向具体调研段落。
- Researcher **无权**否决最终结论本身(那是 conflictor + 用户的职责);否则任何研究分歧都会卡死循环。

**3. 阶段 3 → 阶段 1 回退的计数**

阶段 3 researcher 给出 REVISE 引发的回退算**新一轮循环**(不是免费修订),计入 5 轮上限。理由:阶段 3 的反馈往往触发实质改动(改证据引用 → 改论证 → 改结论),conflictor 必须重新评审。

**4. AGREED 的最小有效内容**

Conflictor / researcher 输出 `VERDICT: AGREED` 必须**附带至少一行说明** —— 验证过的关键点、仍存在的 MINOR(非阻塞)备注、或"无异议"明文。**空 AGREED**(只有 `VERDICT:` 一行)视为格式违例,等同 REVISE,要求重发。

**5. 同一类反复发现的诊断**

同一 conflictor 在 ≥3 轮中持续返回同一类 REVISE 理由,可能原因:
- 主代理理解偏差 → 在下一版主代理回复中**明确**复述 conflictor 立场再修订,验证理解一致。
- 真实的开放分歧(无客观对错)→ 升级。
- Conflictor 提示词偏激 / 标准过严 → 在升级中标注,允许用户调整 conflictor 配置后重启循环(轮次清零)。

**6. 5 轮触顶升级模板**

```
ROUND_5_ESCALATION:
- Deliverable: <name + path>
- Round history (per round, per agent): <verdict log>
- Open disputes (after 5 rounds):
  1. [agent X] 立场: ... | 主代理立场: ... | 客观依据: ... | 第几轮起反复出现
  2. ...
- Unavailable agents (if any): <list + retry attempts>
- Recommendation: <accept residual MINOR / accept w/ user override / pause for tool fix / restart with adjusted conflictor prompt>
- Awaiting user decision.
```

**7. 严格禁止的"作弊"模式**

- ❌ 主代理在修订中悄悄删去 conflictor 反对的章节(必须明文回应,**采纳** 或 **拒绝并给理由**)。
- ❌ 修改 conflictor agent 定义以让其更容易 AGREED(配置变更必须事后记入 `docs/ops/` 改进项)。
- ❌ 用第二个 conflictor 凌驾于第一个的 REVISE 之上("一票否决"原则:任一 conflictor REVISE 即视为整体 REVISE)。

## 五、代理选型协议

非琐碎工作分派前,**先读本文档**找匹配代理角色 → 找不到再考虑临时任务化处理 → 若发现高频缺口,**新建专门代理**入本文档下一版。

新代理的 `.md` 定义(在本机 `.claude/agents/<name>.md`)需包含:role 描述、明确的触发条件、工具白名单、I/O 约定、(若适用)与其他代理的协作边界。

## 六、和 traffic-light 的代理实现共享 / 隔离

- **可直接复用**:`codex-*-conflictor`、`doc-manager`、`script-maintainer` —— 代理 `.md` 内容几乎一致,只需把项目名 traffic-light 换成 calibration。建议本机直接 `cp ../traffic-light/.claude/agents/<name>.md ./.claude/agents/`。**注意**:复用时必须在 conflictor 提示词末尾追加 `VERDICT: AGREED|REVISE` 强制输出格式(traffic-light 原版可能未强制)。
- **需要适配**:`codex-pm-planner`、`report-codex-collaborator` —— 项目领域不同,提示词与上下文示例需要重写。
- **独立新建**:`codex-researcher`、`gemini-researcher`、`calibration-reviewer`、`oss-tool-vetter` —— 调研三方并行的两个引擎侧 + 标定专属角色。其中 `gemini-researcher` 必须固定模型为 `gemini-3.1-pro-preview`(或后续 GA 版本)。
- **钩子 `.py` 文件**:`graphify_auto_update.py` 可直接复制;`check_calibration_coverage.py` 需要参考 `check_demo_coverage.py` 改造 ledger schema 与匹配规则。

## 七、Round 0 待办

1. 把 traffic-light 的复用代理与钩子 copy + 改名到本项目 `.claude/`(per-machine,本机操作,不入仓)。复制时给每个 `codex-*-conflictor.md` 提示词末尾追加 `VERDICT:` 强制输出格式。
2. 新建 `codex-researcher.md`、`gemini-researcher.md` 两个调研代理定义(`gemini-researcher` 锁定 `gemini-3.1-pro-preview` 模型)。
3. 实现 `oss-tool-vetter` 代理定义 —— 内部调用调研三方并行协议。先用一次"相机内参工厂读取方法选型 / 验证工具选型"做试跑,验证三方并行 + 整合 + 迭代对抗的完整流程。
4. **在第一个标定 run 之前**实现 `calibration-reviewer` 代理(最小版)+ `check_calibration_coverage.py` 钩子(最小 ledger schema)—— 与 §三 / 上文 §一 设计原则 3 一致(门禁从 run #1 启用)。最小 ledger schema 接受单条目;后续 run 再丰富字段 / 索引 / 自动化。
5. 验证迭代对抗在实际任务上的轮次分布 —— 多数任务期望 1-2 轮收敛;若 >3 轮成为常态,检查是 conflictor 提示词太严还是主代理草拟质量太低,记入 ops 改进项。
