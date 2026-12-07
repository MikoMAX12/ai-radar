# AI 开源项目雷达 · 持续更新

> 本文件按周更新。**总 Star 均为 GitHub API 实测值**（2026-12-07 核实），第三方榜单的「周涨星」各榜口径不同，仅看趋势、不作精确引用。
> 数据来源：GitHub API（连接器实测） + GitHubRepo / AI 图鉴 / VibeCodes / Mulianju / 腾讯云周报 / AgentLens / Product Hunt 周报交叉比对。

---

## 本周更新 · 2026-12-07（第 2 期）

本周主线：**Agent Skills 契约化**、**免费 LLM 聚合**、**本地优先 AI 剪辑**。和上期（12-02）相比，社交数据检索、免费大模型网关、视频剪辑工具是本周新冒头的三条线。

### 一、与我的视频 / 声音产线直接相关（重点关注）

| 项目 | 实测 Star | 是什么 | 与我的关系 / 周热度 |
|---|---|---|---|
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 22,920 | 开源版 OpusClip：本地优先 AI 剪辑 + MCP server，长视频一键切短视频，自动出字幕/封面/发布文案，适配抖音/小红书/TikTok/Reels/Shorts | 和我手工写的 `build_ep6.py` 是同类；值得试它的自动切分档。周涨约 +4.7k |
| [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) | 63,182 | 87 家免费 LLM 供应商、1,313 个模型端点、100 亿 token/月，统一 `/v1` 接口 + 智能路由 + 自动故障转移 + 密钥加密（仅限个人实验） | 可当作 GPT-SoVITS / 分镜 prompt 的免密钥模型网关做 A/B。周涨约 +6.1k |
| [jordan-gibbs/hyperresearch](https://github.com/jordan-gibbs/hyperresearch) | 5,291 | 把 Claude Code / Codex 变成 Deep Research Agent，把检索结果沉淀成可持续增长的 wiki，带 MCP | 做「每集资料/对标剧研究」的自动化知识库。今日涨约 +301 |
| [n8n-io/nod](https://github.com/n8n-io/nod) | 7,061 | n8n 出品的开源个人 agent，自带一台电脑，能在真实网页上跑腿（追发票、备会议、取消试用），行动前先征询，本地跑、自选模型 | 本地优先 + 人在环确认，可参考它的 approval 设计。周涨约 +2.7k |

### 二、Agent Skills 生态（本周绝对主线）

| 项目 | 实测 Star | 是什么 | 周热度 |
|---|---|---|---|
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 206,392 | 让编码 agent 像「屋里最懒的资深开发」：最好的代码是没写的代码（YAGNI） | 今日涨约 +5.4k |
| [anthropics/skills](https://github.com/anthropics/skills) | 205,400 | Anthropic 官方 Agent Skills 示例仓库，规范/模板/多类示例 | 30 日涨约 +16.9k |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 136,525 | 各品牌设计系统分析出的 DESIGN.md 合集，丢进项目让 agent 生成匹配 UI | 今日涨约 +6.1k |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 81,770 | Agent 社交搜索引擎：跨 Reddit/X/YouTube/TikTok/HN/Polymarket 等 15+ 源研究某话题近 30 天口碑 | 周涨约 +4.6k |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 71,671 | 让所有软件变成 Agent 原生，附 CLI-Hub 市集 | 周涨约 +4.2k |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | 17,490 | Jane Street 的 agent skills | 增速快（近 1 月新建） |

### 三、其他值得关注

- [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)（33,896★，Go）：AI 自主渗透测试系统，自托管、模型无关、证据支撑，AGPL-3.0。本周 agent 类涨星第一（约 +8.7k）。
- [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver)（7,498★，Rust）：100% Rust 洁净室实现的 NVIDIA 开源驱动（CUDA/桌面/游戏），本周 HN 热议，7 日涨约 +6.9k。
- **Product Hunt 本周**：Hub（同时管 Claude Code 与 Codex 会话）、Voice Cursor（语音操作电脑）、Wizstar R1（低成本产产品短片）上榜；agent 从「回答」转向「可验证地完成一段工作」。

### 四、核实说明（避免踩坑）

- `p-e-w/heretic`（46,213★）仓库已 **归档 archived**，本周虽在榜但不建议投入。
- `jub0t/Concat`（Rust 视频编辑器）在 GitHub API 搜不到对应仓库，疑为榜单笔误，暂不收录。
- 第三方榜单广泛引用的 VoiceStudio「121,731★」、mattpocock/skills「337,675★」等数字口径混乱；本期只保留 GitHub API 实测值，上期数字不作精确引用。

---

## 上期存档 · 2026-12-02（第 1 期）

### 视频 / 声音产线
| 项目 | 是什么 | 与我的关系 |
|---|---|---|
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 全本地 ElevenLabs 替代：声音克隆/设计/配音/转录/有声书，646 语言，桌面 App，AGPL-3.0 | 和自搭 GPT-SoVITS 做语气 A/B |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | 给 Agent 装本地剪辑器：41 个 FFmpeg 工具 + MCP server，剪完自检，MIT | 可替代手工拼的 `build_ep6.py` 剪辑/混音流程 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | HeyGen 开源 AI 视频编辑器：写 HTML → 渲染 MP4，Apache-2.0 | 做片头/图文动效/字幕视频 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 99 种「代码写的电影风格」工具箱，每种 = 风格 prompt + demo 片 | 给 H3 / LTX 镜头找风格参考 |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 开源 agentic 视频生产系统：12 条产线、100+ 工具、700+ skill | 名字与本地工程目录相同，待核对是否同源 |

### Agent Skills 爆款
- [stablyai/orca](https://github.com/stablyai/orca) — 用自己的订阅跑一支 agent 舰队，桌面/手机/远程
- [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) — Everything is a Plugin
- [mattpocock/skills](https://github.com/mattpocock/skills) — 工程师实用 skills 集
- [obra/superpowers](https://github.com/obra/superpowers) — agentic skills 框架 + 软件开发方法论
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) — 安全测试技能包，85 skills/681 漏洞模式
- [pingdotgg/t3code](https://github.com/pingdotgg/t3code) — 从任意设备控制 Claude Code、Codex
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) — 52 种图示设计 skill
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) — 配合 Stitch MCP 的 Agent Skills 库

---

## 趋势小结（截至 12-07）

连续两周，GitHub 增速榜被 **Agent Skills 标准 / 技能包 / agent 编排** 占据，且从「会生成」转向「能力有契约、可审查、需授权」：nod 的 approval 前置、ARTEX 的证据化输出、Claude-BugHunter 的范围门控都是体现。视频方向本周的新信号是 **本地优先剪辑（AutoClip）+ 免费模型网关（freellmapi）**，正好对我现在的产线有直接替代/补位价值。

## 待办

- [ ] 试 AutoClip 的自动切分档，与 `build_ep6.py` 对比
- [ ] 装 VoiceStudio 到渲染机，与 GPT-SoVITS 做语气 A/B
- [ ] 用 freellmapi 做分镜/台词 prompt 的免密钥模型 A/B
- [ ] 试 ffmpeg-skill 替代手工剪辑脚本
- [ ] 核对 OpenMontageInc/OpenMontage 与本地工程是否同源
