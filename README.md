# Scroll to Build — Car Assembly Interaction

スクロール量に連動して「車が組み上がっていく」ように見せる、スクロールスクラブ型のインタラクティブWebデモです。  
スクロール位置をタイムライン（進捗 0.0〜1.0）に正規化し、そのフレームに対応するビジュアルを描画する構成にしています。

> Status: **experimental / demo**（表現検証用のプロトタイプ）。ポートフォリオ用のUI/モーション実験として公開しています。

## Demo

GitHub Pages を有効化すると以下で閲覧できます。

- メイン: `index.html`
- バリエーション:
  - `demos/cinematic-scrub.html` … 動画フレームをスクロールでスクラブ（`assets/car_build.mp4`）
  - `demos/real-asset.html` … 実アセット画像を使った組み立て（`assets/wheel.png`）

## 実装のポイント

- **スクロール → 進捗の正規化**: `scrollTop / (scrollHeight - innerHeight)` で 0〜1 に変換
- **スクロールスクラブ**: 進捗に対応する動画フレーム／描画状態へシーク（`requestAnimationFrame` で更新）
- **依存ゼロ**: 外部ライブラリなしのバニラ JS + Canvas / HTML5 Video
- **軽量構成**: ビルド不要、静的ホスティングだけで動作

## 使用技術

- HTML5 / CSS3
- Vanilla JavaScript (Canvas 2D, `<video>` scrubbing)
- `requestAnimationFrame` によるフレーム制御

## ローカル実行

静的ファイルなので、簡易サーバーで開くだけです（`file://` だと動画/画像取得が制限される場合があります）。

```bash
# Python 標準のHTTPサーバー
python -m http.server 8000
# → http://localhost:8000/
```

## フォルダ構成

```text
scroll-to-build-car/
├── index.html                 # メインのスクロールビルド
├── demos/
│   ├── cinematic-scrub.html   # 動画スクラブ版
│   └── real-asset.html        # 画像アセット版
├── assets/
│   ├── car_build.mp4          # スクラブ用の動画（サンプル）
│   └── wheel.png              # パーツ画像（サンプル）
├── LICENSE
└── README.md
```

## ライセンス

MIT License（コードのみ。`assets/` はデモ用サンプルです）
