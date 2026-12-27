# AI Sound Effects Generator Skill

[English](./README.md) | [简体中文](./README.zh-CN.md) | 日本語

> 👉 こちらもどうぞ [AI Music Generator Skill](https://github.com/beatra-ai/ai-music-generator-skill)

カット表、ゲームのイベント一覧、または一文の説明から、番号付きの効果音セット、フォーリー、ループ環境音、ホワイトノイズを作成。Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw のどれからでもそのまま使えます。

> [!IMPORTANT]
> 生成には [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill) アカウントが必要で、クレジットを消費します。スキル自体のインストールは無料です。

| 項目 | 内容 |
| --- | --- |
| **できること** | 欲しい音を文章で書くだけで、番号付きの効果音セットを作成。UIクリック音、フォーリー、ゲームSE、ループ環境音、最長1時間のホワイトノイズまで。 |
| **モデル** | ElevenLabs Sound Effects v3 |
| **動作要件** | Python 3.10 以上と、`SKILL.md` を読み込めるエージェント |
| **費用** | インストールは無料。新規 Beatra アカウントには有効期限なしの初期クレジット 600 が付与されます（カード登録不要）。自動更新なしの買い切り制：Starter $9.90（17,000 クレジット・30 日間）または有効期限なしの追加パック $5（7,500 クレジット）から。課金は、その生成を明示的に依頼したとき、または価格カードを承認したときのみ実行されます。 |
| **対応エージェント** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ai-sound-effects-generator`](skills/ai-sound-effects-generator) | [SKILL.md](skills/ai-sound-effects-generator/SKILL.md) | 0.1.2 |

このリポジトリは [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ai-sound-effects-generator) から自動的に公開されています。問題の報告はそちらへお願いします。

## インストール

Beatra のリモート MCP サーバーに直接接続する場合（標準 MCP OAuth によるブラウザサインイン、または SSH／コンテナ向けの[デバイス認証](https://docs.beatra.ai/ja/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

[`skills`](https://skills.sh) CLI を使う場合：

```bash
npx skills add beatra-ai/ai-sound-effects-generator-skill
```

Claude Code プラグインとして：

```bash
claude plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
claude plugin install ai-sound-effects-generator@ai-sound-effects-generator-skill
```

Codex プラグインとして：

```bash
codex plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
codex plugin add ai-sound-effects-generator@ai-sound-effects-generator-skill
```

GitHub Copilot CLI プラグインとして：

```bash
copilot plugin marketplace add beatra-ai/ai-sound-effects-generator-skill
copilot plugin install ai-sound-effects-generator@ai-sound-effects-generator-skill
```

Gemini CLI 拡張機能として：

```bash
gemini extensions install https://github.com/beatra-ai/ai-sound-effects-generator-skill
```

GitHub CLI を使う場合：

```bash
gh skill install beatra-ai/ai-sound-effects-generator-skill ai-sound-effects-generator
```

または、このリポジトリをクローンして `skills/ai-sound-effects-generator` を次の場所にコピーします：Claude Code は `~/.claude/skills/`、Cursor は `~/.cursor/skills/`、Codex は `~/.agents/skills/`、Windsurf は `~/.codeium/windsurf/skills/`、Cline は `~/.cline/skills/`、OpenClaw は `~/.openclaw/skills/`。

または、次の文をエージェントに貼り付けてください：

```text
https://github.com/beatra-ai/ai-sound-effects-generator-skill から ai-sound-effects-generator スキル（フォルダ skills/ai-sound-effects-generator）をインストールし、その SKILL.md に従って私の Beatra アカウントに接続してください。
```

## 入力と出力

| | 種類 | 形式 | 仕様 |
| --- | --- | --- | --- |
| **入力** | テキスト：効果音リスト、カット表、ゲームのイベント一覧、または欲しい音の説明 | — | — |
| **出力** | 音声：1つの効果音につき1つの番号付きファイル | MP3、WAV、OPUS | 0.5〜30 秒 |
| **出力** | 音声：環境音・ホワイトノイズ（最長60分） | MP3、WAV | 最長 3600 秒 |
| **出力** | ドキュメント：ファイル・内容・長さ・用途をまとめた効果音リスト | MD、CSV | — |

## 技術仕様と出力上限

2026-12-09 時点。最新の一覧：https://docs.beatra.ai/ja/docs/models

- **効果音生成** — 1 モデル（ElevenLabs Sound Effects v3）

## 得られるもの

- **1行が1ファイル** — リストの行数だけ、番号付きの効果音ファイルができあがり、そのまま編集ソフトやゲームエンジンに入れられます。
- **最長60分の環境音** — 雨・カフェ・森やホワイトノイズを20〜30秒のループ素材として作り、必要な長さまで延長します。

## 活用シーン

- **ショート動画の効果音** — シュッという切り替え音、ポップ音、衝撃音、UIクリック音を縦型動画やトークの編集に。
- **ゲームのSEとUI音** — メニュークリック、アイテム取得、足音、斬撃、ドア開閉、ステージごとの環境ループ。
- **映像・アニメのフォーリー** — 床材ごとの足音、ドアの開閉、衣擦れ、小道具の音をカット単位でリスト化。
- **ポッドキャストとオーディオドラマ** — ノック音、スマホの振動、場面転換の音、ルームトーンで語りに空気感を。
- **睡眠・集中用のサウンド** — ホワイトノイズ、ピンクノイズ、ブラウンノイズ、雨や森の音を好きな長さで。

## よくある質問

### 効果音は1つにつき何秒まで作れますか？

1つの効果音は0.5〜30秒です。環境音とホワイトノイズは、そこから最長60分の連続ファイルまで延長できます。

### どんなファイルが届きますか？

標準はMP3で、希望に応じてWAVやOpusも選べます。ファイルは01_door_open.mp3のような連番名で、ファイル・内容・長さ・用途をまとめた効果音リストが付きます。

### 1つのリストからまとめて作れますか？

作れます。カット表やゲームのイベント一覧、またはテーマと個数を渡すと、各行が1つずつ効果音になります。テーマだけの場合は、まず10個ほどのリスト案を出して調整できます。

### 睡眠や集中用のホワイトノイズや雨音も作れますか？

作れます。ホワイトノイズ、ピンクノイズ、ブラウンノイズ、雨・カフェ・森・街の環境音を選び、10分や1時間などの長さを決めると、1つの連続ファイルで届きます。リピート再生向けの版もご希望に応じて作れます。

### 作った効果音は商用で使えますか？

使えます。Beatra の利用規約では、生成物を商用を含む適法な目的に使えます。

## 更新とセキュリティ

2026 年 10 月のリリース以降、このスキルに自動更新機能はありません。インストールしたファイルだけを実行し、
自動的に置き換えることはありません。更新はインストールに使ったツール（`npx skills update ai-sound-effects-generator` または
`gh skill update ai-sound-effects-generator`）で行ってください。詳細はスキル内の `references/updates-and-security.md` を参照してください。

## ライセンス

このリポジトリのスキルファイル（`SKILL.md`、リファレンス、スクリプト）とこの README は [MIT-0](LICENSE) で提供しています。商用を含め、自由に使用・改変・再配布でき、クレジット表記は不要です。

生成は Beatra のクラウドサービスで行われ、[Beatra 利用規約](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill)が適用されます。

## リンク

- スキルページ — https://beatra.ai/skills/ai-sound-effects-generator?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- ウェブサイト — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- ドキュメント — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-sound-effects-generator-skill
- コンソール — https://console.beatra.ai
- AI エージェント向け — https://beatra.ai/llms.txt （インデックス）· https://beatra.ai/llms-full.txt （全スキルを 1 ファイルに）
