---
name: agent-playbook
description: >-
  AI エージェントの設計・レビュー実践プレイブック。ツール、グラフ／ループ、メモリ、評価（Evals）、本番チェック、Gemini 4（Neon/Hydrogen/Carbon）10パターン・ADK実装、Antigravity 4層ハーネス（AGENTS.md/.agents/）、`/swarm` 並列運用を扱うときに使用する。
---

# AI エージェント構築プレイブック（オンデマンド参照スキル）

信頼性の高い AI エージェントシステムと Antigravity ハーネスを設計・実装・レビューするための実践ガイドです。  
リファレンスは役割ごとに 4 ファイルへ分割しています。タスクに該当する箇所だけを読み込んでください。

## 1. 汎用プレイブック — 構築するエージェントアプリ側（`./references/playbook_ja.md`・行範囲指定で参照）

- **第 1〜3 章（L5-L123）**: 基本理念、アーキテクチャ選択、推奨本番アーキテクチャ（4 レイヤー）
- **第 4 章（L124-L172）**: ツール設計（スキーマ・権限・べき等性・副作用分離）
- **第 5〜6 章（L173-L277）**: グラフエンジニアリング、ループエンジニアリング（予算上限・停止条件・HITL）
- **第 7〜8 章（L278-L348）**: エージェントチームとハンドオフ、コンテキストとスキル
- **第 9 章（L349-L399）**: エージェントメモリ（セッション状態・構造化事実・セマンティックメモリ）
- **第 10〜12 章（L400-L512）**: 評価戦略（Outcome/Trajectory）、CI/CD と決定論的ゲート、オブザーバビリティ
- **第 13〜15 章（L513-L633）**: 推奨プロジェクト構成、システムプロンプトテンプレート、独立レビュアー用プロンプト
- **第 16〜18 章（L634-L729）**: 実装ロードマップ、アンチパターン、本番環境チェックリスト

## 2. Gemini 4 設計パターン＆ADK 実装（`./references/gemini4_patterns_ja.md`）

- Neon / Hydrogen / Carbon と思考レベル（`LOW`〜`XHIGH`）選定基準
- 10 の設計パターン比較（Pick / Skip / コスト要因）と推奨構成・プロンプト例
- Gemini 4 / ADK 実装ルール（`FunctionResponse`、並列呼び出し整合、`continuation_token`、暗黙的キャッシュ）

## 3. Antigravity 4 層ハーネス設計 — 作業環境側（`./references/harness_design_ja.md`）

- LEARN / GUARD / REVIEW / SCORE の 4 層モデルと最小 4 点セット
- 推奨 `.agents/` 構成（150 行以内 `AGENTS.md`・`rules/`・`skills/`・`hooks.json`）、Allow/Ask/Deny、Plan 承認、ルール還元
- よくある失敗 5 選とコア依頼文テンプレート（厳選 6 本）

## 4. Antigravity `/swarm` 実践運用（`./references/swarm_playbook_ja.md`）

- ロール構成と責務分離（Coordinator / Mapper / Worker / Verifier / Monitor）
- 立ち上げ 4 フェーズ（THE TEAM → THE MAP → THE FILES → THE LOOP / GATES）とワーカー投入ブリーフ必須 4 項目
- 12 時間ベンチマーク実測ボトルネックと 3 つの必須ルール（隔離・非同期自律・検証ゲート）
- 採用判断（Pick/Skip）とビルトイン `/swarm` に整合したモデル・クオータ管理

## 参照時の手順

1. `playbook_ja.md` は上記マップから該当行範囲のみ、他の 3 ファイルは該当ファイル単位で読み込む。
2. 決定論的処理とモデル推論の境界、権限・スコープ、予算上限、検証ゲートの観点で設計・レビューする。
3. 不可逆アクションや本番リリース前には、`playbook_ja.md` 第 17〜18 章のアンチパターン・チェックリストを確認する。
