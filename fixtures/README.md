# Fixtures

エディターの import / export 検証用 JSON。**正本は `grid.tiles` のみ**（`nodes` / `edges` はエクスポート時に再導出）。

## 命名

```
fixtures/{category}/{theme}-{description}.json
```

- 小文字・ハイフン区切り
- ルート直下に `test_*.json` を置かない

## 一覧

| ファイル | 内容 | tiles | 期待 nodes | 期待 edges（再 export） |
|----------|------|-------|------------|-------------------------|
| [`netlist/bb-3valve-3slide.json`](netlist/bb-3valve-3slide.json) | B♭ 本線 source→3 valve→sink + 各 valve 下に u-slide | 9 | 8 | 7 |

### bb-3valve-3slide — 期待 edges

| from | fromPort | to | toPort |
|------|----------|-----|--------|
| source_1_2 | E | valve_3_2 | W |
| valve_3_2 | E | valve_4_2 | W |
| valve_3_2 | S | u-slide_3_3 | N |
| valve_4_2 | E | valve_5_2 | W |
| valve_4_2 | S | u-slide_4_3 | N |
| valve_5_2 | E | sink_6_2 | W |
| valve_5_2 | S | u-slide_5_3 | N |

## 検証手順

1. `index.html` を開く
2. JSON 読込 → フィクスチャを選択
3. JSON 出力 → `edges` 本数・接続が上表と一致すること
