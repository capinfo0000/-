# Bubble Plugin Development

Bubble.io 向けプラグインの開発・管理用リポジトリ。

## 概要

Bubble.io のマーケットプレイスで販売するプラグインを JavaScript で開発し、
コードと運用ノウハウを蓄積するためのポートフォリオ。

詳細は [PROJECT_SUMMARY.md](./PROJECT_SUMMARY.md) を参照。

## ディレクトリ構成（予定）

```
.
├── README.md                このファイル
├── PROJECT_SUMMARY.md       プロジェクト全体まとめ
├── _template/               プラグイン雛形
├── plugins/                 プラグイン本体
│   └── 001-xxx/
│       ├── code.js
│       ├── headers.html
│       └── README.md        Bubble Plugin Editor への登録手順
├── snippets/                使い回し用コード片
├── learnings/               Bubble 運用メモ
└── ideas/                   次に作るプラグインのネタ帳
```

## 運用フロー

1. お題決定
2. JavaScript で実装
3. Bubble アカウントにログインし、Plugin Editor へコード貼り付け
4. テスト → マーケットプレイス公開
5. 売上分配
