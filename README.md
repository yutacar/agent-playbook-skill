# agent-playbook-skill

Google Antigravity 向けの **AI エージェント構築・ハーネス設計・`/swarm` 運用プレイブック（スキル ＋ `GEMINI.md` 運用原則スニペット）** です。

約 1,000 行超の知識ベースを `GEMINI.md` に全文貼ると毎回のトークンを圧迫しキャッシュ効率も低下するため、以下の 2 層に分けて運用します：

1. **`~/.gemini/GEMINI.md`（常時読み込み）**: 運用原則 10 行だけを追記（トークン負荷ほぼゼロ・キャッシュ安定）
2. **`~/.gemini/config/skills/agent-playbook/`（オンデマンド読み込み）**: 約 45 行の `SKILL.md` に参照マップを置き、長大な `playbook_ja.md` は行範囲指定、他 3 ファイルは用途別ファイル単位でピンポイント参照

## 構成

```text
.
├── README.md
├── GEMINI.md.snippet                   # ~/.gemini/GEMINI.md へ追記する10行の原則
└── agent-playbook/
    ├── SKILL.md                        # 参照マップ＆スキル定義（約45行）
    └── references/
        ├── playbook_ja.md              # 汎用AIエージェント構築プレイブック（行範囲参照）
        ├── gemini4_patterns_ja.md      # Gemini 4 エージェント設計パターン＆ADK実装ルール
        ├── harness_design_ja.md        # Antigravity 4層ハーネス設計（LEARN/GUARD/REVIEW/SCORE）
        └── swarm_playbook_ja.md        # Antigravity /swarm 実践・立ち上げ4フェーズ＆ロングラン運用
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

導入後は新しい会話を開くだけで自動認識されます。普段は意識せず自動活用しつつ、**設計・レビュー・環境整備の節目だけ明示的に呼び出す**のが効果的です。

### 1. 普段の動作（自動）
* **通常の作業**: `GEMINI.md` の 10 行原則だけが軽く効きます（トークン負荷ほぼゼロ）。
* **該当タスク時**: エージェント設計・ハーネス構築・Gemini 4 パターン選定・`/swarm` 並列運用などのタスクで `agent-playbook` スキルが自動発動し、該当ファイル・行範囲だけを読み込みます。

### 2. 明示的に使うと特に効く 4 シーン（プロンプト例）

確実に参照させたいときは、依頼文に **`agent-playbook` に沿って** と一言添えてください。

1. **プロジェクト初期整備・AI 迷走時の立て直し（4 層ハーネス）**
   > `agent-playbook` の 4 層ハーネス設計に沿って、このプロジェクトの最小 4 点セット（`AGENTS.md`・Allow/Ask/Deny 権限・最初の Skill・DoD 検証コマンド）を提案して。承認まで編集しないで
2. **AI エージェント・ツール・評価基盤の設計／本番前レビュー**
   > `agent-playbook` のツール設計・ループ上限・本番チェックリストに照らして、この設計の抜け漏れをレビューして
3. **Gemini 4 / ADK のモデル・パターン選定**
   > `agent-playbook` の Gemini 4 パターンから、この要件に合うモデル・思考レベル・設計パターンを選んで
4. **中〜大規模開発を `/swarm` で並列実行するとき**
   > `agent-playbook` の `/swarm` 立ち上げ 4 フェーズに沿って進めて。まず `THE TEAM` と `THE MAP` だけ作って、Step 2 の承認までコードは書かないで

### 3. 運用で失敗しないコツ
* **最初から完璧を目指さない**: まず最小 4 点セットで 1 タスク回し、口頭で注意した点やミスを `AGENTS.md` や Skill に 1 行ずつ還元して育てます。
* **小改修に重装備を使わない**: 数行の修正で `/swarm` やフルハーネスを回さず、単一エージェントで素早く片付けます。
* **スラッシュコマンドと併用する**: 計画固めは `/plan`、学びの定着は `/learn`、単体ロングランは `/goal`、難問深掘りは `/boost`、独立レーン並列は `/swarm`、大改修は `/teamwork` と使い分けると効果的です。

## ベース・クレジット（参照情報）

本リポジトリのプレイブック・運用原則・Gemini 4 設計パターン・4 層ハーネス設計・`/swarm` 運用ルールは、以下の資料をベースに日本語化・Antigravity スキル構成へ再整理したものです：

* プレイブック（8 本の解説動画ベース）＆運用原則（`GEMINI.md`）: https://x.com/0xMovez/status/2127050304856195145
* Gemini 4 エージェント設計パターン＆実装ルール: https://x.com/0xmovez/status/2128139541785792881
* Antigravity `/swarm` 実践・12 時間ベンチマーク（前編・後編 / Google Cloud Japan）:
  * https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part1
  * https://zenn.dev/google_cloud_jp/articles/antigravity-agent-swarm-part2
* Antigravity×Neon 4 層ハーネス設計（LEARN / GUARD / REVIEW / SCORE / てつじ `@tetsuji_ai`, `@lucky_note_lab` 経由）:
  * https://x.com/lucky_note_lab/status/2128074804272238849
* Antigravity マルチエージェント構成・レーン分割（`@0xMovez`）:
  * https://x.com/0xmovez/status/2128495804059115935
