# Horn Circuit Diagram — バックログ

**目的:** フェーズごとのタスクと未決事項を一枚に整理する。詳細設計の正本は [`HANDOFF.md`](../HANDOFF.md)。

**更新方針:** フェーズ完了時・決定事項が増えたタイミングで本ファイルを更新する。

**新スレッド開始:** [`NEW_THREAD_PROMPT.md`](NEW_THREAD_PROMPT.md) を冒頭に貼り、前スレッドの申し送り（`docs/handoffs/YYYY-MM-DD.md`）を続けて貼る。

---

## フェーズ構成

| Phase | 内容 | 状態 |
|-------|------|------|
| **1 (MVP)** | グリッドエディター + JSON エクスポート/インポート + スライド長ガイド | 着手済 |
| **1b** | マクロ配置・複合部品・pipe-run（Step 11–13） | 未着手 |
| **2** | JSON を読み込んでバルブ操作できるプレイヤー | 未着手 |
| **3** | 管長計算・音高表示エンジン（`baseLengthBb` + バルブ半音 + スライド） | 未着手 |
| **4** | レバー定義エディター・スライドアジャスター | 未着手 |

---

## Phase 1 (MVP) — タスク一覧

| Step | タスク | 状態 | 備考 |
|------|--------|------|------|
| 1 | グリッド描画方式の決定 | 完了 | CSS Grid + div（2026-06-13 決定） |
| 2 | HTML 骨格（ツールバー/パレット/グリッドエリア） | 完了 | `index.html` |
| 3 | グリッド表示（クリックでセル塗り） | 完了 | |
| 4 | パレット UI + system 色選択 | 完了 | JS 生成・state 同期 |
| 5 | ドラッグ対応 | 未着手 | |
| 6 | タイル SVG アイコン描画 | 未着手 | 直線・直角のみ |
| 7 | バルブ/スライドのポップアップ編集 | 完了 | label, valveNumber, semitonesDown。u-slide は拓扑のみ |
| 8 | JSON エクスポート（tiles + meta + nodes） | 完了 | deriveNetlist（nodes） |
| 9 | ネットリスト自動導出ロジック | 部分完了 | nodes 導出済。edges BFS は Step 9 続き |
| 10 | JSON インポート | 完了 | |
| — | スライド長ガイド（公式説明・KaTeX） | 骨格完了 | 別タブ。相対→実長の 2 段 UI は次スレッド |

---

## Phase 1b（MVP 後）— 複合部品拡張

| Step | タスク | 状態 | 備考 |
|------|--------|------|------|
| 11 | マクロ配置 | 未着手 | 原子タイルのまま。1 操作で valve + u-slide 等 |
| 12 | 複合部品 `component` + フットプリント | 未着手 | w×h 占有、装置単位の選択・編集 |
| 13 | 直管ラン `pipe-run` + span | 未着手 | 導出時に pipe-h へ展開可 |

---

## 未決事項（HANDOFF.md §8 より）

| # | 論点 | 推奨案 | 優先度 | 決定状況 |
|---|------|--------|--------|---------|
| 1 | グリッド描画方式 | CSS Grid + div | — | **決定** |
| 2 | タイルごとの管長入力 | `baseLengthBb` + valveNumber lookup。detourLength なし | — | **決定** |
| 3 | `instrumentMaster` との互換性 | 新スキーマで作り、プレイヤー側でアダプター | Phase 2 | 未決 |
| 4 | レバー定義のエディター対応 | MVP では JSON を手動追記 | Phase 2 | 未決 |
| 5 | グリッドサイズの可変 | ツールバーで列数×行数を入力 | MVP | **決定** |
| 6 | バルブの向き回転 | まず右向き固定で実装して様子を見る | Phase 2 | 未決 |
| 7 | 部品粒度 | MVP は原子タイル。MVP 後 Step 11–13 で複合部品 | Phase 1b | **方針決定** |
| 8 | 複合部品 `componentKind` | まず valve-with-slide | Phase 1b | 未決 |
| 9 | `pipe-run` 導出 | エクスポート時に原子タイルへ展開 | Phase 1b | 未決 |

---

## Phase 2 以降 — 積み残し候補

| テーマ | 参照 |
|--------|------|
| プレイヤー（バルブ操作・音高再生） | HANDOFF.md §10 |
| 管長計算・音高表示エンジン | HANDOFF.md §3（3 層モデル）、プロトタイプ HTML |
| スライド長ガイド | `index.html` タブ（KaTeX 公式説明） |
| レバー定義エディター | HANDOFF.md §8 #4 |
| スライドアジャスター | HANDOFF.md §10 Phase 4 |
| バルブの向き回転 | HANDOFF.md §8 #6 |
| マクロ配置・複合部品・pipe-run | HANDOFF.md §3、Phase 1b Step 11–13 |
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
| ステージエディター UI 参考 | [`references/stage-editor-ui/`](../references/stage-editor-ui/)（Git 管理） |
| プロトタイプ素案 | `sketches/ui-drafts/gemini-Prototype_StaticHTMLCSS_2026-06-12_1900.html`（gitignore） |
| 壁打ち文脈 | `sketches/ui-drafts/gemini-DevelopmentContext_2026-06-12_1913.md`（gitignore） |
