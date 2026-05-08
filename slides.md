---
marp: true
theme: base
paginate: true
size: 16:9
title: はじめての HTML と CSS
description: HTML/CSS の基本を学び、ポートフォリオ作例を読めるようになる初心者向け Marp スライド
style: |
  :root {
    --bg: #ffffff;
    --panel: #f8fafc;
    --text: #1f2937;
    --muted: #64748b;
    --accent: #2563eb;
    --accent2: #e0a458;
    --good: #16a34a;
    --line: #d7dee8;
  }

  section {
    background: var(--bg);
    color: var(--text);
    font-family: Arial, "Hiragino Sans", "Yu Gothic", sans-serif;
    letter-spacing: 0;
  }

  h1, h2, h3 {
    color: var(--text);
    margin-bottom: 0.35em;
  }

  h1 {
    font-size: 2.35em;
  }

  h2 {
    font-size: 1.5em;
    border-bottom: 2px solid var(--line);
    padding-bottom: 0.18em;
  }

  a {
    color: var(--accent);
    font-weight: 700;
    text-decoration-color: #93c5fd;
    text-decoration-thickness: 0.1em;
    text-underline-offset: 0.18em;
    overflow-wrap: anywhere;
    word-break: break-word;
  }

  code, pre {
    font-family: "SFMono-Regular", "Consolas", "Menlo", monospace;
  }

  code {
    color: #111827;
    background: #e9eef5;
    border-radius: 0.3em;
    padding: 0.06em 0.32em;
  }

  pre {
    background: #f8fafc;
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 0.85em 1em;
  }

  pre code {
    background: transparent;
    padding: 0;
    color: #111827;
    font-size: 0.78em;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    word-break: break-word;
  }

  .lead {
    display: grid;
    place-items: center;
    text-align: center;
  }

  .lead h1 {
    font-size: 2.8em;
    margin-bottom: 0.2em;
  }

  .lead p {
    color: var(--muted);
    font-size: 1.05em;
  }

  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    align-items: start;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 0.9rem;
    align-items: start;
  }

  .card {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 0.9rem 1rem;
  }

  .tag {
    display: inline-block;
    font-size: 0.68em;
    font-weight: 700;
    letter-spacing: 0;
    text-transform: uppercase;
    color: #1d4ed8;
    background: #e8f0fe;
    border-radius: 4px;
    padding: 0.28em 0.7em;
    margin-bottom: 0.7em;
  }

  .note {
    color: var(--muted);
    font-size: 0.95em;
  }

  .exercise {
    border-left: 5px solid var(--accent2);
    padding-left: 0.8rem;
  }

  .answer {
    border-left: 5px solid var(--good);
    padding-left: 0.8rem;
  }

  .small {
    font-size: 0.88em;
  }

  .table {
    width: 100%;
    border-collapse: separate;
    border-spacing: 0;
    border: 1px solid var(--line);
    border-radius: 8px;
    overflow: hidden;
    font-size: 0.9em;
    line-height: 1.55;
    color: var(--text);
    background: #ffffff;
  }

  .table th, .table td {
    border: 0;
    border-bottom: 1px solid var(--line);
    padding: 0.68rem 0.78rem;
    vertical-align: top;
  }

  .table th + th,
  .table td + td {
    border-left: 1px solid var(--line);
  }

  .table th {
    background: #e8eef7;
    color: var(--text);
    font-weight: 700;
    text-align: left;
  }

  .table tbody tr:last-child td {
    border-bottom: 0;
  }

  .table th:first-child,
  .table td:first-child {
    font-weight: 600;
    white-space: nowrap;
    width: 7.2em;
  }

  .table code {
    color: #0f172a;
    background: rgba(15, 23, 42, 0.08);
  }

  .compact {
    font-size: 0.78em;
    line-height: 1.35;
  }

  .compact th,
  .compact td {
    padding: 0.42rem 0.52rem;
  }

  .tight {
    font-size: 0.9em;
    line-height: 1.45;
  }

  .tight ul,
  .tight ol {
    margin-top: 0.2em;
    margin-bottom: 0.2em;
  }
---

<!-- _class: lead -->

# はじめての HTML と CSS

## 目標物の例: [https://0tsu106.github.io/May_class/](https://0tsu106.github.io/May_class/)

---

<!-- _class: lead -->

# はじめての HTML と CSS

## 基本を学んで、ポートフォリオ作例を読めるようになる

<p>書く・確認する・少し直す、を繰り返しながら進める勉強会</p>

---

## 今日のゴール

<div class="grid-2">

<div class="card">

<span class="tag">Goal</span>

1. HTML の基本タグを使える
2. CSS の基本プロパティを使える
3. HTML と CSS のつながりを説明できる
4. 作例ページの構造を読める

</div>

<div class="card">

<span class="tag">Example</span>

今日の目標物の例:

https://0tsu106.github.io/May_class/

このページを「丸暗記する対象」ではなく、HTML/CSS の基本が組み合わさった作例として見ます。

</div>

</div>

---

## 2時間半の進め方

<table class="table compact">
  <thead>
    <tr>
      <th>時間</th>
      <th>内容</th>
      <th>できるようになること</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0:00 - 0:20</td>
      <td>環境確認とファイル作成</td>
      <td>HTML をブラウザで開ける</td>
    </tr>
    <tr>
      <td>0:20 - 0:55</td>
      <td>HTML の基本タグ</td>
      <td>見出し、段落、リンク、画像を書く</td>
    </tr>
    <tr>
      <td>0:55 - 1:35</td>
      <td>CSS の基本</td>
      <td>色、余白、文字、枠線</td>
    </tr>
    <tr>
      <td>1:35 - 2:05</td>
      <td>作例ページの部品を作る</td>
      <td>ヘッダー、カード、セクション</td>
    </tr>
    <tr>
      <td>2:05 - 2:30</td>
      <td>見直しと公開準備</td>
      <td>確認しながら修正する</td>
    </tr>
  </tbody>
</table>

---

## この講座で大事にすること

<div class="grid-2">

<div class="card">

### 1. 小さく書く

1回で完成させず、1要素ずつ書く

</div>

<div class="card">

### 2. すぐ確認する

書いたらブラウザで見て、変化を確認する

</div>

</div>

<div class="card">

### 3. 仕組みを理解する

完成形を写すだけではなく、HTML と CSS がどこでつながっているかを見る

</div>

---

## 作例ページを観察する

<div class="grid-2">

<div class="card">

### 画面に見える部品

- プロフィール画像
- 名前と肩書き
- プロフィール文
- できることのカード
- 作品紹介
- 連絡先

</div>

<div class="card">

### HTML/CSS で見る部品

- `header`
- `main`
- `section`
- `h1` / `h2` / `p`
- `img`
- `class`

</div>

</div>

<p class="note">作例: https://0tsu106.github.io/May_class/</p>

---

## まず作るサイトの形

<div class="grid-2">

<div class="card">

### ページ構成

- 上部に名前と肩書き
- 自己紹介
- できること
- 作ったもの
- 連絡先

</div>

<div class="card">

### 最初は文字だけでよい

```text
山田 太郎
Web制作を学んでいます

プロフィール
HTMLとCSSを練習しています

できること
HTML / CSS / Git
```

</div>

</div>

---

## 環境確認

<div class="card">

初学者は「コードを書けること」より「書いた結果を見られること」が先です。

1. VS Code を開く
2. `index.html` を作る
3. ブラウザで開く
4. 変更して、すぐ見直す

</div>

<p class="note">この流れができると、HTML/CSS の学習速度がかなり上がります。</p>

---

## Windows での起動コマンド

<div class="card">

PowerShell で、作業フォルダに移動してローカルサーバーを起動します。

</div>

```powershell
cd path\to\your\portfolio
python -m http.server 8000
```

ブラウザで開く:

```text
http://localhost:8000
```

<p class="note">`python` が使えない場合は、VS Code の Live Server でも代用できます。</p>

---

## Mac での起動コマンド

<div class="card">

Terminal で、作業フォルダに移動してローカルサーバーを起動します。

</div>

```bash
cd /path/to/your/portfolio
python3 -m http.server 8000
```

ブラウザで開く:

```text
http://localhost:8000
```

<p class="note">Mac は `python3` で動くことが多いです。</p>

---

## どうやって結果を確認するか

<div class="grid-2">

<div class="card">

### 見る場所

- ブラウザ
- VS Code のエディタ
- 必要ならブラウザの開発者ツール

</div>

<div class="card">

### 見る順番

1. 文字は出たか
2. 改行や余白はどうか
3. 色は見やすいか
4. 1つ変えたら、1つ確認する

</div>

</div>

---

## HTML の役割

<div class="card">

- HTML は「何があるか」を書く
- 文章の意味を分ける
- 見た目より、内容の順番を先に決める

</div>

```html
<h1>山田 太郎</h1>
<p>Web 制作を勉強しています。</p>
<a href="https://github.com/">GitHub</a>
```

<p class="note">見出し・段落・リンクをまず書けるようになると、ページの骨組みが作れます。</p>

---

## よく使うタグ

<table class="table">
  <thead>
    <tr>
      <th>タグ</th>
      <th>役割</th>
      <th>ポートフォリオでの使い方</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>h1</code> / <code>h2</code></td>
      <td>見出し</td>
      <td>名前、セクション名</td>
    </tr>
    <tr>
      <td><code>p</code></td>
      <td>段落</td>
      <td>自己紹介や説明文</td>
    </tr>
    <tr>
      <td><code>img</code></td>
      <td>画像</td>
      <td>プロフィール画像、作品画像</td>
    </tr>
    <tr>
      <td><code>a</code></td>
      <td>リンク</td>
      <td>GitHub、作品ページ、連絡先</td>
    </tr>
  </tbody>
</table>

---

## 主要な HTML タグと属性

<p class="note">タグで部品を作り、属性で追加情報を指定します。</p>

<table class="table compact">
  <thead>
    <tr>
      <th>書き方</th>
      <th>意味</th>
      <th>使う場面</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>&lt;header&gt;</code></td>
      <td>ページ上部のまとまり</td>
      <td>名前、肩書き、画像</td>
    </tr>
    <tr>
      <td><code>&lt;main&gt;</code></td>
      <td>ページの中心内容</td>
      <td>プロフィール、作品、連絡先</td>
    </tr>
    <tr>
      <td><code>&lt;section&gt;</code></td>
      <td>内容の区切り</td>
      <td>プロフィール欄など</td>
    </tr>
    <tr>
      <td><code>class</code></td>
      <td>CSS を当てるための名前</td>
      <td><code>class="card"</code> で名前を付ける</td>
    </tr>
  </tbody>
</table>

---

## 主要な HTML 属性

<table class="table">
  <thead>
    <tr>
      <th>属性</th>
      <th>使うタグ</th>
      <th>役割</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>href</code></td>
      <td><code>&lt;a&gt;</code></td>
      <td>リンク先 URL を指定する</td>
    </tr>
    <tr>
      <td><code>src</code></td>
      <td><code>&lt;img&gt;</code></td>
      <td>表示する画像ファイルの場所を指定する</td>
    </tr>
    <tr>
      <td><code>alt</code></td>
      <td><code>&lt;img&gt;</code></td>
      <td>画像の説明を書く</td>
    </tr>
    <tr>
      <td><code>id</code></td>
      <td>多くのタグ</td>
      <td>ページ内で1つだけの名前を付ける</td>
    </tr>
  </tbody>
</table>

---

## HTML の最小構成

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>My Portfolio</title>
  </head>
  <body>
    <h1>山田 太郎</h1>
    <p>Web 制作を学んでいます。</p>
  </body>
</html>
```

<p class="note">`head` はページの設定、`body` は画面に出る内容です。</p>

---

## 画像を表示する

```html
<img src="./image/icon.jpg" alt="プロフィール画像" />
```

<div class="grid-2">

<div class="card">

### `src`

画像ファイルの場所を書く

</div>

<div class="card">

### `alt`

画像が表示できないときの説明を書く

</div>

</div>

<p class="note">作例ページのプロフィール画像も、この考え方で表示されています。</p>

---

## class の役割

<div class="card">

`class` は、HTML の部品に名前を付けるために使います。

</div>

```html
<section class="profile">
  <h2>プロフィール</h2>
  <p>HTML と CSS を学んでいます。</p>
</section>
```

```css
.profile {
  background: #ffffff;
  padding: 24px;
}
```

<p class="note">HTML では `class="profile"`、CSS では `.profile` と書きます。</p>

---

## CSS の役割

<div class="card">

- CSS は「どう見せるか」を書く
- 色、余白、サイズ、配置を決める
- HTML と分けると、変更がしやすい

</div>

```css
h1 {
  color: #2563eb;
  margin-bottom: 12px;
}
```

---

## CSS の書き方

<div class="grid-2">

<div class="card">

```css
selector {
  property: value;
}
```

</div>

<div class="card">

- `selector` は対象
- `property` は設定項目
- `value` は値

</div>

</div>

```css
p {
  color: #334155;
  line-height: 1.8;
}
```

---

## 主要な CSS プロパティ

<table class="table">
  <thead>
    <tr>
      <th>プロパティ</th>
      <th>役割</th>
      <th>例</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>color</code></td>
      <td>文字色を変える</td>
      <td><code>color: #25313d;</code></td>
    </tr>
    <tr>
      <td><code>background</code></td>
      <td>背景色を変える</td>
      <td><code>background: #ffffff;</code></td>
    </tr>
    <tr>
      <td><code>font-size</code></td>
      <td>文字の大きさを変える</td>
      <td><code>font-size: 24px;</code></td>
    </tr>
    <tr>
      <td><code>line-height</code></td>
      <td>行間を調整する</td>
      <td><code>line-height: 1.7;</code></td>
    </tr>
    <tr>
      <td><code>width</code></td>
      <td>幅を決める</td>
      <td><code>width: 90%;</code></td>
    </tr>
  </tbody>
</table>

---

## レイアウトで使う CSS プロパティ

<table class="table">
  <thead>
    <tr>
      <th>プロパティ</th>
      <th>役割</th>
      <th>例</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>margin</code></td>
      <td>外側の余白</td>
      <td><code>margin: 40px auto;</code></td>
    </tr>
    <tr>
      <td><code>padding</code></td>
      <td>内側の余白</td>
      <td><code>padding: 20px;</code></td>
    </tr>
    <tr>
      <td><code>border</code></td>
      <td>枠線を付ける</td>
      <td><code>border: 1px solid #ddd;</code></td>
    </tr>
    <tr>
      <td><code>border-radius</code></td>
      <td>角を丸くする</td>
      <td><code>border-radius: 8px;</code></td>
    </tr>
    <tr>
      <td><code>display</code></td>
      <td>並べ方を変える</td>
      <td><code>display: flex;</code></td>
    </tr>
  </tbody>
</table>

---

## margin と padding

<div class="grid-2">

<div class="card">

### `margin`

箱の外側の余白

```css
.box {
  margin-bottom: 24px;
}
```

</div>

<div class="card">

### `padding`

箱の内側の余白

```css
.box {
  padding: 24px;
}
```

</div>

</div>

---

## 練習 1

<div class="exercise card">

次の内容を HTML で書いてください。

1. 見出し「自己紹介」
2. 段落「Web 制作を勉強しています」
3. リンク「GitHub を見る」

書けたらブラウザで表示して、文字が出るか確認する

</div>

```html
<!-- ここに書く -->
```

---

## 練習 1 の解答例

```html
<h1>自己紹介</h1>
<p>Web 制作を勉強しています</p>
<a href="https://github.com/">GitHub を見る</a>
```

<p class="note">まずは「正しいタグを使う」ことを優先します。見た目は後で整えます。</p>

---

## 練習 2

<div class="exercise card">

この HTML を、カードっぽく見えるように CSS で整えてください。

</div>

```html
<article class="profile">
  <h1>山田 太郎</h1>
  <p>フロントエンドを勉強しています。</p>
</article>
```

必要な変更:

1. 背景色
2. 内側の余白
3. 角丸
4. 見出しの色

---

## 練習 2 の解答例

```css
.profile {
  background: #eff6ff;
  padding: 24px;
  border-radius: 16px;
}

.profile h1 {
  color: #2563eb;
}
```

<p class="note">同じ HTML でも、CSS を変えるだけで印象が大きく変わります。</p>

---

## 作例ページの部品

<div class="grid-3">

<div class="card">

### Header

画像、名前、肩書き

</div>

<div class="card">

### Profile

自己紹介、出身地、好きなこと

</div>

<div class="card">

### Cards

できることを3つ並べる

</div>

</div>

<div class="card" style="margin-top: 0.9rem;">

### Works / Contact

作品紹介、連絡先

</div>

---

## header を作る

```html
<header class="site-header">
  <img src="./image/icon.jpg" alt="プロフィール画像" />
  <div>
    <p>Portfolio</p>
    <h1>山田 太郎</h1>
    <p>Web 制作を学んでいます</p>
  </div>
</header>
```

<p class="note">まずはシンプルに書きます。細かい見た目は CSS で整えます。</p>

---

## header を整える

```css
.site-header {
  display: flex;
  align-items: center;
  gap: 24px;
  padding: 48px 10%;
  color: #ffffff;
  background: #2f6f73;
}

.site-header img {
  width: 150px;
  height: 150px;
  object-fit: cover;
  border-radius: 8px;
}
```

<p class="note">作例ページのヘッダーも、横並び・余白・背景色の組み合わせでできています。</p>

---

## section を作る

```html
<main>
  <section class="section">
    <h2>プロフィール</h2>
    <div class="box">
      <p>HTML と CSS を勉強しています。</p>
      <p>好きなこと：デザインを見ること</p>
    </div>
  </section>
</main>
```

<p class="note">`section` はページ内のまとまり、`h2` はそのまとまりの見出しです。</p>

---

## section を整える

```css
main {
  width: min(900px, 90%);
  margin: 40px auto;
}

.section {
  margin-bottom: 32px;
}

.box {
  padding: 20px;
  border: 2px dashed #9aa7b2;
  border-radius: 8px;
  background: #ffffff;
}
```

---

## 横並びを作る

```html
<div class="card-list">
  <div class="card">HTML</div>
  <div class="card">CSS</div>
  <div class="card">GitHub</div>
</div>
```

```css
.card-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

<p class="note">`display: grid` は、カードをきれいに並べたいときに便利です。</p>

---

## 完成イメージの作り方

<div class="grid-2">

<div class="card">

### 1. まず箱を作る

`header` / `main` / `section` / `article` を置く

</div>

<div class="card">

### 2. 中身を入れる

見出し、説明、画像、リンクを追加する

</div>

</div>

<div class="card">

### 3. 見た目を整える

背景色、余白、角丸、幅を少しずつ付ける

</div>

---

## ここでのゴール例

<div class="card">

```text
┌──────────────────────────────────────────────┐
│  画像  山田 太郎                            │
│        Web制作を学んでいます                │
├──────────────────────────────────────────────┤
│  プロフィール                               │
│  HTML と CSS を使って...                    │
├──────────────────────────────────────────────┤
│  できること                                 │
│  HTML / CSS / GitHub                        │
├──────────────────────────────────────────────┤
│  作品 / 連絡先                              │
└──────────────────────────────────────────────┘
```

</div>

<p class="note">目標物の例を参考にしながら、まずは基本のタグとプロパティで作ります。</p>

---

## つまずきやすい点

<div class="grid-2 tight">

<div class="card">

- タグを閉じ忘れる
- `<img>` の `src` を間違える
- `<a>` の `href` を書き忘れる
- class に `.` を付け忘れる
- `margin` と `padding` を混同する
- 一度にたくさん直して、どれが効いたか分からなくなる

</div>

<div class="card">

### 対策

1. 1回に 1 つだけ変える
2. 保存したらブラウザで確認する
3. わからないところは、HTML と CSS を分けて見る

</div>

</div>

---

## 公開までの流れ

<div class="grid-2">

<div class="card">

1. `index.html` を作る
2. `style.css` を作る
3. ローカルで表示する
4. 見た目を整える
5. GitHub Pages で公開する

</div>

<div class="card">

### ここで大事

公開前に、必ず自分の PC で見た目を確認する

</div>

</div>

---

## まとめ

<div class="grid-2">

<div class="card">

### HTML

- 内容の意味を作る
- 見出し、段落、画像、リンクを組み立てる
- `class` で CSS とつなげる

</div>

<div class="card">

### CSS

- 見た目を整える
- 色、余白、配置、文字を調整する
- 少しずつ変えて確認する

</div>

</div>

<p class="note">HTML/CSS は「骨組みを作って、見た目を整える」の繰り返しです。</p>

---

## 次の一歩

1. 自分の名前と自己紹介文に書き換える
2. プロフィール画像を入れる
3. スキルを 3 つ書く
4. 作品リンクを 1 つ入れる
5. 作例ページと見比べて、どの CSS が効いているか確認する

<p class="note">作例: https://0tsu106.github.io/May_class/</p>
