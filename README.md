# ドパビンゴ

紙のビンゴカードで遊ぶための、three.js製の3D抽選機です。

## 遊び方
- 「まわす」ボタンかスペースキーで番号を1つ引きます。演出中にもう一度押すと早送りします。
- 番号は、残っている玉から同じ確率で選びます。
- 紙を使わない「バーチャル対戦」もあります。

## 構成
- `index.html`: 本体。すべての処理が入っています。
- `vendor/three`: three.js 0.170.0(MIT License)
- `vendor/fonts`: Dela Gothic One、M PLUS Rounded 1c(SIL Open Font License 1.1)

外部サービスとの通信はありません。`index.html`は直接開かず、Webサーバー経由で開いてください。
