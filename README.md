# AI Sound Effects Generator Skill

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

> 👉 See also [AI Music Generator Skill](https://github.com/beatra-ai/ai-music-generator-skill)

Turn a cue list, shot list, or game event list into named sound effects, foley, loopable ambience, and white noise beds, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Describe the sounds you need and get a named set of sound effects: UI clicks, whooshes, foley, game SFX, loopable ambience, and white noise beds up to an hour. |
| **Models** | ElevenLabs Sound Effects v3 |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. New Beatra accounts include 600 starter credits (no card required, non-expiring). One-time purchases with no auto-renewal: Starter $9.90 (17,000 credits, 30 days) or non-expiring top-up packs from $5 (7,500 credits). Paid steps run only when you ask for that render or approve its price card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ai-sound-effects-generator`](skills/ai-sound-effects-generator) | [SKILL.md](skills/ai-sound-effects-generator/SKILL.md) | 0.1.2 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ai-sound-effects-generator). Report issues there.

## Install

Connect Beatra's remote MCP server directly (browser sign-in with standard MCP OAuth, or [device authorization](https://docs.beatra.ai/en/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill) on SSH/containers):

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/ai-sound-effects-generator-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
claude plugin install ai-sound-effects-generator@ai-sound-effects-generator-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
codex plugin add ai-sound-effects-generator@ai-sound-effects-generator-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
copilot plugin install ai-sound-effects-generator@ai-sound-effects-generator-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/ai-sound-effects-generator-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/ai-sound-effects-generator-skill ai-sound-effects-generator
```

Or clone this repository and copy `skills/ai-sound-effects-generator` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the ai-sound-effects-generator skill from https://github.com/beatra-ai/ai-sound-effects-generator-skill (folder skills/ai-sound-effects-generator), then follow its SKILL.md to connect my Beatra account.
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Text — Cue list, shot list, game event list, or one sentence describing the sound | — | — |
| **Output** | Audio — One numbered sound effect file per cue | MP3, WAV, OPUS | 0.5–30 s |
| **Output** | Audio — Ambience or white-noise bed, up to 60 minutes | MP3, WAV | up to 3600 s |
| **Output** | Document — Cue sheet with file, cue, length, and use | MD, CSV | — |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Sound effects** — 1 model (ElevenLabs Sound Effects v3)

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Sound effects 1 (ElevenLabs Sound Effects v3) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **Every cue is its own file** — A cue list of any length becomes one numbered file per line, such as 01_door_open.mp3, ready for an editor or a game engine.
- **Beds as long as you need** — Start from a short loopable rain, cafe, forest, or white-noise base, then get a continuous bed of the length you need, up to 60 minutes.

## Use cases

- **Short-video sound effects** — Whooshes, transitions, pops, hits, and UI clicks for edits and vertical video.
- **Game sound effects and UI sounds** — Menu clicks, pickups, footsteps, swings, doors, and an ambient loop for each level.
- **Film and animation foley** — Footsteps on different surfaces, doors, cloth movement, and props, listed by shot.
- **Podcast and audio-drama effects** — Door knocks, phone buzzes, stingers, and room tone for spoken-word productions.
- **Sleep and focus sound beds** — White, pink, or brown noise and rain or forest beds at the length you pick.

## FAQ

### How long can each sound effect be?

Each effect runs 0.5 to 30 seconds. Ambience and white-noise beds can then be extended to any length up to 60 minutes.

### What files do I get?

MP3 by default, or WAV or Opus when you ask. Every file has a numbered name such as 01_door_open.mp3, and a cue sheet lists the file, cue, length, and use.

### Can I make a whole pack from one list?

Yes. Give a shot list, a list of game events, or a theme and a count, and each line becomes its own sound. A theme alone gets a 10-cue draft you can edit first.

### Can I get white noise or rain for sleep and focus?

Yes. Ask for white, pink, or brown noise, rain, cafe, forest, or city ambience and pick a length such as 10 minutes or 1 hour. It arrives as one continuous file, with a repeat-ready version on request for players and engines that loop it.

### Can I use the sounds commercially?

Yes. Beatra's terms allow generated output to be used for lawful purposes, including commercially.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update ai-sound-effects-generator` or `gh skill update ai-sound-effects-generator`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill).

## Links

- Skill page — https://beatra.ai/skills/ai-sound-effects-generator?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
