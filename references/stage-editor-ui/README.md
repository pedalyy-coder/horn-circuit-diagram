# ステージエディター UI 参考画像

2D 方眼グリッド・タイル塗り型の**エディットモード** UX 参考。Horn Circuit Editor の操作イメージ（パレット + 格子 + クリック配置）の根拠。

**Git 管理対象**（Cursor / エージェントが参照可能）。回路トポロジー用の [`../circuit-diagrams/`](../circuit-diagrams/) とは別系統。

---

## 代表例（位置づけ）

| ゲーム | 本フォルダの画像 | 参考にする点 |
|--------|------------------|--------------|
| FC ナッツ&ミルク | `stageeditor_FC-NutsMilk-01.png` | 方眼上のタイル配置、パレットから種別選択 |
| FC ロードランナー | `stageeditor_FC-RoadRunner-01.png` | レンガ・はしご等の**タイル種別**を格子に配置 |
| FC マッハライダー | `stageeditor_FC-MachRider-01.png` | DESIGN キャンバス + COURSE PARTS パレットの二領域 |

※ バトルシティ同様の「タイル種別を方眼に塗る」パターンは、上記3本および [`gui-editors.md`](../../.cursor/skills/horn-circuit-editor/references/gui-editors.md) の代表例表を参照。

---

## ファイル一覧

| ファイル | ソース | 参考にする点 |
|----------|--------|--------------|
| `stageeditor_FC-NutsMilk-01.png` | エディットモード紹介記事（FC ナッツ&ミルク） | 画面作成機能の説明、10 種タイルのパレット表、カーソル移動 + A/B で種別切替 |
| `stageeditor_FC-RoadRunner-01.png` | エディットモード紹介記事（FC ロードランナー） | 1 画面分の固定格子、10 種キャラ（レンガ・はしご・金塊等）の配置ルール |
| `stageeditor_FC-MachRider-01.png` | エディットモード紹介記事（FC マッハライダー） | デザインモード操作表、DESIGN 領域へのパーツ配置、パレット格子 |

---

## 本プロジェクトとの対応

| FC エディットモード | Horn Circuit Editor |
|---------------------|---------------------|
| 方眼 / 固定格子 | `grid.cols × grid.rows` の等間隔セル（模式図） |
| 1 マス = 1 部品 | **MVP:** 1 セル = 1 原子タイル。**MVP 後:** 複数セル占有の複合部品（HANDOFF §3） |
| パレットのタイル種別 | `pipe-h`, `corner-ne`, `valve` 等 |
| クリック / カーソルで配置 | マウスクリック・ドラッグでセルを塗る |
| タイル種別の色分け | `system`（bb / f / highF / shared） |

実装方式: **CSS Grid + div**（288 セル規模）。見た目の参考は本フォルダ、部品粒度の拡張は [`HANDOFF.md`](../../HANDOFF.md) §3。

---

## 追加時の命名規則

```
stageeditor_{ソース}-{連番}.png
```

例: `stageeditor_FC-BattleCity-01.png`

追加したら本 README の表と [`gui-editors.md`](../../.cursor/skills/horn-circuit-editor/references/gui-editors.md) を更新する。
