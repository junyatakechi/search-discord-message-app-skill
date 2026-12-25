# search-discord-message-app-skill

Discord のチャンネルにある情報から、探しているものを AIエージェントが見つけるアプリケーションスキル。
Bot を入れたサーバーが、1つでも、いくつあっても使える。Claude Code と Codex のどちらでも使える。

## 必要なもの

- Claude Code か Codex（[Claude Code](https://docs.claude.com/en/docs/claude-code/overview)・[Codex](https://developers.openai.com/codex)）
- `SKILL.md` の frontmatter の `metadata.dependencies` に書いてある依存するスキル

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/takechi-labs/search-discord-message-app-skill.git .claude/skills/search-discord-message-app-skill
```

## セットアップ

### 依存するスキルを置く

依存するスキルを、このスキルと同じ `skills/` フォルダに並べて置く。依存するスキルの README にある「セットアップ」も済ませる。

## 使い方

スキル名を指名し、探したいものを伝える。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

```
/search-discord-message-app-skill
```
