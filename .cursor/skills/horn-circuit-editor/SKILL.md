---
name: horn-circuit-editor
description: フレンチホルン管路回路図エディター（index.html）の実装ガイド。「実装して」「エディターを作って」「index.htmlを編集して」「Step N を進めて」と依頼された際に使用する。
---

# Horn Circuit Editor — 実装ガイド

設計の全合意内容は [`HANDOFF.md`](../../HANDOFF.md) が正本。本ファイルはエージェント向けの実装手順書。

## 依存

なし（バニラ JS・単一 HTML ファイル）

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

### 状態オブジェクト（最小構成）

```js
const state = {
  grid: { cols: 24, rows: 12, cellSize: 48, tiles: {} },  // tiles: "x,y" -> tile
  selectedType: "pipe-h",
  selectedSystem: "shared",
  isDragging: false,
};
```

---

## 実装ステップ（推奨順）

### Step 1: グリッド描画方式を決定

**決定: CSS Grid + div**（24×12 = 288 セル規模、デバッグ容易）。UX 参考は [`references/stage-editor-ui/`](../../references/stage-editor-ui/)。

### 部品粒度

- **MVP（Step 2–10）:** 1 セル = 1 原子タイル。FC エディットモード同型の塗り UX。
- **MVP 後（Step 11–13）:** マクロ配置 → `component` フットプリント → `pipe-run`。詳細は HANDOFF.md §3「原子タイルと複合部品」。

### Step 2: HTML 骨格

ツールバー・パレット・グリッドエリアの div 構造を作る。

### Step 3: グリッド表示

`cols × rows` の `div.cell` を生成。クリックで `selectedType` のタイルを塗る。

### Step 4: パレット UI + system 色選択

タイル選択ボタン一覧 + system ラジオボタン（bb / f / highF / shared）。

### Step 5: ドラッグ対応

`mousedown` → `mousemove` → `mouseup` でセルを連続塗り。

### Step 6: タイルの SVG アイコン描画

直線と直角のみ。各 `type` ごとにインライン SVG を `div.cell` 内に描画。

### Step 7: バルブ/スライドのポップアップ編集

`valve` をダブルクリック → `label`, `valveNumber`, `semitonesDown`（任意）, `nodeId` を編集。  
`u-slide` → `label`, `nodeId` のみ（`detourLength` は使わない）。

### Step 8: JSON エクスポート（tiles のみ）

`grid.tiles` を走査して JSON 生成 → `<a download>` でダウンロード。

### Step 9: ネットリスト自動導出

`deriveNetlist(tiles)` を純関数として実装。

```
1. valve / u-slide / source / sink → nodes に登録
2. 隣接ポートが向き合う場合 → pipe-h / corner-* を BFS で辿りエッジ生成
3. cross → N-S 軸・W-E 軸を独立エッジ
4. エッジ `length` はトポロジー用（既定 0）。音程は Phase 3 で `meta.baseLengthBb` + 採用 f から計算
```

### Step 10: JSON インポート

JSON ファイル読み込み → `state.grid` を更新 → グリッド再描画。

### Step 11–13: MVP 後（Phase 1b）

HANDOFF.md §3 参照。MVP 完了後に着手。

| Step | 内容 |
|------|------|
| 11 | マクロ配置（原子タイルのまま 1 操作で複数セル） |
| 12 | `type: "component"` + `w`/`h` フットプリント |
| 13 | `type: "pipe-run"` + `span` |

`deriveNetlist()` 拡張: 複合部品を仮想原子タイルへ展開してから既存の隣接走査を実行。

---

## タイルポートテーブル（定数として実装）

```js
const TILE_PORTS = {
  "pipe-h":    ["W", "E"],
  "pipe-v":    ["N", "S"],
  "corner-ne": ["N", "E"],
  "corner-nw": ["N", "W"],
  "corner-se": ["S", "E"],
  "corner-sw": ["S", "W"],
  "valve":     ["W", "E", "S"],
  "u-slide":   ["N", "N"],   // 左右2本
  "cross":     ["N", "S", "W", "E"],
  "source":    ["E"],
  "sink":      ["W"],
};
```

## system 色テーブル（定数として実装）

```js
const SYSTEM_COLORS = {
  bb:     "#4a90d9",  // 青
  f:      "#e87040",  // オレンジ
  highF:  "#6ab04c",  // 緑
  shared: "#888888",  // グレー
};
```

---

## 音程定数（Phase 3 入力）

```js
const VALVE_SEMITONES = { 1: 2, 2: 1, 3: 3 };  // 名目半音（ラベル・説明用）
const VALVE_F_ADOPTED = { 1: 0.1241, 2: 0.0602, 3: 0.1997 }; // 回路図・加算長の正本（微増 UI で実行時更新）
const semitoneFraction = (n) => Math.pow(2, n / 12) - 1;
// 加算 cm = baseLengthBb * adoptedFraction(valveNumber)
// adoptedFraction(v) = semitoneFraction(n) + slide12MicroPct[v]/100 （v=1,2。3 番は f(4)−f₂）
```

- **採用 f 導出**: HANDOFF §3「3 バルブ金管スライド長導出（代表理論）」— 1+2 GEOMEAN 折衷、3 番は 2+3=4 半音錨
- **`meta.slide12MicroPct`**: `{ "1": 0.16, "2": 0.07 }`（% ポイント）。エクスポート/インポートで `VALVE_F_ADOPTED` 再計算
- **スライド長ガイド**（`#slide-guide`）: Step 1–9。Step 6 微増 UI — 長さ 0.1% / セント 2¢
- `u-slide`: トポロジーのみ。`detourLength` は 0 扱い
- 微調整: Phase 4 スライドアジャスター。大きな差: 模式図に部品追加 + `semitonesDown`

## JSON スキーマ（詳細は HANDOFF.md §5）

```jsonc
{
  "meta": {
    "name": "",
    "baseLengthBb": 270,
    "baseMidiNoteBb": 46,
    "slide12MicroPct": { "1": 0.16, "2": 0.07 }
  },
  "grid": {
    "cols": 24, "rows": 12, "cellSize": 48,
    "tiles": [
      { "x": 0, "y": 4, "type": "source", "system": "shared", "nodeId": "mouthpiece" }
    ]
  },
  "nodes": [...],   // 自動導出
  "edges": [...],   // 自動導出
  "levers": {}      // MVP では手動追記
}
```

---

## 参考資料

- 設計合意の正本: [`HANDOFF.md`](../../HANDOFF.md)
- 外部リンク集: [`references/external-links.md`](references/external-links.md)
- GUI エディタ参考: [`references/gui-editors.md`](references/gui-editors.md)
- 回路図参照画像: [`references/circuit-diagrams/`](../../references/circuit-diagrams/)
- ステージエディター UI 参考: [`references/stage-editor-ui/`](../../references/stage-editor-ui/)（FC エディットモードスクショ）
- プロトタイプ素案: `sketches/ui-drafts/gemini-Prototype_StaticHTMLCSS_2026-06-12_1900.html`（gitignore）
- 壁打ち文脈: `sketches/ui-drafts/gemini-DevelopmentContext_2026-06-12_1913.md`（gitignore）
