---
marp: true
theme: base
paginate: true
size: 16:9
title: HTML と CSS の基礎
description: Marpで作る、手を動かしながら学べるHTML/CSS入門スライド
style: |
  :root {
    --bg: #0f172a;
    --bg-soft: #111c38;
    --panel: rgba(15, 23, 42, 0.72);
    --panel-strong: rgba(30, 41, 59, 0.92);
    --text: #e2e8f0;
    --muted: #94a3b8;
    --accent: #38bdf8;
    --accent-2: #f59e0b;
    --good: #22c55e;
    --line: rgba(148, 163, 184, 0.28);
  }

  section {
    background:
      radial-gradient(circle at top right, rgba(56, 189, 248, 0.20), transparent 28%),
      radial-gradient(circle at bottom left, rgba(245, 158, 11, 0.16), transparent 24%),
      linear-gradient(135deg, var(--bg), var(--bg-soft));
    color: var(--text);
    font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif;
    letter-spacing: 0.01em;
  }

  h1, h2, h3 {
    color: #f8fafc;
    margin-bottom: 0.35em;
  }

  h1 {
    font-size: 2.2em;
  }

  h2 {
    font-size: 1.45em;
    border-bottom: 2px solid rgba(56, 189, 248, 0.42);
    padding-bottom: 0.15em;
  }

  a {
    color: #7dd3fc;
  }

  code, pre {
    font-family: "SFMono-Regular", "Consolas", "Menlo", monospace;
  }

  code {
    color: #f8fafc;
    background: rgba(148, 163, 184, 0.16);
    border-radius: 0.3em;
    padding: 0.06em 0.32em;
  }

  pre {
    background: var(--panel-strong);
    border: 1px solid var(--line);
    border-radius: 16px;
    padding: 0.85em 1em;
    box-shadow: 0 18px 50px rgba(2, 6, 23, 0.35);
  }

  pre code {
    background: transparent;
    padding: 0;
    color: #e2e8f0;
    font-size: 0.78em;
  }

  .lead {
    display: grid;
    place-items: center;
    text-align: center;
  }

  .lead h1 {
    font-size: 2.7em;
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

  .card {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 18px;
    padding: 0.9rem 1rem;
    box-shadow: 0 18px 40px rgba(2, 6, 23, 0.22);
  }

  .tag {
    display: inline-block;
    font-size: 0.68em;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #082f49;
    background: linear-gradient(135deg, #7dd3fc, #fbbf24);
    border-radius: 999px;
    padding: 0.28em 0.7em;
    margin-bottom: 0.7em;
  }

  .note {
    color: var(--muted);
    font-size: 0.95em;
  }

  .exercise {
    border-left: 5px solid var(--accent-2);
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
    border-collapse: collapse;
    font-size: 0.93em;
  }

  .table th, .table td {
    border: 1px solid var(--line);
    padding: 0.55rem 0.6rem;
    vertical-align: top;
  }

  .table th {
    background: rgba(56, 189, 248, 0.14);
  }
---

<!-- _class: lead -->
# HTML と CSS の基礎
## Marpで学ぶ、見て・書いて・直せる入門

<p>構造をつくる HTML と、見た目を整える CSS を、手を動かしながら理解する</p>

---

## 学習の流れ

<div class="grid-2">

<div class="card">

### 1. まずHTML

画面に置きたい内容を、意味のあるタグで並べる

</div>

<div class="card">

### 2. 次にCSS

その内容に色や余白をつけて、読みやすく整える

</div>

</div>

<div class="card">

### 3. 最後に少しずつ直す

1回で完成させず、1つずつ変更して見た目の変化を確認する

</div>

---

## きょうのゴール

<div class="grid-2">

<div class="card">

<span class="tag">HTML</span>

1. 文章を意味のある部品に分けられる
2. 見出し、段落、リンク、リストを書ける
3. `div` と `span` の役割を説明できる

</div>

<div class="card">

<span class="tag">CSS</span>

1. セレクタとプロパティの関係が分かる
2. 色、余白、配置を変えられる
3. 1つの HTML に複数の見た目を当てられる

</div>

</div>

---

## まず全体像

<div class="grid-2">

<div class="card">

```html
<h1>自己紹介</h1>
<p>こんにちは。HTMLを学んでいます。</p>
<a href="https://example.com">サイトを見る</a>
```

</div>

<div class="card">

```css
h1 {
  color: #2563eb;
}

p {
  line-height: 1.8;
}
```

</div>

</div>

<p class="note">HTML は「何があるか」、CSS は「どう見せるか」を担当します。</p>

---

## HTML と CSS の関係

<div class="card">

HTML は「素材」、CSS は「料理の見た目」に近いです。

- HTML がないと、何を表示するか分からない
- CSS がないと、意味はあるが見た目は素朴になる

</div>

```html
<p class="message">こんにちは</p>
```

```css
.message {
  color: #2563eb;
  font-weight: bold;
}
```

---

## HTML とは

<div class="card">

- HTML は **ページの構造** を書くための言語
- タグで要素を囲んで意味をつける
- ブラウザは HTML を読んで画面を組み立てる

</div>

<div class="card small">

### 代表的なタグ

- `<h1>` 見出し
- `<p>` 段落
- `<a>` リンク
- `<ul>` / `<li>` 箇条書き
- `<img>` 画像

</div>

---

## タグの中身を変えるもの

タグには、見た目ではなく「追加情報」を持たせることがあります。これを **属性** と呼びます。

```html
<a href="https://example.com" target="_blank">サイトを見る</a>
```

<div class="grid-2">

<div class="card">

- `href` はリンク先
- `target="_blank"` は別タブで開く指定

</div>

<div class="card">

属性は `タグ名 属性名="値"` の形で書く

</div>

</div>

---

## HTML の基本形

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="utf-8">
    <title>はじめてのページ</title>
  </head>
  <body>
    <h1>こんにちは</h1>
    <p>これは HTML のページです。</p>
  </body>
</html>
```

<p class="note">`head` はページ情報、`body` は画面に表示する内容です。</p>

---

## ブロック要素とインライン要素

<div class="grid-2">

<div class="card">

### ブロック要素

```html
<div>
<p>
<section>
```

横幅いっぱいに広がり、前後で改行されやすい

</div>

<div class="card">

### インライン要素

```html
<span>
<a>
<strong>
```

文章の流れの中に入る。文字の一部だけを装飾しやすい

</div>

</div>

---

## タグの考え方

<div class="grid-2">

<div class="card">

**開始タグ**

```html
<p>
```

**終了タグ**

```html
</p>
```

</div>

<div class="card">

**要素**

```html
<p>こんにちは</p>
```

タグで囲まれた中身全体を要素として扱う

</div>

</div>

---

## よく使う構造タグ

<table class="table">
  <thead>
    <tr>
      <th>タグ</th>
      <th>役割</th>
      <th>使いどころ</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>div</code></td>
      <td>意味を持たない箱</td>
      <td>まとまりを作るとき</td>
    </tr>
    <tr>
      <td><code>span</code></td>
      <td>意味を持たない行内の箱</td>
      <td>文章の一部だけを囲むとき</td>
    </tr>
    <tr>
      <td><code>section</code></td>
      <td>意味のある区切り</td>
      <td>章や話題ごとのまとまり</td>
    </tr>
  </tbody>
</table>

<p class="note">まずは「意味のあるタグを優先し、足りないときに `div` / `span` を使う」と覚えると整理しやすいです。</p>

---

## HTML を書くときの順番

<div class="card">

1. まず見出しを書く
2. 次に文章やリストで中身を整理する
3. 最後に必要なら `div` でまとめる

</div>

<div class="card">

見た目を気にしすぎず、「文章の意味が伝わるか」を先に確認する

</div>

---

## ここで練習 1

<div class="exercise card">

次の文章を HTML にしてみてください。

1. 見出し「好きなもの」
2. 段落「ラーメンとコーヒーが好きです」
3. リンク「GitHub を見る」

ヒント: `h1`、`p`、`a` を使う

</div>

```html
<!-- ここに書いてみる -->
```

---

## 練習 1 の解答例

```html
<h1>好きなもの</h1>
<p>ラーメンとコーヒーが好きです</p>
<a href="https://github.com">GitHub を見る</a>
```

<p class="note">`href` はリンク先の URL を入れる属性です。</p>

---

## CSS を書くときの順番

<div class="card">

1. まず文字色や背景色をつける
2. 次に余白を整える
3. 最後に配置や大きさを調整する

</div>

<div class="card">

小さな変更を積み重ねると、どの指定が効いたか追いやすくなります。

</div>

---

## CSS とは

<div class="card">

- CSS は **見た目** を指定する言語
- 色、文字サイズ、余白、配置を調整する
- HTML の構造と分けて書ける

</div>

<div class="card small">

### 1行の考え方

```css
selector {
  property: value;
}
```

</div>

---

## CSS の上書き

同じ要素に複数の CSS が当たると、あとから書かれたものが効くことがあります。

```css
p {
  color: blue;
}

p {
  color: red;
}
```

<div class="card">

この場合、`p` の文字色は赤になる

</div>

---

## CSS の基本構文

```css
p {
  color: #1d4ed8;
  font-size: 18px;
  line-height: 1.8;
}
```

<div class="grid-2">

<div class="card">

- `p` がセレクタ
- `{}` の中に指定を書く
- `color` がプロパティ
- `#1d4ed8` が値

</div>

<div class="card">

CSS は「どの要素に」「何を」「どの値で」を指定する

</div>

</div>

---

## セレクタの種類

<table class="table">
  <thead>
    <tr>
      <th>種類</th>
      <th>例</th>
      <th>意味</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>要素セレクタ</td>
      <td><code>p</code></td>
      <td>すべての `p` に適用</td>
    </tr>
    <tr>
      <td>クラスセレクタ</td>
      <td><code>.card</code></td>
      <td>class="card" の要素に適用</td>
    </tr>
    <tr>
      <td>IDセレクタ</td>
      <td><code>#main</code></td>
      <td>id="main" の要素に適用</td>
    </tr>
  </tbody>
</table>

<p class="note">迷ったらまずはクラスセレクタを使うと、再利用しやすくなります。</p>

---

## class を付ける理由

```html
<article class="profile">
  <h1>山田 太郎</h1>
  <p>フロントエンドを勉強しています。</p>
</article>
```

<div class="grid-2">

<div class="card">

- 同じ種類の部品に同じ見た目を当てやすい
- 名前を付けると、あとで読み返しやすい

</div>

<div class="card">

`class` は「この要素は何のための部品か」を示すラベル

</div>

</div>

---

## よく使うプロパティ

<div class="grid-2">

<div class="card">

- `color`: 文字色
- `background`: 背景色
- `font-size`: 文字サイズ
- `margin`: 外側の余白
- `padding`: 内側の余白

</div>

<div class="card">

- `border`: 枠線
- `display`: 表示方法
- `width` / `height`: 大きさ
- `text-align`: 文字の揃え方
- `line-height`: 行間

</div>

</div>

---

## ボックスモデル

```text
外側: margin
┌────────────────────┐
│  枠線: border       │
│  ┌──────────────┐  │
│  │ 内側: padding │  │
│  │  内容: content│  │
│  └──────────────┘  │
└────────────────────┘
```

<p class="note">見た目の調整は、まず `padding` と `margin` を触ると変化を理解しやすいです。</p>

---

## ライブコーディングの手順

<div class="card">

1. HTML を書く
2. ブラウザで表示する
3. CSS を 1 つ足す
4. 変化を確認する
5. 必要なら戻す

</div>

<div class="card">

この繰り返しが、HTML/CSS を身につけるいちばん確実な方法です。

</div>

---

## ここで練習 2

<div class="exercise card">

次の HTML に CSS を足して、見やすいカードにしてください。

1. 背景色を薄い青にする
2. 角を少し丸める
3. 内側の余白を増やす
4. 見出しを青色にする

</div>

```html
<article class="profile">
  <h1>山田 太郎</h1>
  <p>フロントエンドを勉強しています。</p>
</article>
```

---

## 練習 2 の解答例

```css
.profile {
  background: #eff6ff;
  border-radius: 16px;
  padding: 24px;
}

.profile h1 {
  color: #2563eb;
}
```

<p class="note">同じ HTML でも、CSS を変えるだけで印象が大きく変わります。</p>

---

## さらに一歩

<div class="grid-2">

<div class="card">

### 変えてみるもの

- 文字色
- 背景色
- 余白
- 枠線

</div>

<div class="card">

### 見るポイント

- 読みやすくなったか
- まとまりが伝わるか
- 余白が詰まりすぎていないか

</div>

</div>

---

## HTML と CSS をつなげる

```html
<section class="card">
  <h2>お知らせ</h2>
  <p>今週の勉強会は木曜日です。</p>
</section>
```

```css
.card {
  background: white;
  padding: 20px;
  border-radius: 12px;
}
```

<div class="card small">

HTML で「お知らせというまとまり」を作り、CSS で「カードらしく見せる」

</div>

---

## よくあるつまずき

<div class="card">

- タグを閉じ忘れる
- `.` をつけ忘れて class を要素セレクタとして書く
- `margin` と `padding` を混同する
- 1つの要素に CSS を当てすぎて、何が効いているか分からなくなる

</div>

<div class="card">

### 対策

- 1回に1つだけ書き換える
- ブラウザで結果を見る
- セレクタを短く保つ

</div>

---

## 実践ミニ課題

<div class="exercise card">

次の条件を満たす自己紹介カードを作ってください。

1. 名前
2. 一言コメント
3. 好きな技術を3つのリストで表示
4. カード全体に余白と枠線をつける

できたら色を 1 つだけ変えて、印象の変化も確認する

</div>

```html
<article class="bio">
  <h1>...</h1>
  <p>...</p>
  <ul>
    <li>...</li>
    <li>...</li>
    <li>...</li>
  </ul>
</article>
```

---

## まとめ

<div class="grid-2">

<div class="card">

### HTML

- 内容の意味を決める
- 見出し、段落、リンク、リストを組み立てる

</div>

<div class="card">

### CSS

- 見た目を決める
- 色、余白、配置、文字を調整する

</div>

</div>

<p class="note">最初は「意味のあるHTMLを作る」→「必要な見た目をCSSで足す」の順で進めると崩れにくいです。</p>

---

## 次の一歩

1. このスライドの練習問題をそのままコードエディタで打つ
2. `<div>` だけで書いたものを、`section` や `article` に置き換える
3. CSS を 1 プロパティずつ変えて差分を観察する

<p class="note">Marp では、この Markdown をそのままスライドとして配布できます。</p>
