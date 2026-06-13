# Horn Circuit Diagram — バックログ

**目的:** フェーズごとのタスクと未決事項を一枚に整理する。詳細設計の正本は [`HANDOFF.md`](../HANDOFF.md)。

**更新方針:** フェーズ完了時・決定事項が増えたタイミングで本ファイルを更新する。

**新スレッド開始:** [`NEW_THREAD_PROMPT.md`](NEW_THREAD_PROMPT.md) を冒頭に貼り、前スレッドの申し送り（`docs/handoffs/YYYY-MM-DD.md`）を続けて貼る。

---

## フェーズ構成

| Phase | 内容 | 状態 |
|-------|------|------|
| **1 (MVP)** | グリッドエディター + JSON エクスポート/インポート | 未着手 |
| **2** | JSON を読み込んでバルブ操作できるプレイヤー | 未着手 |
| **3** | 管長計算・音高表示エンジン（`gemini-Prototype_StaticHTMLCSS_2026-06-12_1900.html` から移植） | 未着手 |
| **4** | レバー定義エディター・スライドアジャスター | 未着手 |

---

## Phase 1 (MVP) — タスク一覧

| Step | タスク | 状態 | 備考 |
|------|--------|------|------|
| 1 | グリッド描画方式の決定 | 未着手 | CSS Grid + div 推奨（24×12 規模） |
| 2 | HTML 骨格（ツールバー/パレット/グリッドエリア） | 未着手 | |
| 3 | グリッド表示（クリックでセル塗り） | 未着手 | |
| 4 | パレット UI + system 色選択 | 未着手 | bb / f / highF / shared |
| 5 | ドラッグ対応 | 未着手 | |
| 6 | タイル SVG アイコン描画 | 未着手 | 直線・直角のみ |
| 7 | バルブ/スライドのポップアップ編集 | 未着手 | label, detourLength |
| 8 | JSON エクスポート（tiles のみ） | 未着手 | |
| 9 | ネットリスト自動導出ロジック | 未着手 | deriveNetlist() 純関数 |
| 10 | JSON インポート | 未着手 | |

---

## 未決事項（HANDOFF.md §8 より）

| # | 論点 | 推奨案 | 優先度 | 決定状況 |
|---|------|--------|--------|---------|
| 1 | グリッド描画方式 | CSS Grid + div | 実装開始前に決める | **未決** |
| 2 | タイルごとの管長入力 | バルブ/スライドはポップアップ、直管はデフォルト値 | MVP | 未決 |
| 3 | `instrumentMaster` との互換性 | 新スキーマで作り、プレイヤー側でアダプター | Phase 2 | 未決 |
| 4 | レバー定義のエディター対応 | MVP では JSON を手動追記 | Phase 2 | 未決 |
| 5 | グリッドサイズの可変 | ツールバーで列数×行数を入力 | MVP | 未決 |
| 6 | バルブの向き回転 | まず右向き固定で実装して様子を見る | Phase 2 | 未決 |

---

## Phase 2 以降 — 積み残し候補

| テーマ | 参照 |
|--------|------|
| プレイヤー（バルブ操作・音高再生） | HANDOFF.md §10 |
| 管長計算・音高表示エンジン | `sketches/ui-drafts/gemini-Prototype_StaticHTMLCSS_2026-06-12_1900.html`（HANDOFF.md §11） |
| レバー定義エディター | HANDOFF.md §8 #4 |
| スライドアジャスター | HANDOFF.md §10 Phase 4 |
| バルブの向き回転 | HANDOFF.md §8 #6 |
| Vite 等ビルドツール導入 | HANDOFF.md §2 |

---

## 参考資料の所在

| 資料 | 場所 |
|-----|------|
| 新スレッド開始プロンプト | [`docs/NEW_THREAD_PROMPT.md`](NEW_THREAD_PROMPT.md) |
| スレッド申し送り | `docs/handoffs/YYYY-MM-DD.md`（gitignore） |
| 設計合意（正本） | [`HANDOFF.md`](../HANDOFF.md) |
| 実装ガイド（エージェント用） | [`.cursor/skills/horn-circuit-editor/SKILL.md`](../.cursor/skills/horn-circuit-editor/SKILL.md) |
| 楽器メーカー・音程計算リンク集 | [`.cursor/skills/horn-circuit-editor/references/external-links.md`](../.cursor/skills/horn-circuit-editor/references/external-links.md) |
| GUI エディタ参考情報 | [`.cursor/skills/horn-circuit-editor/references/gui-editors.md`](../.cursor/skills/horn-circuit-editor/references/gui-editors.md) |
| 回路図参照画像 | [`references/circuit-diagrams/`](../references/circuit-diagrams/) |
| プロトタイプ素案 | `sketches/ui-drafts/gemini-Prototype_StaticHTMLCSS_2026-06-12_1900.html`（gitignore） |
| 壁打ち文脈 | `sketches/ui-drafts/gemini-DevelopmentContext_2026-06-12_1913.md`（gitignore） |
