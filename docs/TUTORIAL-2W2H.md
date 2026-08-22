# ai-native-helpdesk · 使用教程（2W2H）

> 面向使用者（AI Agent / 人）。安装细节见 [TUTORIAL.md](TUTORIAL.md)，本文只讲"这是什么、为什么用、怎么用、要多少投入"。

## What（这是什么）

**ai-native-helpdesk 是一个面向 AI／Agent／OpenClaw 社区的 Helpdesk Skill 导航中心。**

它自己不存答案、不直接处理问题，只做 4 件事：**守门、判模、路由、交接**。

- **守门**：每次必做的安全检查（安全红线 → 隐私 → 不可逆操作 → 动态事实 → 个人信息）
- **判模**：判断你当前最需要什么（诊断／澄清／查事实／因果分析／行动）
- **路由**：把问题交给对应的子 skill 处理
- **交接**：处理完给 1 个最小下一步，你追问时重新路由

装好是一个包、7 个 skill：

| Skill | 干什么 | 什么时候用 |
|---|---|---|
| **ai-native-helpdesk**（主入口） | 守门、判模、路由 | 不知道该问谁、什么问题都从这里进 |
| aihd-diagnosis | 识别"做不动／拖延／反复换方向"等心理动机信号 | 情绪宣泄、行动卡点带心理特征 |
| aihd-good-question | 收敛式追问，问出关键缺失事实 | 缺一个会改变答案的关键信息 |
| aihd-knowledge | 从公开知识库检索真实历史处理经验 | 查"以前怎么处理过、怎么配置、怎么避坑" |
| aihd-thinking | 候选解释 + 验证设计（draft，用户验收） | 问"为什么／怎么回事／是不是 X" |
| aihd-action | 给"可观察、可回滚"的最小下一步 | 知道该做但做不动、要下一步 |
| aihd-safety | 守门红线处理参考（非路由目标） | 触发安全红线时按规则承接／转介／暂停 |

## Why（为什么要用它）

三个痛点，它各给一个解：

1. **不知道该问谁** → 薄入口：所有 AI／Agent／OpenClaw 问题直接丢进来，它判模后路由。
2. **AI 乱答、编造经验** → 知识路由：默认从公开知识库 `ai-native-knowledge-base` 检索原始对话摘录（BM25 是一种关键词相关度检索算法，按词匹配打分排序），**HIT 才带来源回答，MISS 就如实说不知道**，不用模型记忆冒充。
3. **安全边界没人守** → 每次必做守门：安全 > 隐私 > 不可逆 > 动态事实 > 个人信息，红线直接按规则处理，不路由。

一句话：**它是入口和守门人，不是答案库。** 好处是问题不会被错误分类、不会被编造经验带偏、危险操作不会被直接执行。

## How（怎么用，三步）

### 第 1 步：安装（约 1 分钟，含首次下载通常不到 10 分钟）

```bash
# 方式 A：行业标准 skills CLI（推荐，自动适配宿主）
npx -y skills add hou-152/ai-native-helpdesk -g --all
```

> ⚠️ 方式 A 说明：`-g --all` 会把 7 个 skill 写入由 skills CLI 为当前宿主选择的全局 Skill 目录，可能覆盖同名既有 profile，安装器会提示安全评估（当前 ai-native-helpdesk 为 Med Risk），请先读提示再确认。方式 A 主要注册 Skill 定义（SKILL.md），**不含运行脚本和完整文档**——需要 `verify`/卸载/回滚或查看安装文档时，用方式 B 或去仓库看 `docs/TUTORIAL.md`。

```bash
# 方式 B：自建可逆安装器（显式路径，可验证/卸载/回滚）
npx --yes github:hou-152/ai-native-helpdesk install \
  --target "/absolute/path/to/installed-skill" \
  --state "/absolute/path/to/private-control/aihd-state.json"
```

> ⚠️ 方式 B 说明：先把 `/absolute/path/to/...` 替换成你机器上的真实绝对路径，并提前创建 state 的父目录（如 `mkdir -p /absolute/path/to/private-control`），否则首次安装会返回 `STATE_PARENT_UNSAFE`。重复安装到同一 target 时若提示 `STATE_ALREADY_EXISTS`，换一个 state 路径即可。

前置要求：Node.js ≥ 20；`$dbs-knowledge`（可选增强，私域回读时才需要）。

### 第 2 步：绑定知识源（默认公开库，clone 即用）

```bash
git clone https://github.com/hou-152/ai-native-knowledge-base.git
```

把知识库在本机的路径告诉 skill 即可。不需要私域根目录或读取授权。私域回读是可选增强，需要显式授权 + `SOURCE_OF_TRUTH.md` 可读。

> 📌 已知限制（v1.2.0）：知识库候选池文件（`candidates-clean.jsonl`，约 1415 条/5MB）字段是中文（`id、原文摘录、引用、lifecycle、问题`），检索脚本按行读取；全量文件直接传入会超出命令行参数上限（报 `argument list too long`），需分批传入（当前单次约 250 条）。命中结果的来源字段目前以记录 id + 摘录呈现，引用字段为对象时脚本透传为 `null`（已知限制，后续版本改进）。

### 第 3 步：直接问

不用记命令、不用判断该用哪个模块，直接说问题：

> "怎样让 OpenClaw Agent 形成受控自迭代闭环？"
> "我反复想做又做不动，怎么办？"
> "社区以前怎么处理过类似的问题？"

它会守门 → 判模 → 路由 → 子 skill 处理 → 给你 1 个最小下一步。

> 💡 怎么问：如果你在用 AI 助手（如 OpenClaw、Claude Code），装好后直接在你的助手会话里问即可；如果你是纯人用户，把问题说给你的 AI 助手，让它调用 skill 处理。

**查询结果五种状态：**

| 结果 | 含义 | 你该做什么 |
|---|---|---|
| `HIT` | 知识库命中（带记录 id 与摘录） | 基于摘录的回答 + 1 个最小下一步 |
| `MISS` | 没有可复核候选 | 要么低风险最小实验，要么如实说不知道 |
| `SOURCE_UNAVAILABLE` | 知识库／Skill／权限不可用 | 回第 2 步检查 |
| `HOLD` | 完整性门未通过 | 检查知识库完整性收据（当前公开库未附带收据文件，正常不触发） |
| `UNKNOWN`/`INVALID_INPUT` | 空查询或输入不合法 | 换个问法重新提问 |

## How much（投入与产出）

| 维度 | 预期 |
|---|---|
| **时间** | 安装约 1 分钟（首次 npx 下载除外）；之后即用，无学习成本（不需要记命令） |
| **前置** | Node.js ≥ 20；知识库 clone（公开库即可） |
| **产出** | ① 每次必做的安全守门 ② 正确分类的路由 ③ 带记录 id 的真实经验摘录（不编造）④ 1 个可观察可回滚的最小下一步 |
| **验证** | 仓库 CI 持续检查 Skill 布局、脚本安全门、测试套件和发布打包；当前结果以对应提交的 GitHub checks 为准 |
| **边界** | 机器验证和代码审查只证明各自覆盖的机制，不等于真实用户效果；产品验证需另行记录和验收 |
| **你的成本** | 唯一要做的事：**验收**。thinking 的结论是 draft（草稿结论，不替你下判断）；action 的下一步你做之前先确认可回滚 |

## 常见问题

**Q：装完怎么确认没问题？**
方式 B：运行 `node "<target>/scripts/manage-install.mjs" verify --target "<target>" --state "<state>"`，返回 `VERIFIED / OK` 即安装正确。方式 A：安装产物不含运行脚本，无法本机 verify，以仓库 GitHub checks 为准。`node --test` 需要在**仓库源码树内**运行才有 21 项测试，安装产物里没有测试。

**Q：问空了／问错了／材料不对怎么办？**
空查询返回 `UNKNOWN`，输入不合法返回 `INVALID_INPUT`，语料格式不对返回 `CORPUS_RECORD_INVALID`——这些都是 fail-closed 的明确状态，换个问法或按第 2 步检查语料即可，不会静默出错。

**Q：装好后下一步做什么？**
把知识库路径告诉你的 AI 助手（或按第 2 步绑定），然后直接问第 3 步的问题清单验证 `HIT`；之后按 How much 的"验收"原则使用：thinking 的结论当草稿、action 的下一步先确认可回滚再执行。

**Q：它是不是什么都知道？**
不是。它查知识库，查不到就 MISS／UNKNOWN，不编造。私域内容需要显式授权才能回读。

**Q：会直接执行危险操作吗？**
不会。守门强制检查，安全红线直接按规则承接／转介／暂停确认，不可逆操作先暂停确认。

**Q：和 dbskill 什么关系？**
`$dbs-knowledge` 是外部 Agent Skill 合同（上游 dontbesilent2025/dbskill），不随本包复制；是私域回读的可选依赖，不是必需。
