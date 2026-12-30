# 通貨コンバーター (FX)

海外出張向けに「円 ⇄ 現地通貨 ⇄ 同行者の通貨」を一度の入力で同時表示するブラウザツール。

- 画面上の通貨は **2〜5 行で可変**（JPY 固定 + 外貨1〜4）。行数に応じて数値サイズと余白が自動縮小
- 末尾の「＋ 通貨を追加」で追加、各外貨行の「× 外す」で削除（5秒間は取り消し可能）
- 行の国旗・通貨名を押すとボトムシートが開き、その行の通貨を入れ替えられる
- どの行に入力しても他の行が連動
- 「UPDATE」で取得したレートを端末（localStorage）に保存し、以後はオフラインで計算可能
- ヘッダにレートの取込時刻と鮮度（今日 / N日前、3日以上は警告色）を表示
- レート取得元: open.er-api.com → fawazahmed0 currency-api（jsDelivr / pages.dev）の順に試行
- 26通貨対応、外部CDNへの参照なし

## デザイン

暗い地に角丸カードを縦に並べる。1通貨＝1カード。立体感は
「面の上下グラデーション」「上辺1pxの明かり」「下への影」の3層で作る。
基準行（入力中の行）だけライムの縁と塗りで示す。

配色 bg `#0B0C0E` / card `#1A1D22`→`#131519` / line `#23272E` /
ink `#E8EAED` / mute `#8A919E` / lime `#C6F24E` / warn `#E0695C`

書体は Lexend（数字・ラテン）と Noto Sans JP（和文）。
この画面に出る文字だけを切り出した woff2 を `fonts/` に同梱しているため、
外部への問い合わせなしで表示でき、オフラインでも崩れない。

## ファイル

| ファイル | 内容 |
|---|---|
| `index.html` | 本体。国旗26枚の SVG を含む |
| `fonts/lexend.woff2` | 数字・ラテン用（サブセット） |
| `fonts/notosansjp.woff2` | 和文用（サブセット） |
| `sw.js` | Service Worker。HTTPSで配信するとオフライン起動に対応（キャッシュ名 `fx3-v3`） |

## 使い方

`index.html` をブラウザで開くだけ。スマホのホーム画面に追加するとアプリのように使えます。
旧バージョンの保存データ（`c1`/`c2` 形式）は起動時に自動で移行されます。

## 素材のライセンス

- 国旗: [circle-flags](https://github.com/HatScripts/circle-flags) — MIT License
- Lexend: SIL Open Font License 1.1
- Noto Sans JP: SIL Open Font License 1.1
