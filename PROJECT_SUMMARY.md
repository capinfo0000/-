# Bubble プラグイン開発プロジェクト まとめ

## 1. プロジェクト概要

Bubble.io 向けプラグインを共同開発し、売上を分配するプロジェクト。

- パートナー: NoCode Monster さん（Bubble コントリビューター、日本拠点）
- 契約形態: レベニューシェア（共同運用）
- 自分の役割: JavaScript コード開発 + Bubble への登録・公開
- Claude の役割: JavaScript コード作成のサポート

## 2. パートナー情報（NoCode Monster さん）

| 項目 | 内容 |
|---|---|
| 拠点 | 日本 |
| 登録日 | 2024年11月21日 |
| 公開プラグイン数 | 10個 |
| ★5.0 評価 | 3つ |
| 価格帯 | $3〜$10（無料1個） |

### 既存ラインナップ

| プラグイン名 | DL数 | 評価 | 価格 |
|---|---|---|---|
| Draggable floating group | 36 | - | $4 |
| Simple Parallax Hover Tilt | 61 | - | $3 |
| WEBP Converter | 92 | 5.0 | $8 |
| Simple FabricJS Canvas - Draw | 65 | - | $4 |
| Skeleton Preloader | 64 | - | $5 |
| WordPress Connector | 66 | - | $10 |
| WordPress Media File uploader | 61 | - | $3 |
| Popup Position Customizer | 73 | 5.0 | $4 |
| Right Click Context Menu Custom | 96 | 5.0 | $5 |
| Native Share | 56 | - | Free |

得意分野: 画像処理・DOM操作・WordPress連携・Web標準API系

## 3. Bubble プラグイン開発とは

Bubble.io（ノーコードWebアプリ作成ツール）の機能拡張プログラムを JavaScript で作る仕事。

### 主な種類

| 種類 | 内容 |
|---|---|
| Element プラグイン | UI部品（ボタン、入力、Canvasなど） |
| Action プラグイン | ワークフロー実行用ロジック |
| API Connector | 外部APIとの接続 |

### Bubble 独自のお作法

- `instance.data` / `instance.publishState()` / `instance.triggerEvent()`
- Element の3関数: `initialize` / `update` / `preview`
- Shared headers で外部ライブラリを `<script>` 読み込み
- リスト型は `properties.bubble.list_length()` などの専用イテレータ
- npm 不可、CDN経由か直接貼り付け

## 4. 売れやすいプラグインの傾向

| カテゴリ | 例 |
|---|---|
| 決済系 | Stripe拡張、定期課金 |
| 認証系 | Google/Apple/LINEログイン |
| AI連携 | ChatGPT、画像生成、音声認識 |
| ファイル処理 | PDF生成、Excel出力、画像圧縮 |
| 可視化 | Chart.js、ApexCharts |
| 地図系 | Google Maps拡張 |
| エディタ系 | リッチテキスト、Markdown |

## 5. 運用フロー

```
1. お題決定（共同で相談）
2. Claude が JavaScript コードを書く
3. コードを受け取る
4. 共有 Bubble アカウントにログイン
5. Plugin Editor にコード貼り付け
6. テスト → マーケットプレイス公開
7. 売上分配
8. コードは個人ポートフォリオに蓄積
```

## 6. リポジトリ運用方針

### 現在の状態

| 項目 | 内容 |
|---|---|
| ローカルパス | `/home/user/-` |
| リモート | `capinfo0000/-` |
| 作業ブランチ | `claude/bubble-contributor-work-Bgtcd` |
| デフォルトブランチ | `main` |

### 構成案

```
/home/user/-/
├── README.md
├── PROJECT_SUMMARY.md       このファイル
├── _template/               プラグイン雛形
├── plugins/
│   └── 001-xxx/
│       ├── code.js
│       ├── headers.html
│       └── README.md        貼り付け手順
├── snippets/                使い回しコード
├── learnings/               Bubble運用メモ
└── ideas/                   次のネタ帳
```

### 共有方針

- コードは共有しない（個人ポートフォリオとして蓄積）
- 履歴管理は git で

## 7. 技術的に対応可能な範囲

- Element / Action プラグイン全般
- Canvas / 画像処理（WEBP変換、Fabric描画）
- DOM操作（ドラッグ、ホバー、コンテキストメニュー）
- 外部API連携（WordPress、REST API全般）
- Web標準API（Share、Clipboard、File、IntersectionObserver）
- AI連携（ChatGPT、Claude API、画像生成系）
- 決済（Stripe）
- WordPress 連携全般

## 8. 現在の課題・未決事項

### 技術面

- [x] リポジトリ初期化（README、PROJECT_SUMMARY 作成、main ブランチ確立）
- [ ] `_template/` 作成、`.gitignore` 追加

### ビジネス面（次回打ち合わせで握る）

- [ ] 収益分配比率（50/50？）
- [ ] 支払いタイミング（月次？売上ごと？）
- [ ] コードの著作権
- [ ] 作業範囲（新規開発のみ？バグ修正含む？）
- [ ] ロイヤリティ期間（永久？1年？）
- [ ] NDA / 秘密保持の有無

### 開発面

- [ ] 1個目のプラグインのお題決定
- [ ] パートナーから既存プラグインのコードサンプルをもらう（コードスタイル合わせ）

## 9. 次のアクション

| 優先度 | アクション |
|---|---|
| 高 | 1個目のプラグインのお題を決める |
| 中 | ビジネス条件（収益分配・著作権など）を握る |
| 中 | パートナーから既存プラグインのコードサンプルを入手 |
| 低 | `_template/` 作成、運用ルール文書化 |
