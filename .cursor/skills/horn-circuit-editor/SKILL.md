---
name: horn-circuit-editor
description: フレンチホルン管路回路図エディター（index.html）の実装ガイド。「実装して」「index.htmlを編集して」「MVP Step N」「Phase 1b Step N」と依頼された際に使用する。Phase 2 プレイヤー・Phase 3 音高は別スキル。
---

# Horn Circuit Editor — 実装ガイド

設計の全合意内容は [`HANDOFF.md`](../../HANDOFF.md) が正本。本ファイルはエージェント向けの実装手順書。

**Phase 1 MVP（Step 1–10）: 完了**（2026-06-13）。次は Phase 1b Step 11–13 / Phase 2 / Phase 3。

## 依存

なし（バニラ JS・単一 HTML ファイル）

---

## index.html 論理セクション

新規コードは該当セクション内に追加。無関係セクションを触らない。

| セクション | 内容 |
|-----------|------|
| `<style>` | グリッド・パレット・モーダル・ガイド CSS |
| `#main` / エディター | ツールバー、パレット、`#grid`、ドラッグ塗り、`createTileSvg` |
| `<script>` ネットリスト | `TILE_PORTS`, `deriveNetlist`, `deriveEdges`, `traceConduit` |
| `#slide-guide` | スライド長ガイド Step 1–9、KaTeX、微増 UI。**3/4 バルブ切替**・4 番設計錨 3 択（セッションのみ） |

---

## アーキテクチャ概要

```
index.html
├── <style>         グリッド・パレット・system 色・タイル SVG
├── <div id="app">
│   ├── #toolbar    ファイル名 / グリッドサイズ / JSON出力 / JSON読込
│   ├── #palette    タイル選択 + system 色選択 + 消しゴム
│   └── #grid       CSS Grid（cols × rows の div.cell）
└── <script>        状態管理 + イベント + ネットリスト導出
```

### 状態オブジェクト

```js
const state = {
  view: "editor",
  meta: { name, baseLengthBb, baseMidiNoteBb },
  grid: { cols, rows, cellSize, tiles: {} },  // SSoT
  selectedType, selectedSystem,
  isDragging, dragLastKey,
  slide12MicroPct, guideThresholdHigh, guideThresholdLow,
};
```

---

## MVP Step 1–10（Phase 1 — 完了）

| Step | 内容 | 状態 |
|------|------|------|
| 1 | グリッド描画（CSS Grid + div） | 完了 |
| 2 | HTML 骨格 | 完了 |
| 3 | グリッド表示・塗り | 完了 |
| 4 | パレット + system 色 | 完了 |
| 5 | ドラッグ塗り（mousedown/mousemove/mouseup） | 完了 |
| 6 | タイル SVG（`createTileSvg`） | 完了 |
| 7 | valve/u-slide モーダル編集 | 完了 |
| 8 | JSON エクスポート | 完了 |
| 9 | `deriveNetlist` — nodes + edges | 完了 |
| 10 | JSON インポート | 完了 |

### Step 9 — ネットリスト API

```js
deriveNetlist(tilesArray, cols, rows)
// → { nodes: deriveNodes(...), edges: deriveEdges(...) }
```

**edges 導出:** 各 node の外向きポートから `tryConnectFromPort` → 隣接導管を `traceConduit`（`pathKeys` 任意）で辿り、次 node まで接続。**無向 dedupe**（同一物理接続は 1 本）。

**接続視認（Phase 1 拡張 #15）:** ツールバー「接続表示」→ `computeConnectionDiagnostics()`。edge 経路の導管セル `.conn-linked`、向き合うが接続不能な隣接 `.conn-warn`。セッションのみ（JSON 非永続）。

**定数:** `TILE_PORTS`, `CONDUIT_ROUTES`, `PORT_DELTA`, `OPPOSITE_PORT`, `NODE_TYPES`, `CONDUIT_TYPES`

**検証フィクスチャ:** [`fixtures/netlist/bb-3valve-3slide.json`](../../fixtures/netlist/bb-3valve-3slide.json) — 再 export で edges **7 本**。

---

## Phase 1b — Step 11–13（未着手）

HANDOFF.md §3 参照。

| Step | 内容 |
|------|------|
| 11 | マクロ配置（原子タイルのまま 1 操作で複数セル） |
| 12 | `type: "component"` + `w`/`h` フットプリント |
| 13 | `type: "pipe-run"` + `span` |

`deriveNetlist()` 拡張: 複合部品を仮想原子タイルへ展開してから既存の `deriveEdges` を実行。

---

## タイルポートテーブル

```js
const TILE_PORTS = {
  "pipe-h":    ["W", "E"],
  "pipe-v":    ["N", "S"],
  "corner-ne": ["N", "E"],
  "corner-nw": ["N", "W"],
  "corner-se": ["S", "E"],
  "corner-sw": ["S", "W"],
  "valve":     ["W", "E", "S"],
  "u-slide":   ["N", "N"],
  "cross":     ["N", "S", "W", "E"],
  "source":    ["E"],
  "sink":      ["W"],
};
```

## system 色

```js
const SYSTEM_COLORS = {
  bb: "#4a90d9", f: "#e87040", highF: "#6ab04c", shared: "#888888",
};
```

---

## 音程定数（Phase 3 入力）

```js
const VALVE_SEMITONES = { 1: 2, 2: 1, 3: 3 };
const VALVE_F_ADOPTED = { 1: 0.1241, 2: 0.0602, 3: 0.1997 };
```

- **`meta.slide12MicroPct`:** export/import 済
- **ガイド閾値** (`guideThresholdHigh/Low`): UI のみ。**永続化は未実装**（任意タスク）

## JSON スキーマ（HANDOFF.md §5）

```jsonc
{
  "meta": { "name", "baseLengthBb", "baseMidiNoteBb", "slide12MicroPct" },
  "grid": { "cols", "rows", "cellSize", "tiles": [...] },
  "nodes": [...],   // エクスポート時 deriveNodes
  "edges": [...],   // エクスポート時 deriveEdges
  "levers": {}      // MVP では手動追記
}
```

---

## 参考資料

- 設計合意: [`HANDOFF.md`](../../HANDOFF.md)
- 進捗: [`docs/backlog.md`](../../docs/backlog.md)
- フィクスチャ: [`fixtures/README.md`](../../fixtures/README.md)
- 外部リンク: [`references/external-links.md`](references/external-links.md)
- GUI 参考: [`references/gui-editors.md`](references/gui-editors.md)
- 回路図画像: [`references/circuit-diagrams/`](../../references/circuit-diagrams/)
- FC UI 参考: [`references/stage-editor-ui/`](../../references/stage-editor-ui/)
