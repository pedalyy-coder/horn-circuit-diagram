# Horn Circuit Diagram — バックログ

**目的:** フェーズごとのタスクと未決事項を一枚に整理する。詳細設計の正本は [`HANDOFF.md`](../HANDOFF.md)。

**更新方針:** フェーズ完了時・決定事項が増えたタイミングで本ファイルを更新する。

**新スレッド開始:** [`NEW_THREAD_PROMPT.md`](NEW_THREAD_PROMPT.md) を冒頭に貼り、前スレッドの申し送り（`docs/handoffs/YYYY-MM-DD-nn.md`）を続けて貼る。命名規則は [`handoffs/README.md`](handoffs/README.md)。

### Step 番号の読み方

| 接頭辞 | 対象 |
|--------|------|
| **MVP Step** | エディター実装（下表 Phase 1 の 1–10、Phase 1b の 11–13） |
| **Phase 1 拡張 #** | MVP 後のエディター UX（下表 Phase 1 拡張の 14–16） |
| **ガイド Step** | スライド長ガイドタブ（`#slide-guide`、HANDOFF §3） |
| **Phase 3 Step** | 音高エンジン・ABC 五線譜（下表 Phase 3 の 1–6） |
| **Phase 4 Step** | レバー・連動・スライド微調整（下表 Phase 4 の 1–3） |

同じ番号でも意味が異なる（例: MVP Step 6 = SVG アイコン、ガイド Step 6 = 採用 f）。**文書では接頭辞付き表記を使う。**

---

## フェーズ構成

| Phase | 内容 | 状態 |
|-------|------|------|
| **1 (MVP)** | グリッドエディター + JSON エクスポート/インポート + スライド長ガイド | **完了** |
| **1b** | マクロ配置・複合部品・pipe-run（MVP Step 11–13） | 未着手 |
| **2** | JSON を読み込んでバルブ操作できるプレイヤー | 未着手 |
| **3** | 管長→周波数（Hz）・音高換算・ABC 五線譜（記譜＋実音） | 未着手 |
| **4** | レバー定義エディター・バルブ連動定義・スライドアジャスター | 未着手 |

---

## Phase 1 (MVP) — エディタータスク（MVP Step 1–10）

| MVP Step | タスク | 状態 | 備考 |
|----------|--------|------|------|
| 1 | グリッド描画方式の決定 | 完了 | CSS Grid + div（2026-06-13 決定） |
| 2 | HTML 骨格（ツールバー/パレット/グリッドエリア） | 完了 | `index.html` |
| 3 | グリッド表示（クリックでセル塗り） | 完了 | |
| 4 | パレット UI + system 色選択 | 完了 | JS 生成・state 同期 |
| 5 | ドラッグ対応 | 完了 | mousedown/mousemove/mouseup で連続塗り |
| 6 | タイル SVG アイコン描画 | 完了 | インライン SVG（直線・直角のみ） |
| 7 | バルブ/スライドのポップアップ編集 | 完了 | label, valveNumber, semitonesDown。u-slide はトポロジーのみ |
| 8 | JSON エクスポート（tiles + meta + nodes + edges） | 完了 | deriveNetlist |
| 9 | ネットリスト自動導出ロジック | 完了 | nodes + edges（導管トレース、無向 dedupe） |
| 10 | JSON インポート | 完了 | |

### スライド長ガイド（別タブ — ガイド Step）

| ガイド Step | 内容 | 状態 | 備考 |
|-------------|------|------|------|
| 1–5 | 平均律 → lookup → 実長化 | 完了 | KaTeX |
| 6 | 採用 f + 微増 UI | 完了 | 0.1%/2¢、`meta.slide12MicroPct` |
| — | 両側併記の閾値 | 部分 | UI のみ。永続化は未実装 |
| 7–9 | 成り行き → 倍音 → 相殺 | 完了 | |
| — | バルブスライド長さ導出式追加：第4 | **完了** | 4 バルブ汎用。HANDOFF §3 + ガイド 3/4 切替 + 4 番設計錨 UI（v1）。GEOMEAN 採用 f 確定は将来 |
| — | バルブスライド長さ導出式追加：第5 | 未着手 | 5 バルブ金管。同上 |

---

## Phase 1 拡張 — エディター機能追加

Phase 1 MVP 完了後のエディター UX。`grid.tiles` が SSoT のまま。

| # | タスク | 状態 | 備考 |
|---|--------|------|------|
| 14 | **全体移動**（タイル一括平行移動） | 未着手 | 例: 左端に詰まった配置を「全体を右へ N セル」でずらす。全 `"x,y"` キーを再マップ。境界・衝突・グリッド拡張の扱いは未決事項 #14 |
| 15 | **接続視認**（論理接続 vs 見た目隣接） | **完了** | ツールバー「接続表示」トグル。導管 inset 緑 / 隣接警告 amber outline。`computeConnectionDiagnostics` |
| 16 | **shared 色定義**（system 色の自動化） | 未着手 | `bb` / `f`（＋任意 `highF`）の色を定義し **`shared` 表示色を自動導出**（例: bb 青 + f オレンジ）。導出ルール・永続化は未決事項 #17–18（追って決定） |

---

## Phase 1b（MVP 後）— 複合部品拡張（MVP Step 11–13）

| MVP Step | タスク | 状態 | 備考 |
|----------|--------|------|------|
| 11 | マクロ配置 | 未着手 | 原子タイルのまま。1 操作で valve + u-slide 等 |
| 12 | 複合部品 `component` + フットプリント | 未着手 | w×h 占有、装置単位の選択・編集 |
| 13 | 直管ラン `pipe-run` + span | 未着手 | 導出時に pipe-h へ展開可 |

---

## Phase 3 — 音高エンジン・譜面表示

**前提:** 有効管長は `effectiveLength()` / 採用 f（HANDOFF §3）。ガイド Step 7–9 で成り行き・倍音の**セント換算**は実装済み。本 Phase で **Hz までつなぎ、譜面 UI を載せる**。

| Phase 3 Step | タスク | 状態 | 備考 |
|--------------|--------|------|------|
| 1 | 有効管長 L + 倍音次数 h → 発音周波数 Hz | 未着手 | 閉管近似 `f_h = h·v/(2L)` 等。`meta` の基準音・管長スケールと接続 |
| 2 | Hz ↔ MIDI / 音名 / セント（音高換算） | 部分 | ガイドのセント表記・`harmonicCents` は既存。エディター全体の API 化は未 |
| 3 | 運指・ルート状態から「今の音」を算出 | 未着手 | ON バルブ + F 管 + Phase 4 スライド → L → Hz → 音名 |
| 4 | **ABC 記譜** → 五線譜描画（**abcjs**） | 未着手 | MVP は CDN 想定（npm 禁止）。実装参考: **`music-studio`** |
| 5 | **移調記譜と実音の両表示** | 未着手 | ホルン等: 記譜（例: F 調記譜）とコンサートピッチを並記。移調ルールは `meta` / 楽器プリセット |
| 6 | ガイド・エディターへの統合 UI | 未着手 | タブまたはパネル。Hz / 音名 / 五線譜（記譜・実音）の同期更新 |

**完了の目安:** 管長と倍音次数（または運指から導いた L）から **発音 Hz** が出せ、**ABC → 五線譜**で **記譜音と実音** の両方を見られる。

**参照実装（別リポジトリ）:** [`music-studio`](../../music-studio/) — `abcjs` 描画（`components/lab/AbcEditor.tsx`, `NotationPreview`）、移調（`lib/instrument-rules.ts` の `TRANSPOSITION_STRIP` / `visualTranspose`）。本プロジェクトは単一 HTML・バニラ JS の制約に合わせて移植方針を決める。

---

## Phase 4 — レバー・連動・スライド微調整

| Phase 4 Step | タスク | 状態 | 備考 |
|--------------|--------|------|------|
| 1 | **バルブ間連動・レバー定義**（エディター UI） | 未着手 | `levers.{id}.name` + `targetValves[]`（HANDOFF §5 例: 1 レバー → B♭/F 側バルブの `nodeId` 複数）。export/import 永続化（現状 `levers: {}` 固定を解消） |
| 2 | レバーとバルブの画面上の関連表示 | 未着手 | 同一レバーに紐づく valve を色・ラベルでグループ表示（任意） |
| 3 | スライドアジャスター（層 2 連続微調整） | 未着手 | HANDOFF §3 層 2。`slides` 定義 |

---

## 未決事項（HANDOFF.md §8 より）

| # | 論点 | 推奨案 | 優先度 | 決定状況 |
|---|------|--------|--------|---------|
| 1 | グリッド描画方式 | CSS Grid + div | — | **決定** |
| 2 | タイルごとの管長入力 | `baseLengthBb` + **採用 f**（`VALVE_F_ADOPTED` / `slide12MicroPct`）。`detourLength` なし | — | **決定** |
| 3 | `instrumentMaster` との互換性 | 新スキーマで作り、プレイヤー側でアダプター | Phase 2 | 未決 |
| 4 | レバー定義のエディター対応 | `levers` + **`targetValves`（バルブ間連動）** を UI で定義。MVP では JSON 手動 | Phase 4 | 未決 |
| 5 | グリッドサイズの可変 | ツールバーで列数×行数を入力 | MVP | **決定** |
| 6 | バルブの向き回転 | まず右向き固定で実装して様子を見る | Phase 2 | 未決 |
| 7 | 部品粒度 | MVP は原子タイル。MVP 後 MVP Step 11–13 で複合部品 | Phase 1b | **方針決定** |
| 8 | 複合部品 `componentKind` | まず valve-with-slide | Phase 1b | 未決 |
| 9 | `pipe-run` 導出 | エクスポート時に原子タイルへ展開 | Phase 1b | 未決 |
| 10 | Phase 3 の abcjs 導入 | MVP 制約下は **CDN**（`index.html` 1 ファイル）。`music-studio` の npm 構成は参考のみ | Phase 3 | 未決 |
| 11 | 移調記譜の正本 | 記譜キー（例: F ホルン）と `baseMidiNoteBb` / 実音の対応を `meta` に持つ | Phase 3 | 未決 |
| 12 | バルブスライド長さ導出式：第4 | 3 バルブ手順を **4 バルブ**向けに拡張。設計錨・採用 f は HANDOFF §3 追記後にガイド UI 化 | 任意（ガイド拡張） | **v1 決定**（理論表 + 錨 UI。GEOMEAN 採用 f 確定は未） |
| 13 | バルブスライド長さ導出式：第5 | 同上を **5 バルブ**向けに拡張 | 任意（ガイド拡張） | 未決 |
| 14 | 全体移動の境界処理 | 移動先がはみ出すとき: グリッド自動拡張 vs 拒否 vs 部分移動 | Phase 1 拡張 | 未決 |
| 15 | 接続視認の表示方式 | 導管ハイライト / 未接続隣接の警告色 / オーバーレイ線 の既定 | Phase 1 拡張 | **v1 決定**（セル inset 緑 + amber outline。オーバーレイ線は v2） |
| 16 | バルブ連動の粒度 | レバー→複数 `nodeId` のみか、Bb/F ペアのテンプレートや親指切替（`thumb`）も含むか | Phase 4 | 未決 |
| 17 | `shared` 色の導出ルール | bb + f（＋ highF）から shared 表示色をどう合成するか | Phase 1 拡張 | **追って決定** |
| 18 | system 色の永続化 | `meta.systemColors` 等で export/import するか、導出色を JSON に含めるか | Phase 1 拡張 | **追って決定** |

---

## Phase 2 以降 — 積み残し候補

| テーマ | 参照 |
|--------|------|
| プレイヤー（バルブ操作・音高再生） | HANDOFF.md §10 |
| 管長計算・音高・譜面 | HANDOFF §3、**Phase 3 Step 1–6**（L+倍音→Hz、ABC 五線譜、記譜/実音） |
| ABC 五線譜・移調記譜 | Phase 3 Step 4–5。参考: **`music-studio`**（abcjs、`instrument-rules.ts`） |
| スライド長ガイド | `index.html` タブ（**ガイド Step** 1–9、KaTeX、微増 UI、**3/4 バルブ切替・4 番錨**）。正本: HANDOFF §3 |
| 4 / 5 バルブスライド長導出 | ガイド拡張。未決 #12–13 |
| エディター拡張（全体移動・接続視認・shared 色） | Phase 1 拡張 #14–16。未決事項 #14–15, #17–18 |
| MVP エディター残件 | Phase 1 拡張 #14–16 + 1b Step 11–13 |
| レバー定義・バルブ連動 | HANDOFF.md §8 #4、**Phase 4 Step 1–2** |
| スライドアジャスター | HANDOFF.md §10、**Phase 4 Step 3** |
| バルブの向き回転 | HANDOFF.md §8 #6 |
| マクロ配置・複合部品・pipe-run | HANDOFF.md §3、Phase 1b **MVP Step 11–13** |
| Vite 等ビルドツール導入 | HANDOFF.md §2 |

---

## 参考資料の所在

| 資料 | 場所 |
|-----|------|
| プロジェクト概要 | [`README.md`](../README.md) |
| 新スレッド開始プロンプト | [`docs/NEW_THREAD_PROMPT.md`](NEW_THREAD_PROMPT.md) |
| テスト用 JSON | [`fixtures/README.md`](../fixtures/README.md) |
| スレッド申し送り | `docs/handoffs/YYYY-MM-DD-nn.md`（本文 gitignore。[`handoffs/README.md`](handoffs/README.md) は Git 管理） |
| 設計合意（正本） | [`HANDOFF.md`](../HANDOFF.md) |
| 実装ガイド（エージェント用） | [`.cursor/skills/horn-circuit-editor/SKILL.md`](../.cursor/skills/horn-circuit-editor/SKILL.md) |
| 楽器メーカー・音程計算リンク集 | [`.cursor/skills/horn-circuit-editor/references/external-links.md`](../.cursor/skills/horn-circuit-editor/references/external-links.md) |
| GUI エディタ参考情報 | [`.cursor/skills/horn-circuit-editor/references/gui-editors.md`](../.cursor/skills/horn-circuit-editor/references/gui-editors.md) |
| 回路図参照画像 | [`references/circuit-diagrams/`](../references/circuit-diagrams/) |
| ステージエディター UI 参考 | [`references/stage-editor-ui/`](../references/stage-editor-ui/)（Git 管理） |
| プロトタイプ素案 | `sketches/ui-drafts/gemini-Prototype_StaticHTMLCSS_2026-06-12_1900.html`（gitignore） |
| 壁打ち文脈 | `sketches/ui-drafts/gemini-DevelopmentContext_2026-06-12_1913.md`（gitignore） |
| ABC 五線譜・移調（別プロジェクト） | [`music-studio`](../../music-studio/) — abcjs、Spotlight Lab / `lib/instrument-rules.ts` |
