# 日英フレーズ変換ツール

音声・テキストで日本語と英語を相互翻訳する、ブラウザだけで動くシンプルなPWA(Progressive Web App)です。サーバーやAPIキーは不要で、`index.html` を開くだけで利用できます。

翻訳には [MyMemory Translation API](https://mymemory.translated.net/) (無料・APIキー不要・CORS対応)を利用しており、決まり文句の検索ではなく任意の文章をその場で翻訳します。翻訳実行時のみインターネット接続が必要です。

## 機能

- 日本語 → 英語、英語 → 日本語の双方向翻訳(任意の文章に対応)
- 音声入力(Web Speech API)
- 翻訳結果の読み上げ・コピー
- スマートフォンの「ホーム画面に追加」でアプリのように利用可能(PWA対応)
- オフラインでもアプリ画面は表示可能(Service Workerによるキャッシュ。翻訳自体はオンライン時のみ)

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `index.html` | アプリ本体(HTML/CSS/JS) |
| `manifest.json` | PWAの設定(アプリ名・アイコン・テーマカラーなど) |
| `icon.svg` | アプリアイコン |
| `sw.js` | Service Worker(オフラインキャッシュ) |

## GitHub Pagesでの公開手順

1. GitHubで新しいリポジトリを作成する(またはこのリポジトリをそのまま使う)。
2. このフォルダの内容をリポジトリにpushする。

   ```bash
   git add index.html manifest.json icon.svg sw.js README.md .gitignore
   git commit -m "Add PWA assets for GitHub Pages"
   git push origin main
   ```

3. GitHubのリポジトリページで **Settings → Pages** を開く。
4. 「Build and deployment」の **Source** で `Deploy from a branch` を選択する。
5. **Branch** を `main`、フォルダを `/ (root)` に設定して **Save** をクリックする。
6. 数分待つと、ページ上部に公開URLが表示される(例: `https://<ユーザー名>.github.io/<リポジトリ名>/`)。

公開後は、そのURLをスマートフォンのブラウザで開き、共有メニューから「ホーム画面に追加」するとアプリのように使えます。

## ローカルでの動作確認

ブラウザで `index.html` を直接開けば動作します(Service Workerの動作確認をしたい場合は、簡易サーバー経由で開いてください)。

```bash
# 例: Pythonの簡易サーバーを使う場合
python -m http.server 8000
```

その後 `http://localhost:8000` をブラウザで開きます。
