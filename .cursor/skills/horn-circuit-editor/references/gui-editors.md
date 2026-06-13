# GUI 回路図作成・ステージエディタ 参考情報

Horn Circuit Editor の UX・操作モデルを設計する際の参考情報。

---

## 2D 方眼グリッド・タイル塗り（代表例）

Horn Circuit Editor の操作イメージの**正**。曲線なし・1 マス 1 タイル・方眼が明確な FC エディットモード。

| ゲーム | 参考にする点 | 画像 |
|--------|--------------|------|
| **FC ナッツ&ミルク** | パレット → 方眼上にタイル配置 | [`stageeditor_FC-NutsMilk-01.png`](../../../../references/stage-editor-ui/stageeditor_FC-NutsMilk-01.png) |
| **FC ロードランナー** | タイル種別ごとの格子配置、1 画面固定グリッド | [`stageeditor_FC-RoadRunner-01.png`](../../../../references/stage-editor-ui/stageeditor_FC-RoadRunner-01.png) |
| **FC マッハライダー** | DESIGN キャンバス + パーツパレット | [`stageeditor_FC-MachRider-01.png`](../../../../references/stage-editor-ui/stageeditor_FC-MachRider-01.png) |
| FC バトルシティ | レンガ・鉄等の種別を方眼に塗る（代表例として位置づけ、画像は未収録） | — |

画像の正本: [`references/stage-editor-ui/`](../../../../references/stage-editor-ui/)（Git 管理）

---

## ゲームエンジン系ステージエディタ（補足）

| 名称 | URL | 参考にする点 |
|-----|-----|------------|
| マリオメーカー系タイル配置 | — | クリック/ドラッグでセルを塗る操作モデル（連続配置） |
| Tiled Map Editor | https://www.mapeditor.org/ | タイルマップエディタの標準 UX |

---

## 電子回路図エディタ

| 名称 | URL | 参考にする点 |
|-----|-----|------------|
| KiCad | https://www.kicad.org/ | ノード/エッジの JSON 設計・ネットリスト出力 |
| Logisim | （追記予定） | 教育用回路エディタの操作 UX |
| draw.io (diagrams.net) | https://www.diagrams.net/ | グリッドベース配線・コーナー表現 |

---

## タイルマップエディタ

| 名称 | URL | 参考にする点 |
|-----|-----|------------|
| Tiled | https://www.mapeditor.org/ | タイルセット・レイヤー・JSON 出力形式 |
| LDtk | https://ldtk.io/ | モダンなタイルマップ UX |

---

## 観察メモ

| 日付 | 対象 | 気づき |
|------|------|--------|
| 2026-06-13 | FC 3 本のエディットモード記事スクショ | `references/stage-editor-ui/` に移行。方眼 + パレット + 種別選択 |
| 2026-06-13 | FC vs ホルン部品粒度 | FC は 1 マス = 1 部品。ホルンは MVP も原子タイル、MVP 後に複合部品（HANDOFF §3） |

---

*調査するたびに本ファイルを更新する。UX 参考スクショは [`references/stage-editor-ui/`](../../../../references/stage-editor-ui/) に置く（Git 管理）。自作プロトタイプは gitignore の `sketches/ui-drafts/`。*
