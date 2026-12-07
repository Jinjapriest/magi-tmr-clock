# MAGI TMR Clock

個人向け分散型AI合議システム「MAGI System TMR edition」用のデスクトップ時計です。
BIOS風の青い画面に、時刻・日付（令和表記つき）と現在地の気温・天気を表示します。

## ダウンロード

右側の **Releases** から最新版を開き、Assets の **Source code (zip)** をダウンロードしてください。解凍した `index.html` をブラウザで開くだけで動きます。インストールは不要です。

## 主な機能

- 時・分・秒、秒の進み具合を示すバー
- 日付・曜日・令和の年
- 現在地の気温・天気・体感温度・湿度・今日の最高／最低気温（10分ごとに自動更新）
- 位置情報を許可しない場合は、萩市明木の天気を表示
- ダブルクリックで全画面表示

## デスクトップの壁紙にする

- **Mac**：無料アプリ「Plash」で `index.html` を指定
- **Windows**：「Lively Wallpaper」で `index.html` を指定

## 使用データ

- 気象データ：[Open-Meteo](https://open-meteo.com/)（APIキー不要）
- 地名の表示：BigDataCloud Reverse Geocoding（クライアント用・無料）

天気の表示にはインターネット接続が必要です。

## ライセンス

MIT License
