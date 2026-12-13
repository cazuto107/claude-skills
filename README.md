# Claude Code 個人スキル

個人の学習・趣味の開発で使っている Claude Code のスキル2本です。

| スキル | 役割 |
|---|---|
| [spec-writing](spec-writing/SKILL.md) | 新しいアプリ・機能の仕様を固めるための壁打ち。曖昧な点や考慮漏れを指摘しながら1〜2個ずつ質問し、Projects ノートの形の仕様書にまとめる |
| [app-dev-workflow](app-dev-workflow/SKILL.md) | 開発工程。要件整理 → 設計 →(段階0)→ 実装 → テスト → 振り返り。各フェーズの境目で確認を取る |

## 入れ方

`~/.claude/skills/` に置くと、Claude Code が自動で読み込みます。

```
git clone https://github.com/cazuto107/claude-skills.git ~/.claude/skills
```

すでに `~/.claude/skills` に別のスキルがある場合は、clone した中の2つのフォルダだけをコピーしてください。

## 前提

個人の環境に合わせて書いてあるため、そのままでは噛み合わない部分があります。

- **Obsidian Vault 連携が前提**。仕様書の保存先として `Projects/` `Daily/` `Decisions/` という構造を使う。この運用はグローバルの `CLAUDE.md` 側に書いてあり、このリポジトリには含まれない
- **モデルの切り替えを明示する指示が入っている**(要件整理は Opus、実装は Sonnet)
- **日本語で書くことを前提にしている**
- 判断の理由として、自分の過去のプロジェクトでの失敗を具体例として挙げている箇所がある

そのまま使うより、考え方を参考にして自分の環境向けに書き換える方が向いています。
