# Horn Circuit Diagram

フレンチホルンの管路構造（B♭管 / F管 / 高F管など）をグリッド上のタイルで組み立て、JSON ネットリストとして出力するエディター。

## 使い方

1. [`index.html`](index.html) をブラウザで開く（ビルド不要）
2. エディタータブでタイルを配置 → **JSON 出力**でダウンロード
3. **JSON 読込**で配置を復元（`grid.tiles` が正。`nodes` / `edges` はエクスポート時に再導出）

## 設計の正本（優先順）

| 優先 | 資料 | 用途 |
|------|------|------|
| 1 | [`HANDOFF.md`](HANDOFF.md) | 設計合意・JSON スキーマ |
| 2 | [`docs/backlog.md`](docs/backlog.md) | Phase / Step 状態 |
| 3 | `git log` | 完了した事実 |
| 4 | [`.cursor/skills/horn-circuit-editor/SKILL.md`](.cursor/skills/horn-circuit-editor/SKILL.md) | エージェント向け実装ガイド |
| 5 | `docs/handoffs/YYYY-MM-DD-nn.md` | スレッド申し送り（gitignore・ローカル） |

新スレッド開始: [`docs/NEW_THREAD_PROMPT.md`](docs/NEW_THREAD_PROMPT.md)

## Phase 状態（要約）

| Phase | 内容 | 状態 |
|-------|------|------|
| **1 (MVP)** | エディター + JSON + スライド長ガイド | **完了** |
| **1b** | マクロ配置・複合部品・pipe-run | 未着手 |
| **2** | プレイヤー（バルブ操作） | 未着手 |
| **3** | Hz・ABC 五線譜・移調記譜 | 未着手 |

詳細は [`docs/backlog.md`](docs/backlog.md)。

## リポジトリ構成

```
index.html          単一 HTML アプリ（エディター + スライド長ガイド）
HANDOFF.md          設計合意
docs/               backlog、新スレッドプロンプト、申し送り（本文 gitignore）
fixtures/           テスト用 JSON（import / export 検証）
references/         参照画像・UI スクショ（Git 管理）
sketches/           プロトタイプ素案（gitignore）
.cursor/            rules / skills（エージェント向け）
```

## フィクスチャ

[`fixtures/README.md`](fixtures/README.md) — 各 JSON の意図と期待される nodes / edges 数。

## 技術制約（MVP）

- バニラ JS・単一 `index.html`（npm / ビルドツールなし）
- `grid.tiles` が唯一の正（SSoT）
