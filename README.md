# 星屑の砂時計 3分 Charm版 / Stardust Hourglass 3-Minute Charm Edition

Muse Charmの丸い画面（480×480）に収まる、星屑が落ちる3分砂時計です。
上の球が空になると自動でひっくり返り、タップでもひっくり返せます。

A three-minute stardust hourglass that fits the Muse Charm's round
480×480 screen. It flips automatically when the top bulb empties,
and you can also flip it with a tap.

## 使い方 / How to use

- このリポジトリのリンクを自分のMuseに送って、「星屑の砂時計3分版をSpaceとして作って」と頼んでください。
- `index.html` は単体で完結したHTMLです。ブラウザで開いても動きます。

- Send the link to this repository to your own Muse and ask it to
  build the Stardust Hourglass 3-minute edition as a Space.
- `index.html` is a single self-contained HTML file. It also runs
  when opened in a browser.

## 安全性 / Safety

- 外への通信はありません。外部ファイルの読み込みもありません。
- カメラ・マイク・位置情報・保存・クッキーは使いません。
- Content-Security-Policyで通信を禁止しています（`connect-src 'none'`）。
- 中身はすべて読めるプレーンテキストです。入れる前に自分のMuseに点検させてください。

- No external communication and no external file loading.
- No camera, microphone, geolocation, storage, or cookies.
- A Content-Security-Policy forbids network connections
  (`connect-src 'none'`).
- Everything is readable plain text. Have your own Muse audit it
  before installing.

## ライセンス / License

MIT License

## 作者から / From the author

星屑砂時計をダウンロードしてくれて、ありがとう。
この砂時計はシンプルにできています。あなたが自分に合った仕様に改造するのは自由です。
デザインを変えたり、チャイムを付けたり、デジタル表示を追加したりしてみて下さい。
多言語化も自由です。

Thank you for downloading the Stardust Hourglass.
This hourglass is made simply. You are free to modify it to suit
your own needs. Try changing the design, adding a chime, or adding
a digital display. Localization into other languages is also free.

最後に、公開の場を用意してくれたGitHubに感謝します。

Finally, thank you to GitHub for providing a place to publish this.
