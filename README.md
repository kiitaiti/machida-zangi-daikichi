# ザンギ屋大吉 公式サイト

北海道のザンギを届けるキッチンカー「ザンギ屋大吉」のブランドサイトです。
FC町田ゼルビアのホームゲームを中心に、東京・神奈川・埼玉・千葉のスタジアム、お祭り、企業イベント、マルシェへ出店しています。

**CSS・JavaScript は各HTMLファイルに内蔵済み**です。ビルド不要、`npm install` も不要。
リポジトリをそのままGitHub Pagesで公開できます。

- X：https://x.com/zangitama
- Instagram：https://t.co/RlozNF6Ris

---

## GitHub Pages で公開する

```bash
git init
git add .
git commit -m "ザンギ屋大吉 公式サイト"
git branch -M main
git remote add origin https://github.com/<ユーザー名>/<リポジトリ名>.git
git push -u origin main
```

GitHubのリポジトリページで **Settings → Pages** を開き、

| 設定項目 | 値 |
|---|---|
| Source | Deploy from a branch |
| Branch | `main` / `/ (root)` |

を選んで Save。数十秒で `https://<ユーザー名>.github.io/<リポジトリ名>/` に公開されます。

すべての内部リンクは相対パスなので、サブディレクトリ配信でもそのまま動きます。
`.nojekyll` を同梱しているため、Jekyll による余計な処理も走りません。

### 独自ドメインを使う場合

1. `CNAME` というファイル名で、ドメイン名だけを書いたファイルをルートに置く

   ```
   zangiya-daikichi.jp
   ```

2. DNSで `A` レコードを GitHub Pages のIP、または `CNAME` を `<ユーザー名>.github.io` に向ける
3. Settings → Pages → Custom domain にドメインを入力し、**Enforce HTTPS** をON

---

## ローカルで確認する

`index.html` をブラウザにドラッグしても動きますが、動画の読み込みなどを正確に見るならローカルサーバー経由を推奨します。

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

---

## ファイル構成

```
.
├── index.html ............. トップページ（縦長LP／13セクション）
├── menu.html .............. メニュー
├── schedule.html .......... 出店スケジュール      ★最重要CTA①
├── about.html ............. ザンギ屋大吉について
├── event.html ............. イベント出店依頼      ★最重要CTA②
├── works.html ............. 出店実績
├── news.html .............. お知らせ
├── faq.html ............... よくある質問
├── contact.html ........... お問い合わせ
├── privacy.html ........... プライバシーポリシー
│
├── assets/
│   ├── img/ ............... 写真・ロゴ（WebP／JPEGフォールバック）
│   └── video/ ............. ヒーロー背景動画（PC用・スマホ用）
│
├── docs/
│   └── サイト設計書.md ..... コンセプト〜公開前チェックリスト（全18項目）
│
├── sitemap.xml / robots.txt
├── favicon.svg / apple-touch-icon.png
└── .nojekyll
```

**CSSとJavaScriptは各HTMLの `<style>` / `<script>` に直接書かれています。**
スタイルを変更するときは、10ファイルすべての `<style>` ブロックを同じ内容に揃えてください。

> 外部ファイルに分けて管理したい場合は、`<style>` の中身を `assets/css/style.css` に、
> `<script>`（ページ末尾のもの）の中身を `assets/js/main.js` に切り出し、
> それぞれ `<link rel="stylesheet" href="assets/css/style.css">` と
> `<script src="assets/js/main.js" defer></script>` に置き換えてください。

---

## 公開前に必ず行うこと

```
□ 出店スケジュールのサンプルデータを実データに差し替える
   → index.html / schedule.html の「▼ SAMPLE DATA」コメントの間
□ お知らせのサンプルデータを実データに差し替える（news.html）
□ 問い合わせフォームの送信先を設定する（下記）
□ ドメインを確定し、canonical / og:url / og:image / sitemap.xml を書き換える
   （現在はすべて https://zangiya-daikichi.jp/ で仮置き）
□ 写真の掲載許諾を確認する（お客様・選手・マスコットが写っているもの）
```

詳しくは [`docs/サイト設計書.md`](docs/サイト設計書.md) の18章「公開前チェックリスト」を参照してください。

### ドメインの一括置換

```bash
grep -rl "zangiya-daikichi.jp" . --include="*.html" --include="*.xml" --include="*.txt" \
  | xargs sed -i 's|zangiya-daikichi\.jp|新しいドメイン|g'
```

### フォームを本番接続する

現状はフロントエンドのデモ動作（送信せず完了メッセージを表示）です。
GitHub Pagesは静的ホスティングなので、外部のフォームサービスに接続してください。

1. `event.html` / `contact.html` の `<form>` の `action` を変更

   ```html
   <form class="form" data-form action="https://formspree.io/f/xxxxx" method="POST">
   ```

2. 各ページ末尾の `<script>` 内、「17. フォーム」ブロックにある
   検証通過後の `e.preventDefault();` を削除
3. スパム対策（ハニーポット or reCAPTCHA）を追加

---

## よく行う更新作業

### 出店スケジュールを追加する

`index.html` と `schedule.html` の `<div class="sched__table" data-schedule>` の中に行を追加します。
`data-date` は必須です（本日／次回の自動判定に使います）。

```html
<div class="sched__row"
     data-date="2026-09-13"
     data-venue="町田GIONスタジアム 周辺出店エリア（東京都町田市野津田町2035）"
     data-hours="11:00 - 試合終了後まで"
     data-map="https://www.google.com/maps/search/?api=1&amp;query=町田GIONスタジアム">
  <p class="sched__d">9.13<small>(日)</small></p>
  <div>
    <p class="sched__t">FC町田ゼルビア ホームゲーム 出店</p>
    <p class="sched__v">町田GIONスタジアム 周辺出店エリア ／ 東京都町田市野津田町2035</p>
    <p class="sched__v">営業時間：11:00 - 試合終了後まで ／ 販売予定：大吉ザンギ 3個入り・5個入り・勝盛り 8個入り</p>
  </div>
  <div class="sched__s"><span class="badge badge--sched">出店予定</span></div>
</div>
```

日付を見て「本日の出店」「次回の出店」カードとバッジ（出店予定／本日出店中／終了）は自動で切り替わります。

### 写真・ロゴを差し替える

`assets/img/` の同名ファイルを上書きするだけです。HTMLの変更は不要。

| ファイル | 用途 |
|---|---|
| `hero-wide-{900,1400,1600}.webp` | ヒーローのポスター画像（PC・16:9） |
| `hero-tall-{720,1080}.webp` | ヒーローのポスター画像（スマホ・3:4） |
| `menu-{3,5,8}-800.webp` | メニュー3商品（4:5） |
| `zangi-kachimori-*.webp` | 商品アップ・勝盛りの積み上げ素材 |
| `frying-*` / `truck-front-*` / `truck-stadium-*` | 調理・キッチンカー・スタジアム |
| `owner-shop-*` / `owner-stadium-*` | 店主・接客・観戦 |
| `logo-cream-*.webp` | ロゴ／クリーム単色（ヘッダー・フッター・最終） |
| `logo-duo-*.webp` | ロゴ／ゴールド＋クリーム2色（ヒーロー） |
| `logo-black-*` / `logo-gold-*` | 予備（明るい背景用・金単色） |
| `ogp.jpg` | SNSシェア画像（1200×630） |

### ヒーローの背景動画を差し替える

`assets/video/` の2ファイルを同名で上書きするだけです。

| ファイル | 用途 | 現在の仕様 |
|---|---|---|
| `hero.mp4` | PC（16:9） | 1280×720／8秒／24fps／音声なし／約2.7MB |
| `hero-sp.mp4` | スマホ（3:4） | 540×720／8秒／24fps／音声なし／約1.4MB |

```bash
ffmpeg -ss 6 -t 8 -i 素材.mov -an \
  -vf "scale=1280:720:flags=lanczos,hqdn3d=4:3:6:4.5,fps=24" \
  -c:v libx264 -pix_fmt yuv420p -crf 34 -preset veryfast -movflags +faststart \
  assets/video/hero.mp4
```

動画は `load` 完了後に遅延読み込みし、再生が始まったらポスター画像の上にフェードインします。
`prefers-reduced-motion: reduce` ／ OSの省データ設定ON ／ 2G相当の低速回線では読み込まれず、ポスター画像のみを表示します。

---

## 技術仕様

| 項目 | 内容 |
|---|---|
| 構成 | 静的HTML10ページ。ビルドツール・パッケージマネージャ不要 |
| 依存ライブラリ | **なし**（GSAP・Framer Motion・jQuery 等いっさい不使用） |
| CSS | 各HTMLに内蔵（約52KB）。カスタムプロパティ／Grid／`clamp()`／`position:sticky`／`offset-path`／`mask` |
| JS | 各HTMLに内蔵（約22KB）。IntersectionObserver ＋ requestAnimationFrame（scrollイベントは1本に集約） |
| 主な演出 | ヒーロー動画、Word Reveal、Sticky Storytelling、勝盛りのImage Stack、SVG Path Animation、View Transition、カーソル追従（サッカーボール＋波紋） |
| 角丸 | `--r` / `--r-lg` ともに **0**。角丸・ピル型バッジは全ページで不使用 |
| 対応ブラウザ | Chrome / Safari / Firefox / Edge の各最新2バージョン、iOS 16+ |

### アクセシビリティ

- `prefers-reduced-motion: reduce` で全演出を停止（背景動画とカーソル追従も無効化）
- カーソル追従はタッチ端末・幅1000px未満では自動的に無効。ネイティブカーソルは消していない
- **JavaScript無効時もすべてのテキストが表示される**（初期状態を隠すCSSは `.js` クラス配下に限定）
- タップ領域はすべて44px以上、キーボード操作対応、フォーカスリングは金色で全要素に表示

---

## リポジトリを軽くしたい場合

複数解像度の書き出しやフォールバック画像を同梱しているため、現在は約15MBあります。
実際に参照されていないファイルを削除するには、次を実行してください。

```bash
python3 - <<'PY'
import glob, os, re
used = set()
for p in glob.glob("*.html"):
    s = open(p, encoding="utf-8").read()
    for m in re.findall(r'(?:src|srcset|imagesrcset|data-stack)="([^"]+)"', s):
        for part in m.split(","):
            u = part.strip().split(" ")[0]
            if u.startswith("assets/img/"):
                used.add(os.path.basename(u))
used.add("ogp.jpg")   # OGPは絶対URL参照のため残す
for f in os.listdir("assets/img"):
    if f not in used:
        os.remove(os.path.join("assets/img", f))
        print("removed:", f)
PY
```

写真を差し替える予定があるなら、元の解像度を残しておくほうが後々ラクです。

---

## ライセンス・権利について

- 写真、ロゴ、動画、コピーの著作権はザンギ屋大吉に帰属します
- 第三者（お客様・選手・マスコット等）が写り込んだ写真は、掲載許諾を確認のうえ公開してください
- ザンギ屋大吉は独立して営業しているキッチンカーであり、FC町田ゼルビアの公式店舗・公式スポンサーではありません
