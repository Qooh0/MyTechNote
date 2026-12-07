---
title: "AIエージェントの文脈を共有するInteroperable Contextとは？"
emoji: "🔗"
type: "tech"
topics: ["ai", "aiagent", "mcp", "agentskills", "llm"]
published: true
---

2026年12月7日（米国時間）、OpenAI、Microsoft、NVIDIA、Notionの4社が、AIエージェント間で文脈を共有するための取り組み「Interoperable Context」を発表しました。

https://interoperable-context.org/letter

AIサービスを変更するたびに、業務知識や作業手順、指示を設定し直す負担を減らし、利用者が自由にAIを選択できる環境を目指しています。
何を標準化するのか
共同声明では、以下のような情報の相互利用を想定しています。

- ナレッジベース
- エージェントへの指示
- スキルや作業手順
- プラグイン
- ドキュメントや生成された成果物

一方、会話履歴、メモリ、パーソナライズ情報、エージェントの内部状態などは、非公開のまま維持することも想定されています。

## ベースとなる4つの標準

共同声明では、既存の標準を採用・拡張し、不足する部分については共同で新しい標準を開発するとしています。

具体的に言及されているのが以下の4つです。

| 標準 | 役割 | 主な構成要素 |
|---|---|---|
| [MCP](https://modelcontextprotocol.io/) | 外部ツール・データとの接続 | Tools、Resources、Prompts |
| [AGENTS.md](https://agents.md/) | プロジェクト固有の指示 | `AGENTS.md` |
| [Agent Skills](https://agentskills.io/) | 作業手順・専門知識の再利用 | `SKILL.md` |
| [Agent Plugins](https://agent-plugins.org/) | 拡張機能のパッケージ化 | `plugin.json`、`mcp.json` |

とくに Agent Pluginsは、Agent SkillsとMCPサーバーの設定を共通のパッケージとして扱う仕様で、すでにバージョン1.0.0が公開されています。

## みんな大好きハーネスづくり

多分あなたも作っていると思いますが、私もチャットアプリを作っています。
この辺に対応しておくと、将来困らなくて済むのかなと思うので情報共有として書いてます。

## 今後の情報をどう追跡するか

以下の公式サイトとGitHubリポジトリを定期的に確認しようと考えています。

| 対象 | 情報源 | 確認する内容 |
|---|---|---|
| Interoperable Context | [公式声明](https://interoperable-context.org/letter) | 新規仕様・参加企業・活動状況 |
| MCP | [GitHub](https://github.com/modelcontextprotocol/modelcontextprotocol) | 仕様変更 |
| MCP SEP | [仕様改善提案](https://modelcontextprotocol.io/seps) | 今後の仕様変更案 |
| AGENTS.md | [公式サイト](https://agents.md/) | 指示ファイルの仕様・対応製品 |
| Agent Skills | [GitHub](https://github.com/agentskills/agentskills) | スキル形式の変更 |
| Agent Plugins | [GitHub](https://github.com/agentplugins/agent-plugins-spec) | パッケージ仕様・JSON Schema |
| Agentic AI Foundation | [公式サイト](https://aaif.io/) | 関連する標準化活動 |
