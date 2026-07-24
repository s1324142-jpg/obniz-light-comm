# obniz-light-comm

obniz と NeoPixel を使った光信号通信の静的HTMLアプリです。

## Files

- `index.html`: ASCIIテキストまたは16x16白黒画像を光信号として送信します。
- `receiver.html`: スマホカメラで光信号を読み取り、ASCIIテキストまたは16x16白黒画像として復号します。

## Usage

GitHub Pages などの静的ホスティングで公開できます。

- 送信側: `index.html`
- 受信側: `receiver.html`

送信側では obniz ID を入力し、NeoPixel の配線と送信設定を選んで送信します。
受信側ではカメラ権限を許可し、送信側の点滅を画面内に入れて受信します。
