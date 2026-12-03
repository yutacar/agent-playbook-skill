# agent-playbook-skill

Google Antigravity 向けの **AI エージェント構築プレイブック（スキル ＋ `GEMINI.md` 運用原則スニペット）** です。

約 770 行のプレイブックを `GEMINI.md` に全文貼ると毎回のトークンを圧迫するため、以下の 2 層に分けて運用します：

1. **`~/.gemini/GEMINI.md`（常時読み込み）**: 巻末の「コンパクトな運用原則」10 行だけを追記
2. **`~/.gemini/config/skills/agent-playbook/`（オンデマンド読み込み）**: `SKILL.md` に全 19 章の行番号マップを置き、原文は `references/playbook_ja.md` に格納して必要な章だけピンポイント参照

## 構成

```text
.
├── README.md
├── GEMINI.md.snippet                   # ~/.gemini/GEMINI.md へ追記する10行の原則
└── agent-playbook/
    ├── SKILL.md                        # 行番号付き章マップ＆スキル定義
    └── references/
        ├── playbook_ja.md              # 日本語版プレイブック全文
        ├── gemini4_patterns_ja.md      # Gemini 4 エージェント設計パターン＆ADK実装ルール
        └── swarm_playbook_ja.md        # Antigravity /swarm 実践・ロングラン運用ルール
```

## 導入手順（macOS / Linux）

### 1. グローバルスキルとして配置

```bash
git clone https://github.com/yutacar/agent-playbook-skill.git
mkdir -p ~/.gemini/config/skills
cp -R agent-playbook-skill/agent-playbook ~/.gemini/config/skills/
```

### 2. `GEMINI.md` へ運用原則 10 行を追記（任意）

```bash
cat agent-playbook-skill/GEMINI.md.snippet >> ~/.gemini/GEMINI.md
```

## 使い方

導入後は新しい会話を開くだけで自動認識されます。

* 普段の小さなコード修正や雑談では、`GEMINI.md` の 10 行だけが軽く効きます（トークン負荷ほぼゼロ）。
* 「AI エージェントを設計したい」「ツール定義や評価をレビューして」といったタスクのときだけ、`agent-playbook` スキルが発動し、`references/playbook_ja.md` から該当する章だけを行範囲指定で読み込みます。

## ベース・クレジット

本リポジトリのプレイブック・運用原則・Gemini 4 設計パターン・`/swarm` 運用ルールは、以下の資料をベースに日本語化・Antigravity スキル構成へ再整理したものです：

* プレイブック＆運用原則（`GEMINI.md`）: https://x.com/0xMovez/status/2127050304856195145
* Gemini 4 エージェント設計パターン＆実装ルール: https://x.com/0xmovez/status/2128139541785792881
* Antigravity `/swarm` 実践・12 時間ベンチマーク（前編・後編）:
  * https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1
  * https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2
