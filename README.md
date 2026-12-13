# FUCROS（福越鉄道 運行管理システム）

架空鉄道「福越鉄道」向けのダイヤ編成・運行管理・旅客案内システムです。Electron（Windows デスクトップアプリ）および React + TypeScript + Vite で構築されています。

---

## 主な機能

- **ダイヤ編成・時刻表**
  - 路線・駅・列車種別の管理（`LineEditor`）
  - 棒ダイヤ・箱ダイヤ・時刻表表示および編集（`BarDiagram` / `BoxDiagram` / `Timetable` / `DiagramEditor` / `TrainEditor`）
- **運行管理・乗務員支援**
  - CTC モニター・マルチウィンドウ表示（`CTCMonitor`）
  - 乗務員スタフ・運転支援・運行情報管理（`CrewStaff` / `DriverSupport` / `TrafficInfo`）
- **旅客案内・駅務関連**
  - 発車標・サイネージ（`DepartureBoard`）
  - 運賃表・運賃案内ボード（`FareTable` / `FareBoard`）
  - 券売機・きっぷ作成（`TicketMachine` / `TicketCreator`）
- **プロジェクト保存・エクスポート**
  - 独自形式（`.fcdia`）でのプロジェクト保存・読み込み
  - PDF / Excel / 各種デザインデータ（`.fcdsn`）等の出力
- **自動アップデート（インストーラ版）**
  - GitHub Releases 経由での更新チェック・ダウンロード・再起動適用

---

## 技術スタック

- **デスクトップ基盤**: Electron (`electron-builder`, `electron-updater`)
- **フロントエンド**: React, TypeScript, Vite
- **主なライブラリ**: `exceljs`, `xlsx`, `jspdf`, `html2canvas`, `jszip`, `gif.js`

---

## 開発環境のセットアップ・起動

### 前提条件

- Node.js / npm がインストールされていること

### コマンド一覧

```bash
# 依存パッケージのインストール
npm install

# Web（Vite）開発サーバー起動
npm run dev

# Electron アプリとして開発起動
npm run electron:dev

# リント実行
npm run lint
```

---

## ビルド・パッケージング（Windows）

ビルド成果物は `Release-Single/` に出力されます。

```bash
# インストーラ版（NSIS）をビルド
npm run electron:build-installer

# Portable 版（単一 .exe）をビルド
npm run electron:build-single

# インストーラ版と Portable 版の両方をビルド
npm run electron:build-all

# フォルダ形式のパッケージをビルド（electron-packager）
npm run electron:package
```

### GitHub Releases へのアップロード用ファイル

`electron:build-installer` / `electron:build-all` を実行すると、GitHub Releases にアップロードするファイルだけが `Release-Single/v{version}/` フォルダに自動でまとめられます。

- `FUCROS-Setup-v{version}.exe`
- `FUCROS-Setup-v{version}.exe.blockmap`
- `latest.yml`

---

## 自動アップデートと利用規約の運用メモ

### GitHub Releases の参照先設定

1. `package.json` の `build.publish` にある `owner` と `repo` を、リリース配信用の公開（Public）リポジトリに合わせて設定します。
   ```json
   "publish": [
     {
       "provider": "github",
       "owner": "YOUR_GITHUB_OWNER",
       "repo": "YOUR_GITHUB_REPO"
     }
   ]
   ```
2. 自動アップデートは **インストーラ版（NSIS）のみ対応** しています。Portable 版では設定画面に非対応の旨が表示されます。

### 利用規約の扱い

- インストーラ版ではインストールウィザード内（[`「FUCROS」利用規約.txt`](「FUCROS」利用規約.txt) を元にビルド時生成）で事前に同意を求め、初回起動時の二重確認はスキップされます。
- アップデートで [`「FUCROS」利用規約.txt`](「FUCROS」利用規約.txt) を改定した場合は、`src/constants/terms.ts` の `TERMS_VERSION` を更新してください。既存の同意済みユーザーに対してアプリ起動時に再同意モーダルが表示されます。

---

## 利用規約・著作権

本アプリケーションの利用条件については、リポジトリ内の [`「FUCROS」利用規約.txt`](「FUCROS」利用規約.txt) をご確認ください。

Copyright © 福越鉄道
