# react-router

React Router（v5）の使い方を学ぶために作成した学習用アプリです。
Home / Page1 / Page2 の 3 ページと、その下の詳細ページ、404 ページを用意してページ遷移を試しています。

## 機能

- `Link` によるページ遷移（Home / Page1 / Page2）
- Page1 の下に DetailA / DetailB のネストしたページ
- ボタンから JavaScript でページ遷移、「戻る」ボタンで前のページへ戻る
- `Link` の `state` で配列データを次のページへ渡す
- Page2 で URL パラメーター（`/page2/999`）とクエリパラメーター（`?name=hogehoge`）を取得して表示
- 存在しない URL では 404 ページを表示

## 学んだこと

- `BrowserRouter` / `Switch` / `Route` / `Link` の基本
- ルート定義を配列（`Page1Routes.jsx` / `Page2Routes.jsx`）に切り出して `map` でまとめて生成する方法
- `useHistory`（`push` / `goBack`）によるプログラムからの遷移
- `useLocation` で `state` やクエリ文字列を受け取る方法
- `useParams` で URL パラメーターを受け取る方法

## 使用技術

- React 19
- React Router v5
- Create React App（react-scripts）
- CodeSandbox で作成

## 構成

```
src/
├── App.js                  ナビゲーションリンク
├── router/
│   ├── Router.jsx          全体のルーティングと 404
│   ├── Page1Routes.jsx     Page1 配下のルート定義
│   └── Page2Routes.jsx     Page2 配下のルート定義
├── Home.jsx
├── Page1.jsx / Page1DetailA.jsx / Page1DetailB.jsx
├── Page2.jsx / UrlParameter.jsx
└── Page404.jsx
```

## 使い方

```bash
npm install
npm start
```

ブラウザで `http://localhost:3000/` を開きます。
