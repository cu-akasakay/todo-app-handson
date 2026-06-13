# TodoApp Handson

タスク管理アプリケーションのハンズオン用リポジトリです。

## 概要

シンプルなタスク管理アプリケーション。タスクの追加・編集・削除・完了管理ができ、データはブラウザのLocalStorageに保存されます。

## 技術スタック

| 技術 | 用途 |
|------|------|
| HTML | マークアップ・UIの構造 |
| CSS | スタイリング・レイアウト |
| JavaScript | アプリケーションロジック |
| LocalStorage | タスクデータの永続化 |

## 主な機能

- タスクの追加
- タスクの編集
- タスクの削除
- タスクの完了/未完了の切り替え
- ページをリロードしてもデータが保持される（LocalStorage利用）

## 使い方

1. このリポジトリをクローン
   ```bash
   git clone https://github.com/cu-akasakay/todo-app-handson.git
   ```
2. `index.html` をブラウザで開く

## ファイル構成

```
todo-app-handson/
├── index.html    # メインHTML
├── style.css     # スタイルシート
├── app.js        # アプリケーションロジック
└── README.md     # このファイル
```
