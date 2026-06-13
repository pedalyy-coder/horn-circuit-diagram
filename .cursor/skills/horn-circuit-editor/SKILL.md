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

**推奨: CSS Grid + div**（24×12 = 288 セル規模、デバッグ容易）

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

`valve` / `u-slide` のセルをクリック → `label` / `detourLength` 編集ポップアップ。

### Step 8: JSON エクスポート（tiles のみ）

`grid.tiles` を走査して JSON 生成 → `<a download>` でダウンロード。

### Step 9: ネットリスト自動導出

`deriveNetlist(tiles)` を純関数として実装。

```
1. valve / u-slide / source / sink → nodes に登録
2. 隣接ポートが向き合う場合 → pipe-h / corner-* を BFS で辿りエッジ生成
3. cross → N-S 軸・W-E 軸を独立エッジ
4. length = 経路上タイルの length プロパティ合計
```

### Step 10: JSON インポート

JSON ファイル読み込み → `state.grid` を更新 → グリッド再描画。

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

## JSON スキーマ（詳細は HANDOFF.md §5）

```jsonc
{
  "meta": { "name": "", "baseLengthBb": 270, "baseMidiNoteBb": 46 },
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
- プロトタイプ素案: `sketches/ui-drafts/gemini-Prototype_StaticHTMLCSS_2026-06-12_1900.html`（gitignore）
- 壁打ち文脈: `sketches/ui-drafts/gemini-DevelopmentContext_2026-06-12_1913.md`（gitignore）
