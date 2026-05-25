# 東京中小建築業協会 サイトリニューアル — 配布パッケージ

サーバーにそのままアップロードしてご利用ください。

## ファイル構成

```
/
├── index.html        トップページ
├── about.html        事業案内
├── school.html       建築技能専門学院 募集要項
└── assets/
    ├── style.css     共通スタイル
    ├── logo-seal.png
    ├── hero-tools.jpg
    ├── hero-sumitsubo.jpg
    ├── school-squares.png
    ├── kadai-1kyu.jpg
    ├── kadai-2kyu.jpg
    └── kadai-3kyu.jpg
```

## 動作要件

- 最新のブラウザ（Chrome / Safari / Edge / Firefox）
- 外部依存：Google Fonts のみ（CDN経由でロード）
- JavaScript：素のVanilla JS（ヒーロースライドショー、ハンバーガーメニュー）
- レスポンシブ対応：PC（1310px超）／タブレット（1024px〜）／モバイル（〜768px）

## 注意点

- 「入会案内」「イベント・お知らせ」「情報公開」「お問い合わせ」「プライバシーポリシー」のリンクは `#` のままです。実ページが揃った段階で URL を差し替えてください。
- Google マップは住所による埋め込み。正式な座標（緯度経度）の指定をご希望の場合はお知らせください。
- ロゴ画像は既存サイトから流用。差し替え時は `assets/logo-seal.png` を上書きしてください。
