# satellite-web

既存の別プロジェクトとは完全に分離した、新規独立プロジェクト用のリポジトリです。

## ディレクトリ構成

```text
satellite-web/
├── .github/workflows/deploy.yml  # GitHub Pages 自動公開ワークフロー
├── public/
│   └── index.html                # カウンター＆メモ帳アプリ（1ページ完結）
├── src/                          # 今後の開発コード配置用
├── docs/                         # 設計・仕様メモ用
├── .gitignore
└── README.md
```

## 既存プロジェクトとの分離方針

- グローバルな Git 設定（`git config --global`）は変更しません。
- このリポジトリのユーザー情報（`user.name` / `user.email`）は `git config --local` で個別設定済みです。
- GitHub Pages の公開対象は `public/` 配下のみに限定しています。

## GitHub Pages 自動公開の設定手順

1. GitHub 上で空の新規リポジトリを作成（README / `.gitignore` / License は追加しない）。
2. リポジトリの **Settings → Pages → Build and deployment → Source** を **GitHub Actions** に設定。
3. このフォルダで `origin` を登録して `main` へ push すると、自動で公開されます。
