# Horn Circuit Diagram — 申し送り書

> このファイルはリポジトリ内での実装開始前に確認すること。
> グリルミーセッション + srcルート作業での合意内容をまとめたもの。

---

## 1. プロジェクト概要

フレンチホルンの管路構造（B♭管 / F管 / 高F管など）を  
**グリッドベースのタイルエディター**で組み立て、**JSON ネットリスト**として出力するツール。

電子回路図エディタに最も近いデータ構造。抵抗値 = 管長、スイッチ = バルブ。

---

## 2. 技術スタック

| 項目 | 決定内容 |
|------|---------|
| プラットフォーム | **単一 HTML/JS ファイル**（ビルドツールなし、バニラ JS） |
| ビルドツール | なし（MVP）。Phase 2 以降で Vite 等を検討 |
| スタイリング | インライン `<style>` タグ |
| グリッド描画 | **CSS Grid + div**（24×12 = 288 セル、2026-06-13 決定） |
| 部品粒度（MVP） | **1 セル = 1 原子タイル**（FC エディットモード同型の配置 UX） |
| 部品粒度（MVP 後） | **複数セル占有の複合部品**（フットプリント）を `grid.tiles` に拡張 |

---

## 3. 決定済み設計

| 項目 | 決定内容 |
|------|---------|
| MVP スコープ | **エディターのみ** + JSON エクスポート（プレイヤーは Phase 2） |
| 見た目 | グリッドがはっきりしたゲーム風、**曲線なし**、直線と直角のみ |
| タイル配置方式 | マリオメーカー方式（クリック/ドラッグでセルを塗る） |
| JSON スキーマ | ノード＋エッジのグラフ構造（下記参照） |
| U字管の扱い | バルブとは**別の独立ノード**（`type: "u-slide"`）。**拓扑のみ** — `detourLength` は持たない（0 扱い） |
| バルブの音程効果 | 標準は **`valveNumber`（1/2/3）→ 半音定数 lookup**。非標準部品のみ `semitonesDown` を明示 |
| レイヤー表現 | 1枚のグリッドに全レイヤーを並べ、**色（system）で区別** |
| 管の分岐 | **なし**（バルブで切り替えるのみ、T字分岐タイルは不要） |
| 模式図と管長 | **描画上の距離 ≠ 物理管長**。グリッドは等間隔のデフォルメ模式図。音程は **`meta.baseLengthBb` + バルブ半音 + スライド微調整** で計算（タイルに cm を散在させない） |
| 部品粒度（MVP） | **1 セル = 1 原子タイル**。複合部品・マクロ配置は MVP 後（Step 11–13） |

### 模式図と物理管長の分離

電子回路図と同様、**見た目（接続関係）** と **物理量（管長）** は別レイヤーで扱う。

- **グリッド上のタイル配置** — 接続トポロジー・バルブ順を読みやすく示す模式図。セル間距離は等間隔（`cellSize`）でよい。現物の管長比に合わせない
- **音程計算（Phase 3）** — `meta.baseLengthBb` を基準に、ON バルブの半音効果と Phase 4 スライド微調整から有効管長を導出。ネットリストのエッジ `length` は拓扑用（既定 0）

### 音程・スライド長の 3 層モデル（2026-06-13 決定）

| 層 | 手段 | データ |
|----|------|--------|
| **1. 離散シフト** | バルブ ON/OFF | `meta.baseLengthBb` + `valveNumber` → 半音 lookup |
| **2. 連続微調整** | 抜差管スライド（Phase 4） | `slides` 定義（mm 引き → cm 加算） |
| **3. 構造変更** | 模式図に部品追加 | 新 `valve` + `u-slide`（拓扑）。非標準効果は `semitonesDown` |

**標準バルブ半音 lookup（`valveNumber` → 下げる半音数）:**

| valveNumber | 効果 | 追加率 \(f = 2^{n/12} - 1\) |
|-------------|------|------------------------------|
| 1 | 全音（2 半音） | ≈ 12.3% |
| 2 | 半音（1 半音） | ≈ 5.9% |
| 3 | 1.5 全音（3 半音） | ≈ 18.9% |

```js
const VALVE_SEMITONES = { 1: 2, 2: 1, 3: 3 };
const fraction = (n) => Math.pow(2, n / 12) - 1;
// バルブ ON 時の加算長（参考 cm）= baseLengthBb * fraction(semitonesDown ?? VALVE_SEMITONES[valveNumber])
```

- **`u-slide` / `detourLength`**: 機械部品として U字管に長さはあるが、JSON には載せない（全長管理を `baseLengthBb` 1 本に集約）
- **`semitonesDown`**: lookup に無い追加部品（層 3）向けの escape hatch
- **スライド長ガイド画面**: 上記公式の説明・可視化（別タブ）。算出 cm/mm は表示専用（タイルへ書き戻さない）

**スライド長の定義順序（2026-06-13 合意 — 次スレッドで作り込み）:**

スライド長は **いきなり実長（mm）に進まない**。必ず次の 2 段階で扱う。

| 段階 | 内容 | 例 |
|------|------|-----|
| **1. 相対定義** | 基本長 `baseLengthBb` に対する比率・半音から導く **無次元の f** | 2番: `f = 2^(1/12) - 1 ≈ 5.9%` |
| **2. 実長化** | `baseLengthBb`（および楽器スケール）を入力した **後** に cm / mm へ換算 | `270 cm × 0.059 ≈ 16 cm` |

ガイド UI もこの順序に沿う（Step 1–3: 相対・公式 → 最終 Step: 基準長を入れて初めて mm/cm 表示）。Phase 4 スライドアジャスターの `unitLength` も、相対オフセットから実長へ写像する位置づけとする。

**Phase 3 有効管長（案）:**

```
L = meta.baseLengthBb
  + (F管ルート時) meta.fExtraLength
  + Σ baseLengthBb * fraction(各 ON バルブの半音)
  + Σ スライド引き量 * unitLength   // Phase 4
```

複数バルブ ON は半音の足し算で近似（教育・模式図用途）。実測との差は層 2 スライドまたは層 3 部品追加で吸収する。

ホルン外観上のバルブ位置（1・2・3）は機種間でほぼ共通だが、内部管路の取り回し（1→2→3 か 3→2→1 か、メーカーごとの個性）は異なる。`references/circuit-diagrams/` の参照画像も現物比ではなくデフォルメした模式図であり、**トポロジー検証用**として使う。

### 原子タイル（MVP）と複合部品（MVP 後）

FC ステージエディター（`references/stage-editor-ui/`）は **1 マス = 1 部品**。操作 UX（方眼・パレット・塗り）はこれに倣う。

ホルン回路模式図では、参照画像のとおり **複数マスにまたがるがつながった 1 装置**として読める部品がある。MVP 後に `grid.tiles` を拡張する。

| 段階 | データモデル | 配置 UX |
|------|-------------|---------|
| **MVP** | 1 セル 1 レコード（`pipe-h`, `valve`, `u-slide` 等） | マリオメーカー方式。`valve` と `u-slide` は別セルに手置き |
| **MVP 後 Step 11** | 同上（原子タイルのまま） | **マクロ配置** — 1 操作で `valve` + 直下 `u-slide` 等をセット配置 |
| **MVP 後 Step 12** | `type: "component"` + `w`/`h` フットプリント | 選択・削除・編集が装置単位。外縁ポートのみネットリスト接続 |
| **MVP 後 Step 13** | `type: "pipe-run"` + `span` | 長い直管を 1 レコードで保持（導出時に原子タイルへ展開可） |

**SSoT は常に `grid.tiles`。** 複合部品導入後も `deriveNetlist()` は（1）複合を仮想原子タイルへ展開 →（2）既存の隣接走査、の 2 段で後方互換を保つ。

#### 複合部品スキーマ（MVP 後・案）

```jsonc
{
  "x": 2, "y": 4,
  "type": "component",
  "componentKind": "valve-with-slide",
  "w": 1, "h": 2,
  "system": "shared",
  "nodeId": "v_div",
  "label": "分",
  "valveNumber": 2,
  "ports": [
    { "dir": "W", "at": [0, 0] },
    { "dir": "E", "at": [0, 0] },
    { "dir": "S", "at": [0, 1] }
  ]
}
```

```jsonc
{
  "x": 5, "y": 4,
  "type": "pipe-run",
  "axis": "h",
  "span": 4,
  "system": "bb",
  "length": 120
}
```

---

## 4. タイルパレット

| タイル名 | `type` 値 | ポート | 備考 |
|---------|----------|-------|------|
| 水平直管 | `pipe-h` | W, E | |
| 垂直直管 | `pipe-v` | N, S | |
| コーナー NE | `corner-ne` | N, E | |
| コーナー NW | `corner-nw` | N, W | |
| コーナー SE | `corner-se` | S, E | |
| コーナー SW | `corner-sw` | S, W | |
| バルブ | `valve` | W=入力, E=直進, S=迂回 | `valveNumber`（1/2/3）または `semitonesDown`（非標準） |
| U字スライド | `u-slide` | N×2（左右） | バルブ S ポート先。**拓扑のみ**（`detourLength` なし） |
| クロス | `cross` | N-S（管A）, W-E（管B）、接続なし | 管が立体交差 |
| マウスピース | `source` | E | 入力端点 |
| ベル | `sink` | W | 出力端点 |
| 消しゴム | `eraser` | - | セルを削除 |

---

## 5. JSON スキーマ

**設計の肝：** `grid.tiles` が正（エディターで操作する唯一の真実）。  
`nodes` / `edges` は `grid.tiles` の隣接関係から自動導出し、エクスポート時に付与する。

```jsonc
{
  "meta": {
    "name": "Alexander 103 B/低F Double",
    "baseLengthBb": 270,
    "baseMidiNoteBb": 46,
    "fExtraLength": 100
  },

  "grid": {
    "cols": 24,
    "rows": 12,
    "cellSize": 48,
    "tiles": [
      {
        "x": 0, "y": 4,
        "type": "source",
        "system": "shared",
        "nodeId": "mouthpiece"
      },
      {
        "x": 2, "y": 4,
        "type": "valve",
        "system": "shared",
        "nodeId": "v_div",
        "label": "分"
      },
      {
        "x": 4, "y": 4,
        "type": "valve",
        "system": "bb",
        "nodeId": "v2_bb",
        "label": "2",
        "valveNumber": 2
      },
      {
        "x": 4, "y": 5,
        "type": "u-slide",
        "system": "bb",
        "nodeId": "v2_bb_slide"
      }
    ]
  },

  "nodes": [
    { "id": "mouthpiece",   "type": "source",  "label": "マウスピース" },
    { "id": "v_div",        "type": "valve",   "label": "分" },
    { "id": "v2_bb",        "type": "valve",   "label": "2", "valveNumber": 2 },
    { "id": "v2_bb_slide",  "type": "u-slide" }
  ],
  "edges": [
    { "from": "mouthpiece", "fromPort": "E", "to": "v_div",       "toPort": "W", "length": 0 },
    { "from": "v_div",      "fromPort": "S", "to": "v2_bb_slide", "toPort": "N", "length": 0 }
  ],

  "levers": {
    "thumb":  { "name": "親指(n/F)",  "targetValves": ["v_div", "v_merge"] },
    "lever1": { "name": "1番レバー",  "targetValves": ["v1_bb", "v1_f"] },
    "lever2": { "name": "2番レバー",  "targetValves": ["v2_bb", "v2_f"] },
    "lever3": { "name": "3番レバー",  "targetValves": ["v3_bb", "v3_f"] }
  }
}
```

---

## 6. ネットリスト自動導出ルール

```
1. 全タイルを走査し、type が valve / u-slide / source / sink のものを nodes に登録する
2. 隣接セルのポートが向き合っている場合（例: タイルAのEポート ↔ タイルBのWポート）、
   間にある pipe-h / corner-* タイルを辿ってエッジを生成する
3. cross タイルはN-S軸とW-E軸を独立した2本のエッジとして扱う
4. エッジの `length` は拓扑用。**既定 0**（音程は Phase 3 で `meta` + バルブ半音から計算）
5. `u-slide` ノードに `detourLength` は付与しない
```

---

## 7. UI 構成

```
┌──────────────────────────────────────────────────────────────────┐
│ [エディター|スライド長ガイド] [ファイル名] [基準管長] [JSON入出力] │  ← ツールバー
├──────────┬───────────────────────────────────────────────────────┤
│  パレット │                                                       │
│          │         グリッドエリア / スライド長ガイド               │
│ ■ pipe-h │   （ダブルクリックで valve 等を編集）                  │
│ ◎ valve  │                                                       │
│ ∪ slide  │                                                       │
│ ...      │                                                       │
└──────────┴───────────────────────────────────────────────────────┘
```

- タイル選択 → system（色）選択 → グリッドをクリック/ドラッグ で塗る
- **valve** をダブルクリック → `label`, `valveNumber`, `semitonesDown`（任意）, `nodeId` を編集
- **u-slide** をダブルクリック → `label`, `nodeId` のみ（`detourLength` は編集しない）
- **スライド長ガイド** タブ — `2^(n/12)-1` の導出と参考 cm を表示（KaTeX）
- JSON出力 → 自動導出したネットリストを含む JSON をダウンロード

---

## 8. 未決事項

| # | 論点 | 推奨案 | 優先度 |
|---|------|--------|--------|
| 1 | ~~グリッド描画方式~~ | **CSS Grid + div**（決定） | — |
| 2 | ~~タイルごとの管長入力~~ | **決定**: cm はタイルに持たない。`baseLengthBb` + `valveNumber` lookup + Phase 4 スライド | — |
| 3 | 既存 `instrumentMaster` との互換性 | 新スキーマで作り、プレイヤー側でアダプターを噛ませる | Phase 2 |
| 4 | レバー定義のエディター対応 | MVP では JSON を手動追記 | Phase 2 |
| 5 | グリッドサイズの可変 | ツールバーで列数×行数を入力 | MVP で対応 |
| 6 | バルブの向き回転 | まず右向き固定で実装して様子を見る | Phase 2 |
| 7 | 複合部品の `componentKind` 一覧 | まず `valve-with-slide`。追加は参照画像から | MVP 後 Step 12 |
| 8 | `pipe-run` の導出 | エクスポート時に `pipe-h`×span へ展開 | MVP 後 Step 13 |
| 9 | 複合部品の部分削除 | 装置単位削除のみ（MVP 後初期） | MVP 後 |

---

## 9. 実装順序（推奨）

```
Step 1. グリッド描画方式を決定
Step 2. 空の HTML ファイル骨格を作る
Step 3. グリッド表示（セルのクリックで色が変わる程度）
Step 4. パレット UI + system（色）選択
Step 5. ドラッグ対応
Step 6. タイルの SVG アイコン描画（直線＋直角のみ）
Step 7. バルブ/スライドのポップアップ編集
Step 8. JSON エクスポート（tiles のみ）
Step 9. ネットリスト自動導出ロジック
Step 10. JSON インポート（読み込み）
```

### MVP 後（Phase 1 拡張）

```
Step 11. マクロ配置（原子タイルのまま 1 操作で複数セル配置）
Step 12. 複合部品 type: "component" + フットプリント（w×h）
Step 13. 直管ラン type: "pipe-run" + span
```

---

## 10. フェーズ区分

| Phase | 内容 |
|-------|------|
| **1 (MVP)** | グリッドエディター + JSON エクスポート/インポート（**原子タイルのみ**） |
| **1b** | マクロ配置・複合部品・pipe-run（Step 11–13） |
| **2** | JSON を読み込んでバルブ操作できるプレイヤー |
| **3** | 管長計算・音高表示エンジン（`baseLengthBb` + バルブ半音 + スライド。プロトタイプ HTML の UI 参考） |
| **4** | レバー定義エディター・**スライドアジャスター**（層 2: 連続微調整） |

---

## 11. 参考資料

- 試作 HTML シミュレーター: `sketches/ui-drafts/gemini-Prototype_StaticHTMLCSS_2026-06-12_1900.html`（gitignore・ローカルのみ）
  - 壁打ち文脈: `sketches/ui-drafts/gemini-DevelopmentContext_2026-06-12_1913.md`
  - `instrumentMaster` の JSON 構造が実装済み
  - 対数音高計算エンジンが Phase 3 の移植元
- 回路図参照画像: `references/circuit-diagrams/`（22 枚、デフォルメした模式図）
  - トポロジー・接続パターンの検証用。画面上の距離は現物管長比ではない
  - 例: Alexander 103, Alexander 301, プラーガーシステム B ほか
- ステージエディター UI 参考: `references/stage-editor-ui/`（Git 管理、Cursor 参照可）
  - FC ナッツ&ミルク / ロードランナー / マッハライダーのエディットモード紹介記事スクショ
  - **2D 方眼グリッド・タイル塗り**の UX 代表例（バトルシティも同型として位置づけ）
  - 索引: [`references/stage-editor-ui/README.md`](references/stage-editor-ui/README.md)、[`.cursor/skills/horn-circuit-editor/references/gui-editors.md`](.cursor/skills/horn-circuit-editor/references/gui-editors.md)

---

*srcルート作業終了。次セッションはこのフォルダ内で実装を開始すること。*
