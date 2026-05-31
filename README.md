# QR Reader

ブラウザで動作するQRコード読み取りWebアプリ。PWA対応でホーム画面に追加してフルスクリーン起動できます。

## ファイル構成

```
qr-reader/
├── index.html      ← メインアプリ
├── manifest.json   ← PWA設定（Android・Chrome対応）
├── icon.png        ← ホーム画面アイコン（512×512px 推奨）
└── README.md
```

## 機能

- カメラでリアルタイムQRコードスキャン
- 画像ファイル（PNG/JPG/WebP等）からQRコード解析
- スキャン履歴（LocalStorage、最大50件）
- URL自動判定・ワンタップで開く
- ダークモード自動対応
- **PWA対応** — ホーム画面に追加でフルスクリーン・ネイティブアプリ風に動作

## GitHub Pages での公開手順

### 1. リポジトリを作成

1. https://github.com/new を開く
2. Repository name に好きな名前を入力（例: `qr-reader`）
3. **Public** を選択
4. **Create repository** をクリック

### 2. ファイルをアップロード

1. 作成したリポジトリのページで **Add file → Upload files** をクリック
2. `index.html` `manifest.json` `icon.png` の3ファイルをドラッグ&ドロップ
3. **Commit changes** をクリック

### 3. GitHub Pages を有効にする

1. リポジトリの **Settings** タブを開く
2. 左メニューの **Pages** をクリック
3. Source を **Deploy from a branch** に設定
4. Branch を `main`、フォルダを `/ (root)` に設定して **Save**
5. 数分後に `https://<username>.github.io/<repo>/` で公開される

> カメラ機能はHTTPS必須ですが、GitHub PagesはデフォルトでHTTPSなので追加設定不要です。

### 4. iPhoneのホーム画面に追加

1. Safariで公開URLを開く
2. 下部の共有ボタン（□↑）をタップ
3. **ホーム画面に追加** をタップ
4. 名前を確認して **追加** をタップ

ホーム画面のアイコンからアプリとして起動できます。

## ライセンス

MIT
