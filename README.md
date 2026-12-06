# ワガミチヲ ～歩道の覇王に俺はなる～（プロトタイプ）

（企画書の仮タイトルは「絶対に道を譲るな！」）

向かいから歩いてくる人に、**道を譲らせる**ゲーム。
自分は一歩も引かず、奇妙な行動と駆け引きで、相手の方から道を空けてもらう。スマホのブラウザで遊べる 1 画面のゲームです。

**遊ぶ：https://shinpoyo.com/michiwo/** （紹介ページ：https://shinpoyo.com/works/michiwo/ ）

- 企画書：[docs/design.md](docs/design.md)
- 今回のプロトタイプの仕様：[docs/prototype.md](docs/prototype.md)
- 作業履歴：[docs/worklog.md](docs/worklog.md)

## 遊び方

- 下の 5 つのボタン（スキップ・おどる・両手・うたう・謎の音）で行動する。キーボードなら 1〜5、Esc で一時停止
- 相手の頭の上の「ゆずり度」ゲージが満タンになると、相手が左右どちらかへ避ける。足もとの白い帯（自分の進路）の外へ出れば成功
- 相手は 7 種類の性格。効く行動は相手の性格しだい。逆効果のこともあるし、何もしないのが正解の相手もいる
- 10 人で 1 勝負。ぶつかる・肩が当たる・思わず譲ると「プライド」が 1 つ減り、3 つなくなると終わり
- 上の相手カードは少しすると小さくなる。タップでヒントを出し入れできる
- 「相手をえらんで練習」では、同じ相手と何度でも練習できる

## 動かし方

ビルドは不要で、静的なファイルだけでできています。ES モジュールを使っているので、index.html をそのまま開くのではなく、Web サーバーで配信してください。

```sh
python3 -m http.server 8000
# → ブラウザで http://localhost:8000/ を開く
```

## 公開のしかた

このリポジトリの `main` に入ると、GitHub Actions（`.github/workflows/deploy-pages.yml`）が `index.html`・`style.css`・`js/` を GitHub Pages に出し、**https://shinpoyo.com/michiwo/** に反映される（1〜2 分）。

- このリポジトリの Pages は、個人サイト（shinpoyo/shinpoyo.github.io）の `michiwo/` フォルダより優先される。サイト側の `michiwo/` は使われていない
- ゲームを直したら、このリポジトリの `main` に入れれば公開される。サイト側にコピーする必要はない
- 紹介ページ（https://shinpoyo.com/works/michiwo/ ）の文章・画像は、これまでどおりサイト側のリポジトリで直す

## ファイル

| ファイル | 中身 |
| --- | --- |
| `index.html` / `style.css` | 画面の部品とデザイン |
| `js/data.js` | 行動・性格・セリフ・得点などの数値（ゲームの調整はここ） |
| `js/logic.js` | すれ違い 1 回分の駆け引き（`Encounter`）と、10 人勝負の進み方（`Run`）。画面には依存しない |
| `js/render.js` | canvas に歩道・街並み・人・演出を描く（画像ファイルは使っていない） |
| `js/audio.js` | 効果音と BGM（Web Audio でその場で合成。音声ファイルは使っていない） |
| `js/main.js` | 進行・入力・画面の切りかえ |
| `tools/simulate.mjs` | 数値調整用のシミュレーター |

## 数値の調整

```sh
node tools/simulate.mjs              # 全員 × いろいろな作戦を 400 回ずつ
node tools/simulate.mjs 300 hurry 1  # 急いでいる人だけ、いちばん難しい設定（10 人目）で 300 回
```

相手ごとに、作戦の成功率・平均点・避け始めた距離・ボーナスの出た割合・失敗の内訳が出ます。
作戦は `skip@4`（相手が 4m まで来たらスキップ）のように書きます。

ブラウザで URL に `?debug` をつけると、コンソールから `window.__michiwo` でゲームの中身をのぞけます。
