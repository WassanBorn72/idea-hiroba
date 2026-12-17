# ぴあのわ｜アイデアひろば（GitHub Pages 対応版）

大学のGoogleアカウント制限やマルチログインによるGASウェブアプリの閲覧エラーを回避するため、画面（HTML）を GitHub Pages で配信し、GAS からデータ（JSON）のみを `credentials: "omit"` で取得する構成です。

スプレッドシート（`【管理用】`・`【本番･予備】`）、`設定` シートによるモード切替、Googleフォームによる投稿などの運用は従来と変わりません。

## ファイル構成

```text
.
├── index.html          # 選択ページ（/koho/ と /grop/ へのリンク）
├── koho/
│   └── index.html      # 広報企画用
└── grop/
    └── index.html      # GROP企画用
```

## セットアップ手順

### 1. GAS 側を更新して再デプロイ（広報企画・GROP企画 それぞれ）
1. 既存の `【管理用】` スプレッドシートから「拡張機能」→「Apps Script」を開く。
2. `Code.gs` の `doGet` 関数を最新版の `Code.gs` の内容に差し替えて保存する（`?format=json` で JSON を返す処理を追加）。
   - ※ `Setup.gs` と `Index.html` は変更不要です。
3. 右上 **「デプロイ」→「デプロイを管理」** → 鉛筆アイコン → バージョンを **「新バージョン」** に変更して **「デプロイ」** を押す。
   - ※ 発行されている **ウェブアプリURL（`https://script.google.com/macros/s/.../exec`）** は変わりません。そのURLをコピーしておきます。

### 2. HTML 内の URL を書き換え
以下の2ファイルそれぞれの上部にある `GAS_API_URL` に、手順1でコピーした GAS のウェブアプリURLを貼り付けます。

- `koho/index.html`（広報企画用のURL）
- `grop/index.html`（GROP企画用のURL）

```js
// ▼▼▼ ここだけ設定してください ▼▼▼
const GAS_API_URL = "https://script.google.com/macros/s/XXXXXXXX/exec";
// （任意）【本番･予備】の「ウェブに公開」URL
const BACKUP_PUBLISHED_URL = "";
// ▲▲▲ 設定ここまで ▲▲▲
```

### 3. GitHub Pages で公開
1. 委員会の GitHub アカウントで **Public** リポジトリを作成（例：`ideahiroba`）。
2. このフォルダ内のファイル（`index.html`、`koho/index.html`、`grop/index.html`）をアップロード（`Add file` → `Upload files` でも可）。
3. リポジトリの **「Settings」→「Pages」** を開き、Source を **「Deploy from a branch」**、Branch を **`main`** / **`/ (root)`** にして **「Save」**。
4. 1〜2分後に公開URLが発行されます：
   - 広報企画用：`https://<ユーザー名>.github.io/<リポジトリ名>/koho/`
   - GROP企画用：`https://<ユーザー名>.github.io/<リポジトリ名>/grop/`
   - 選択ページ：`https://<ユーザー名>.github.io/<リポジトリ名>/`

### 4. 事前確認
1. 大学Googleアカウントでログインしているスマホ（＋複数アカウント状態）から上記URLを開き、通常ブラウザのままカードが表示されることを確認する。
2. 大学Wi-Fi接続時にも開けることを確認する。
   - ※ もし大学Wi-Fi等で `script.google.com` 自体がドメインブロックされて読み込みに失敗する場合は、間に Cloudflare Workers を1枚挟む必要があります。
3. 本番モードで「＋ アイデアを投稿する」から Googleフォーム が開けることも確認する。
