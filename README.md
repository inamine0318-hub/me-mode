# me-mode

既存の別プロジェクトとは完全に分離した、新規独立プロジェクト用のリポジトリです。

**公開 URL:** https://inamine0318-hub.github.io/me-mode/

## 主な機能

- **カウンター**: ラベル設定、目標値・進捗バー、`−1` / `＋1` / `＋5` / `＋10`、直近6件の増減履歴、`戻す（Undo）`、リセット
- **クイックメモ帳**: 追加（`Ctrl` / `Cmd + Enter` 対応）、ピン留め、インライン編集、検索絞り込み、個別コピー、削除、全件コピー、JSON書き出し
- **データ保存**: ブラウザ内（`localStorage`）のみ。サーバー送信なし。
- **PWA 対応**: `manifest.webmanifest` と `icon.svg` を備え、スマホのホーム画面に追加して利用可能

## ディレクトリ構成

```text
satellite-web/
├── .github/workflows/deploy.yml  # GitHub Pages 自動公開ワークフロー
├── public/
│   ├── index.html                # ME MODE 本体（1ページ完結）
│   ├── manifest.webmanifest      # PWA マニフェスト
│   └── icon.svg                  # アプリアイコン
├── src/                          # 今後の開発コード配置用
├── docs/                         # 設計・仕様メモ用
├── .gitignore
└── README.md
```

## 分離方針

- グローバルな Git 設定（`git config --global`）は変更しません。
- このリポジトリの `user.name` / `user.email` は `git config --local` で個別設定済みです。
- GitHub Pages の公開対象は `public/` 配下のみに限定しています。
