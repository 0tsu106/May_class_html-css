---
marp: true
theme: base
paginate: true
size: 16:9
title: はじめての HTML と CSS
description: 2時間半でポートフォリオの土台を作る初心者向け Marp スライド
style: |
  :root {
    --bg: #0b1220;
    --bg2: #111c33;
    --panel: rgba(15, 23, 42, 0.78);
    --panel-strong: rgba(30, 41, 59, 0.94);
    --text: #e5eefb;
    --muted: #9fb0c8;
    --accent: #67e8f9;
    --accent2: #fbbf24;
    --good: #4ade80;
    --line: rgba(148, 163, 184, 0.26);
  }

  section {
    background:
      radial-gradient(circle at top right, rgba(103, 232, 249, 0.18), transparent 30%),
      radial-gradient(circle at bottom left, rgba(251, 191, 36, 0.14), transparent 24%),
      linear-gradient(135deg, var(--bg), var(--bg2));
    color: var(--text);
    font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif;
    letter-spacing: 0.01em;
  }

  h1, h2, h3 {
    color: #f8fbff;
    margin-bottom: 0.35em;
  }

  h1 {
    font-size: 2.35em;
  }

  h2 {
    font-size: 1.5em;
    border-bottom: 2px solid rgba(103, 232, 249, 0.35);
    padding-bottom: 0.18em;
  }

  a {
    color: #e0f2fe;
    font-weight: 700;
    text-decoration-color: #bae6fd;
    text-decoration-thickness: 0.1em;
    text-underline-offset: 0.18em;
    overflow-wrap: anywhere;
    word-break: break-word;
  }

  code, pre {
    font-family: "SFMono-Regular", "Consolas", "Menlo", monospace;
  }

  code {
    color: #f8fbff;
    background: rgba(148, 163, 184, 0.14);
    border-radius: 0.3em;
    padding: 0.06em 0.32em;
  }

  pre {
    background: #020617;
    border: 1px solid rgba(226, 232, 240, 0.22);
    border-radius: 16px;
    padding: 0.85em 1em;
    box-shadow: 0 18px 50px rgba(2, 6, 23, 0.35);
  }

  pre code {
    background: transparent;
    padding: 0;
    color: #f8fafc;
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
    border-radius: 16px;
    overflow: hidden;
    font-size: 0.9em;
    line-height: 1.55;
    color: #0f172a;
    background: #f8fafc;
    box-shadow: 0 16px 34px rgba(2, 6, 23, 0.22);
  }

  .table th, .table td {
    border: 0;
    border-bottom: 1px solid rgba(15, 23, 42, 0.16);
    padding: 0.68rem 0.78rem;
    vertical-align: top;
  }

  .table th + th,
  .table td + td {
    border-left: 1px solid rgba(15, 23, 42, 0.16);
  }

  .table th {
    background: #1e293b;
    color: #f8fbff;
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
---

<!-- _class: lead -->

# はじめての HTML と CSS

## 2時間半で、ポートフォリオの土台を作る

<p>初学者向けに、書く・確認する・直す を繰り返しながら進めるスライド</p>

---

## 今日のゴール

<div class="grid-2">

<div class="card">

<span class="tag">Goal</span>

1. 自分のポートフォリオサイトの下書きを作る
2. HTML で内容を組み立てる
3. CSS で見た目を整える
4. 自分で結果を確認しながら直せるようになる

</div>

<div class="card">

<span class="tag">What you get</span>

- 自己紹介
- スキル一覧
- 作品リンク
- 連絡先

この 4 つが入った、公開できる最小ページを作る

</div>

</div>

---

## 2時間半の進め方

<table class="table">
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
      <td>見出し、段落、リンク、リストを書く</td>
    </tr>
    <tr>
      <td>0:55 - 1:35</td>
      <td>CSS の基本</td>
      <td>色、余白、枠線を付ける</td>
    </tr>
    <tr>
      <td>1:35 - 2:05</td>
      <td>ポートフォリオ風に整える</td>
      <td>カード、ヘッダー、セクションを作る</td>
    </tr>
    <tr>
      <td>2:05 - 2:30</td>
      <td>見直しと公開準備</td>
      <td>結果確認、修正、GitHub への反映</td>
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

### 3. 直しやすくする

意味のあるタグと class を使うと、あとから読み返しやすい

</div>

---

## まず作るサイトの例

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

### たとえばこう見える

```text
------------------------------------------------
|  山田 太郎                                  |
|  まずは HTML/CSS を学んでいます              |
|                                              |
|  自己紹介                                    |
|  スキル: HTML / CSS / Git                    |
|  作品: GitHub, 作品URL                       |
|  連絡先: X, GitHub, Mail                     |
------------------------------------------------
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

```powershell
Start-Process "http://localhost:8000"
```

<p class="note">`python` が使えない場合は、Python を入れるか、VS Code の Live Server でも代用できます。</p>

---

## Mac での起動コマンド

<div class="card">

Terminal で、作業フォルダに移動してローカルサーバーを起動します。

</div>

```bash
cd /path/to/your/portfolio
python3 -m http.server 8000
```

```bash
open "http://localhost:8000"
```

<p class="note">Mac は `python3` で動くことが多いです。`python` ではなく `python3` を使うのが安全です。</p>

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

<p class="note">見出し・段落・リンクをまず書けるようになると、ポートフォリオの骨組みが作れます。</p>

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
      <td>名前、見出し、セクション名</td>
    </tr>
    <tr>
      <td><code>p</code></td>
      <td>段落</td>
      <td>自己紹介や説明文</td>
    </tr>
    <tr>
      <td><code>ul</code> / <code>li</code></td>
      <td>箇条書き</td>
      <td>スキル一覧や実績</td>
    </tr>
    <tr>
      <td><code>a</code></td>
      <td>リンク</td>
      <td>GitHub、作品ページ、連絡先</td>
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

## まず覚えるプロパティ

<div class="grid-2">

<div class="card">

- `color`
- `background`
- `font-size`
- `margin`
- `padding`

</div>

<div class="card">

- `border`
- `border-radius`
- `display`
- `width`
- `text-align`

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

## ポートフォリオの部品

<div class="grid-3">

<div class="card">

### Hero

名前、肩書き、一言

</div>

<div class="card">

### About

自己紹介、できること

</div>

<div class="card">

### Works

作品、GitHub、リンク

</div>

</div>

<div class="card" style="margin-top: 0.9rem;">

### Contact

連絡先、SNS、メール

</div>

---

## 完成イメージの作り方

<div class="grid-2">

<div class="card">

### 1. まず箱を作る

`header` / `main` / `section` / `article` を置く

</div>

<div class="card">

### 2. 中身を入れる

見出し、説明、リスト、リンクを追加する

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
│  山田 太郎                                  │
│  Web 制作を学んでいます                    │
├──────────────────────────────────────────────┤
│  About                                       │
│  HTML と CSS を使って...                    │
├──────────────────────────────────────────────┤
│  Works                                       │
│  ・作品 1                                    │
│  ・作品 2                                    │
├──────────────────────────────────────────────┤
│  Contact                                     │
│  GitHub / X / Mail                           │
└──────────────────────────────────────────────┘
```

</div>

<p class="note">最初はこのくらいのシンプルさで十分です。完成度より、公開できることを優先します。</p>

---

## つまずきやすい点

<div class="card">

- タグを閉じ忘れる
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

---

## 公開までの流れ

<div class="grid-2">

<div class="card">

1. `index.html` を作る
2. ローカルで表示する
3. 見た目を整える
4. GitHub に上げる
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
- 見出し、段落、リンク、リストを組み立てる

</div>

<div class="card">

### CSS

- 見た目を整える
- 色、余白、配置、文字を調整する

</div>

</div>

<p class="note">ポートフォリオ作りは「HTML で骨組みを作って、CSS で整える」の繰り返しです。</p>

---

## 次の一歩

1. 自分の名前と自己紹介文に書き換える
2. スキルを 3 つ書く
3. 作品リンクを 1 つ入れる
4. Windows / Mac のコマンドでローカル表示を確認する
5. GitHub Pages で公開する

<p class="note">このスライドは、そのまま練習用の進行表として使えます。</p>
