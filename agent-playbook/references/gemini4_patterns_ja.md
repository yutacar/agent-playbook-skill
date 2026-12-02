# Gemini 4 エージェント設計パターン＆実装ルール（Antigravity / ADK 対応）

Google Cloud の「Gemini 4 Agent Patterns（01〜10）」に基づく、Gemini 4 ファミリー（Neon / Hydrogen / Carbon）の使い分け、10種類の設計パターン、および API・ADK 実装ルールのリファレンスです。

---

## 1. Gemini 4 ファミリーと思考レベル（Thinking Level）の選定基準

役割と処理の重さに応じて、モデルと思考レベル（`LOW` / `MEDIUM` / `HIGH` / `XHIGH`）を使い分けます。

| モデル | 思考レベル | 主な役割・得意領域 | 代表的なユースケース |
|---|---|---|---|
| **Gemini 4 Hydrogen** | `LOW` | 高スループットの定型処理・分類・抽出 | ETLの抽出/整形/ロード、フォーマット整形 |
| **Gemini 4 Hydrogen** | `MEDIUM` | レイテンシ重視のツール実行・並列ワーカー | シングルエージェントのツールループ、並列サブエージェント、ループ内の実行/検証 |
| **Gemini 4 Hydrogen** | `HIGH` | 日常的なコーディング・標準的な文章生成 | 異種モデルレビューの生成側（Generator） |
| **Gemini 4 Neon** | `LOW` | 高速なルーティング・分類・終了判定 | ループ終了判定（Exit judge）、Coordinator の意図分類、Swarm の振り分け |
| **Gemini 4 Neon** | `HIGH` | マルチステップ計画・統合・品質スコア評価 | オンデマンド計画器、並列結果の統合と矛盾解消、ドラフト評価・レビュー |
| **Gemini 4 Neon** | `XHIGH` | 最も複雑な全体設計・階層分解 | 階層的タスク分解のルート（Root）、複雑なマルチファイル設計の批評 |
| **Gemini 4 Carbon** | `MEDIUM` | 長文・複雑なアーティファクトの生成 | 反復的洗練の執筆側（Writer）、長文デコード（最大100万トークン超） |
| **Gemini 4 Carbon** | `HIGH` | 深いアーキテクチャ分析・脆弱性発見 | セキュリティ監査・批評（Critic）、深い専門分析（Deep specialist） |

---

## 2. 10のエージェント設計パターン比較

| No. | パターン名 | 概要 | 採用すべき時（Pick it when） | 避けるべき時（Skip it when） | コスト増加要因 |
|---|---|---|---|---|---|
| **01** | **Single agent** | 1つのエージェントが ReAct ループでツールを呼び出す基本形 | 数ステップ＋外部データが必要／プロンプトやツールを調整中／責務が1つでツールが少数 | 1回の呼び出しで済む（要約・翻訳・分類）／ツール選択を頻繁に誤る／明確に異なる複数責務がある | 回答あたりのツール呼び出し回数 |
| **02** | **Sequential** | 固定順序のパイプライン。各ステージの出力を次ステージの入力に渡す | 順序が不変／各ステージの入出力が明確／実行あたりのコストを最小化したい | 入力によってステージをスキップしたい／結果次第で次ステップが変わる／並列実行できる | ステージ数 |
| **03** | **Parallel** | コードで同一入力を複数サブエージェントへ同時ファンアウトし、最後に統合 | サブタスクが独立／トークンコストよりレイテンシ重視／1つの入力に多角的な視点が必要 | 前段の結果に依存する／統合ロジックを書けない／トークン予算が厳しい | 入力あたりのサブエージェント数 |
| **04** | **Loop** | 目標状態（例：テスト全通過）に達するか上限回数まで固定シーケンスを反復 | 成功がチェック可能な状態／各パスが安価で同質／厳格な反復上限を設定できる | 明確な終了条件がない／各パスに深い推論が必要／誤った実行が実害を与える | 終了までの反復回数 |
| **05** | **Review and critique** | 生成モデルとは**別のモデル**を批評役（Critic）に置き、テスト・規約監査後に承認/差し戻し | 下流でのミスが高コスト／テスト・ポリシー・事実など明確な基準がある／別モデルが使える | 精度より速度重視／基準が曖昧・主観的／1回の生成で十分 | 修正（Revise）ラウンド数 |
| **06** | **Iterative refinement** | セッション状態のドラフトを「執筆（Carbon）→採点・指摘（Neon）」で段階的に磨く | 出力が長大または複雑／品質をスコア化できる／複数回のドラフト作成が許容される | 1回のパスで十分／品質基準を定義できない／レイテンシが最重要 | パス数 × ドラフト長 |
| **07** | **Coordinator** | 中央ルーター（Neon LOW）が意図を分類し、専用ツールを持つ専門家へ動的に委譲 | リクエストが多様でルーティングが必要／各専門家が独自ツールを所有／業務プロセスが構造化されている | 全リクエストが同じ経路を通る／1エージェント＋少数ツールで足りる／追加呼び出しがレイテンシ予算を超える | ルーティング呼び出し ＋ 専門家処理 |
| **08** | **Hierarchical decomposition** | Root（Neon XHIGH）が目標をツリー分解し、Lead → Worker へ階層的に委譲・統合 | 目標が曖昧でオープンエンド／自然にブランチ分割できる／速度より品質が重要 | 1つの計画に収まる／結果を上位へ集約・追跡できない／コストとレイテンシが厳しい | 階層の深さ × 子ノード数 |
| **09** | **Swarm** | 中央制御なしで専門家同士が全対全（All-to-all）で批評・ハンドオフし合意収束させる | 議論から恩恵を受ける問題／相反する制約のバランス調整が必要／合意または上限を定義できる | Coordinator で決定できる／終了条件がない／予算が限られている | エージェント数 × ラウンド数 |
| **10** | **Human in the loop** | チェックポイントで実行を一時停止し、人間の承認・修正を受けて再開する | 不可逆または高リスクな操作／規約で人間の承認が必須／判断が主観的 | 無人で完了させる必要がある／レビュー担当者が待機していない／低リスクで可逆 | レビュー待ち時間 |

---

## 3. パターン別の推奨構成と即用プロンプト例

### 01. Single agent（シングルエージェント）
* **構成**: `Agent (Hydrogen HIGH)` ＋ `Planner on demand (Neon HIGH)` ＋ `Session state`
* **プロンプト例**:
  > You are a single support agent on Gemini 4 Hydrogen. Tools: get_order(id), search_policy(query), create_ticket(summary). Think, call one tool, read the result, repeat. Stop after 4 tool calls or as soon as you can answer. Never invent an order status: if a tool fails twice, say so and open a ticket. Answer as JSON with answer, sources and next_step.

### 02. Sequential（シーケンシャル）
* **構成**: `1. Extract (Hydrogen LOW)` → `2. Clean (Hydrogen LOW)` → `3. Enrich (Hydrogen MEDIUM)` → `4. Load (Hydrogen LOW)`
* **プロンプト例**:
  > Build a 4-stage sequential pipeline on Gemini 4 Hydrogen: extract, clean, enrich, load. For each stage give the input schema, the output schema, the thinking level and one test case. Stages pass JSON only. If a record fails validation, stop the run and report the stage and the record id. No stage may call a model to decide the order.

### 03. Parallel（パラレル）
* **構成**: `Fan-out (決定論的コード)` → `4 Sub-agents (Hydrogen MEDIUM)` → `Gather + synthesize (Neon HIGH)`（必要に応じ `Carbon HIGH` ブランチを追加）
* **プロンプト例**:
  > Run a parallel analysis of this customer review. Four Gemini 4 Hydrogen sub-agents on MEDIUM: sentiment, keywords, category, urgency. Each returns JSON with a value and a quote as evidence. Then Gemini 4 Neon on HIGH merges them into one record, flags any conflict between agents and says which one it trusted and why.

### 04. Loop（ループ）
* **構成**: `Step A: act (Hydrogen MEDIUM)` → `Step B: run checks (Hydrogen MEDIUM)` → `Exit condition` / `Exit judge (Neon LOW)`
* **プロンプト例**:
  > Loop on this repo. Step A edits the code for the failing test. Step B runs npm test and returns pass or fail with the last 20 lines. Repeat until every test passes or after 5 attempts. Never delete, skip or weaken a test. After attempt 5, stop and report what still fails and your best guess why.

### 05. Review and critique（異種モデルレビュー）
* **構成**: `Generator (Hydrogen HIGH)` ⇄ `Critic - security audit (Carbon HIGH / Neon XHIGH)`（2回リジェクトで人間へエスカレーション）
* **プロンプト例**:
  > You are the critic on Gemini 4 Carbon (HIGH). Check the generator's code: run the tests, look for injection and leaked secrets, compare it with the spec. Answer APPROVE, or REVISE with a numbered list of exact fixes, each with a file and a line. You may not edit code. Two REVISE rounds at most, then escalate to a human.

### 06. Iterative refinement（反復的洗練）
* **構成**: `Session state (draft vN)` ⇄ `Writer (Carbon MEDIUM)` ⇄ `Reviewer (Neon HIGH)` →（任意）`Formatter (Hydrogen LOW)`
* **プロンプト例**:
  > Refine the design doc in state. Gemini 4 Carbon (MEDIUM) rewrites it from Neon's notes. Gemini 4 Neon (HIGH) scores it from 1 to 10 on correctness, completeness and clarity, with the 3 most important fixes. Stop at a score of 8 or after 4 passes. Keep a changelog of what each pass changed.

### 07. Coordinator（コーディネーター）
* **構成**: `Coordinator - router (Neon LOW)` → `Specialists (Hydrogen MEDIUM / Carbon HIGH)`（各専門家が専用ツールを所有）
* **プロンプト例**:
  > You are the coordinator on Gemini 4 Neon (LOW). Classify each message as order_status, return, refund or other. Call exactly one specialist with the order id and the customer's words. If the specialist says the intent was wrong, re-route once. For other, ask one clarifying question. Never answer policy questions yourself.

### 08. Hierarchical decomposition（階層的タスク分解）
* **構成**: `Root (Neon XHIGH)` → `Leads (Neon HIGH / Carbon HIGH)` → `Workers (Hydrogen LOW)`（最大深さ3・各ノード最大4子要素）
* **プロンプト例**:
  > You are the root on Gemini 4 Neon (XHIGH). Turn the goal into a tree: 3 levels at most, 4 children per node at most. For each leaf give the owned model, the inputs, the output format and a done check. Leads use Neon or Carbon, leaves use Hydrogen. Show the tree first and wait for my OK before any agent runs.

### 09. Swarm（スウォーム）
* **構成**: `Dispatcher (Neon LOW)` → `Market / Finance (Hydrogen HIGH)` ⇄ `Engineering (Carbon HIGH)`（合意形成またはラウンド/時間上限で終了）
* **プロンプト例**:
  > Run a design swarm: market (Gemini 4 Hydrogen), engineering (Gemini 4 Carbon), finance (Gemini 4 Hydrogen). Each posts a first proposal, then critiques the other two. 3 rounds at most, stop early on consensus. Output: one spec, the 3 biggest trade-offs, and every point still disputed with each agent's position.

### 10. Human in the loop（ヒューマン・イン・ザ・ループ）
* **構成**: `Redaction agent (Hydrogen MEDIUM)` → `Reviewer brief (Neon HIGH)` → `Checkpoint (人間承認)` → `Release step (Hydrogen LOW)`
* **プロンプト例**:
  > Anonymise this dataset. Gemini 4 Hydrogen (MEDIUM) masks every PII field and logs each change. Gemini 4 Neon (HIGH) writes a one-page brief: what changed, fields it was unsure about, re-identification risks. Then STOP and wait. Release nothing until I write APPROVE.

---

## 4. Gemini 4 / ADK 実装ルール（API 制約・最適化）

実装時にハマりやすい Gemini 4 特有の仕様とコスト最適化ルールです。

1. **ツール結果と構造化出力（Single agent）**
   * ツール実行結果（PDF・画像・音声・動画を含む）は新しいユーザーターンではなく、`FunctionResponse` 内に返します。
   * 回答フォーマットは `response_schema` で強制します（このとき `temperature`、`top_p`、`top_k` は無視されます）。
2. **ステージ間のデータ受け渡し（Sequential）**
   * ステージ間の状態受け渡しには自由文ではなく `response_schema` に準拠した JSON を使用します。順序決定にモデルを使ってはいけません。
3. **並列 Function Calling のターン整合性（Parallel）**
   * 1エージェント内の並列関数呼び出しは1つのモデルターンに入り、すべての応答を1つのユーザーターンに **ID・名前・順序を一致させて** 返す必要があります（不一致の場合は `HTTP 400`）。
   * 最初の `functionCall` のみが `thought_signature` を保持します。
4. **コードによる反復上限と思考レベル調整（Loop）**
   * 最大反復回数のハードキャップはプロンプトだけでなくコード側にも実装します。レイテンシが重要なツールループでは、Hydrogen をデフォルトの `HIGH` ではなく `MEDIUM` に設定します。
5. **異種モデルによるブラインドスポット回避（Review and critique）**
   * 生成側と批評側には異なるモデル（例：Hydrogen と Carbon）を割り当てて共通の盲点を防ぎ、批評側にはテスト実行と読み取り権限のみを与えてコード編集権限は与えないでください。
6. **長文デコードの継続と設定変更禁止（Iterative refinement）**
   * Carbon のフォアグラウンドセグメントはストリーミング時最大 65,536 トークン（非ストリーミング時 32,768 トークン）を返します。長文デコードには `v1beta1` の `continuation_token` または `background=true` を使用します。
   * デコード途中でモデル、`system_instruction`、`function_declarations` を変更すると `HTTP 400` になります。
7. **会話状態の引き継ぎによる再送防止（Hierarchical / Human in the loop）**
   * 会話を `store=true` で保存し、次のエージェントや人間承認後の再開時には `previous_interaction_id` を指定して呼び出すことで、コンテキスト全体の再送を防ぎます。
8. **共通プレフィックスによる暗黙的キャッシュ（Swarm）**
   * Swarm の全メンバーに 4,096 トークン以上の同一プレフィックスを先頭に与えることで暗黙的キャッシュ（Implicit caching）が有効になり、Neon のキャッシュ済み入力コストが大幅に下がります（$1 → $0.15 / 1M tokens）。

---

## 出典

* https://x.com/0xmovez/status/2128139541785792881
