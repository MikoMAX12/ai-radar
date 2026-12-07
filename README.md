# AI 开源项目雷达 · 本周收藏

> 整理日期：2026-12-02（周三）
> 数据来源：GitHub 官方 API 核实的真实 Star 数；「周涨星」来自多个第三方热度榜（aitujian / kaiyuanbang / findarepo / githubrepo.cloud），各榜口径不同，仅看趋势。

---

## 一、与视频 / 声音产线直接相关（重点关注）

| 项目 | 真实 Star | 是什么 | 与我的关系 |
|---|---|---|---|
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | 121,731 | 全本地的 ElevenLabs 替代：声音克隆、声音设计、视频配音、转录、有声书，646 语言，桌面 App，AGPL-3.0 | 和自搭的 GPT-SoVITS 方案做 A/B；周涨 4.2k |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | 13,613 | 给 Agent 装本地剪辑器：41 个 FFmpeg 工具 + MCP server，剪完自检（时长/分辨率/LUFS），MIT。`npx ffmpeg-skill` 安装 | 可替代手工拼的 build_ep6.py 剪辑/混音流程 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 94,562 | HeyGen 开源 AI 视频编辑器：写 HTML → 渲染 MP4，Apache-2.0 | 做片头/图文动效/字幕视频的新路子；周涨 4.5k |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 24,067 | 99 种「代码写的电影风格」工具箱，每种 = 风格 prompt + demo 片 | 给 H3 / LTX 镜头找风格参考；周涨 3.0k |
| [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 85,062 | 自称首个开源 agentic 视频生产系统：12 条产线、100+ 工具、700+ skill 文件 | 名字与本地 `OpenMontage` 工程目录相同，值得核对是否同源 |

## 二、Agent Skills 生态爆款（本周增速榜前列几乎被 skill 包占满）

| 项目 | 真实 Star | 周涨星 | 是什么 |
|---|---|---|---|
| [stablyai/orca](https://github.com/stablyai/orca) | 151,133 | +13k | 用自己的订阅（Claude Code / Codex / Grok）跑一支 agent 舰队，桌面/手机/远程可控 |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | 290,085 | +5.9k | 「Everything is a Plugin」，DeepSeek 插件化 agent 框架 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 337,675 | +7.4k | 工程师实用 skills 集（Grill / Improve Codebase Architecture），安装量百万级 |
| [obra/superpowers](https://github.com/obra/superpowers) | 331,148 | +5.2k | agentic skills 框架 + 软件开发方法论（含 Systematic Debugging） |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 32,576 | +10k | 安全测试技能包：85 skills / 16 斜杠命令 / 681 漏洞模式 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | — | +9.3k | 从任意电脑/手机控制 Claude Code、Codex |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | 77,000 | +5.3k | 52 种图示设计 skill，自包含 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 15,377 | +2.6k | 配合 Stitch MCP 的 Agent Skills 库，兼容 Claude Code / Gemini CLI / Cursor |

## 三、本周其他值得关注

- **Ebony-Vinyl/dsh-our-free-model**（+1.1k/日）：dsh 插件，免登录免 API Key 用 DeepSeek V4.1 Flash、Kimi K3 等前沿模型
- **affaan-m/ECC**（314k）：给 coding agent 加 skills / memory / research-first 工作流
- **morluto/rea**（+1.8k/日）：用 agent 逆向任何东西（原生二进制 / JS / Electron / .NET）
- **backnotprop/plannotator**（+1.2k/周）：agent 工作的规划/标注/评审协作工作区

---

## 趋势小结

本周 GitHub 增速榜几乎被 **Agent Skills 标准**相关项目占满——skill 包、agent 编排工具、skill 框架是绝对主线。视频/声音方向里 **VoiceStudio** 最突出（本地化 + 全功能 + 646 语言），**hyperframes** 的「HTML → MP4」是做图文视频的新思路。

## 待办

- [ ] 装 VoiceStudio 到渲染机，与 GPT-SoVITS 做语气 A/B
- [ ] 试 ffmpeg-skill 替代手工剪辑脚本
- [ ] 核对 OpenMontageInc/OpenMontage 与本地工程是否同源
