# AI Sound Effects Generator Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [AI Music Generator Skill](https://github.com/beatra-ai/ai-music-generator-skill)

按镜头清单、游戏事件清单或一句话描述生成按序号命名的音效包、拟音、循环环境音与白噪音，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 描述想要的声音，生成一整套按序号命名的音效：游戏音效、转场和UI按键音效、脚步和开关门等拟音，以及可循环的环境音和最长1小时的白噪音。 |
| **底层模型** | ElevenLabs Sound Effects v3 |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。Beatra 新账号赠送 600 初始积分（不过期）。支持单次购买、不自动续费（国际站 Starter $9.90 含 17,000 积分/30 天，加量包 $5 起永不过期；中国站 ¥29 起）。仅在你明确要求该次生成或批准确认卡后才扣费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ai-sound-effects-generator`](skills/ai-sound-effects-generator) | [SKILL.md](skills/ai-sound-effects-generator/SKILL.md) | 0.1.2 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ai-sound-effects-generator) 自动发布，问题请到那里反馈。

## 安装

直接连接 Beatra 远程 MCP 服务（支持标准 MCP OAuth 浏览器登录授权，SSH/容器环境可用[设备码连接](https://docs.beatra.cn/zh/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/ai-sound-effects-generator-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
claude plugin install ai-sound-effects-generator@ai-sound-effects-generator-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
codex plugin add ai-sound-effects-generator@ai-sound-effects-generator-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
copilot plugin install ai-sound-effects-generator@ai-sound-effects-generator-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/ai-sound-effects-generator-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/ai-sound-effects-generator-skill ai-sound-effects-generator
```

也可以克隆本仓库，把 `skills/ai-sound-effects-generator` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/ai-sound-effects-generator-skill 安装 ai-sound-effects-generator skill（目录 skills/ai-sound-effects-generator），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 文本：音效清单、镜头清单、游戏事件清单，或一句话描述想要的声音 | — | — |
| **输出** | 音频：每条音效一个按序号命名的文件 | MP3、WAV、OPUS | 0.5–30 秒 |
| **输出** | 音频：环境音或白噪音，最长60分钟 | MP3、WAV | 最长 3600 秒 |
| **输出** | 文档：写明文件、内容、时长和用途的音效清单 | MD、CSV | — |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **音效生成** — 1 个模型（ElevenLabs Sound Effects v3）

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 音效生成 1（ElevenLabs Sound Effects v3）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 你能得到什么

- **每一条都是独立文件** — 一份清单有多少行，就得到多少个按序号命名的文件，直接拖进剪辑软件或游戏引擎。
- **最长60分钟的环境音** — 先做20到30秒可循环的雨声、咖啡厅、森林或白噪音，再延长到你要的时长，最长60分钟。

## 适用场景

- **短视频音效** — 转场、嗖嗖声、弹出提示和重击，给竖屏短视频和口播剪辑垫上音效。
- **游戏音效与UI音效** — 菜单点击、道具拾取、脚步、挥击、开门和每个关卡的环境循环。
- **影视动画拟音** — 不同地面的脚步声、开关门、衣物摩擦和道具声，按镜头逐条列出。
- **播客与有声剧音效** — 敲门声、手机震动、转场提示音和房间底噪，给口播和广播剧加氛围。
- **助眠与专注白噪音** — 白噪音、粉红噪音、棕噪音、雨声和森林声，时长任选，需要循环播放时可做首尾衔接的版本。

## 常见问题

### 单条音效最长多久？

单条音效0.5到30秒；环境音和白噪音可以再延长成最长60分钟的连续音频。

### 会得到什么文件？

默认MP3，也可以要 WAV 或 Opus。每个文件按序号命名，如 01_door_open.mp3，另有一份写明文件、内容、时长和用途的音效清单。

### 能一次做出一整套音效吗？

可以。给出镜头清单、游戏事件清单，或只说主题和数量，清单里每一行单独做成一个音效；只有主题时会先给出10条左右的清单供你修改。

### 能做助眠白噪音和雨声吗？

能。白噪音、粉红噪音、棕噪音、雨声、咖啡厅、森林或城市环境音都可以，时长选10分钟、1小时等，交付为一个连续的文件；需要循环播放时，可以按需做成首尾衔接的版本。

### 做出的音效可以商用吗？

可以。Beatra 的服务条款允许把生成内容用于合法用途，包括商用。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update ai-sound-effects-generator` 或 `gh skill update ai-sound-effects-generator`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/ai-sound-effects-generator?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
