---
marp: true
theme: user
paginate: true
lang: ja
math: mathjax
---

<!--
_class: center-slide
_paginate: false
-->

# スライドタイトル

aaa
bbb

---

# タイトル
## サブタイトル
- 列挙
    - aaa
- 列挙
    - bbb

![bg right:50%](./images/split.svg)

## サブタイトル2
1. 連番
    - ccc
1. 連番
    - ddd

---

# <span class="white">白色</span>
- <span class="red">赤色</span>
- <span class="white">白色</span>
![blur bg cover](./images/background.svg)

---

# 文章の装飾
- インラインコード`250 abcdefghijklmnopqrstuvwxyz ABCDEFGHIJKLMNOPQRSTUVWXYZ`
- aaaと`aaa`と **`aaa`** と**aaa**と*aaa*
- <span class="red">赤色</span>の文字<sup>[1]</sup>です😭:sob:
- <span class="green">緑色</span>の文字です<sup>[2]</sup>:cat:<span class="cyan">シアン</span><span class="gray"><b>グレー太字</b></span><span class="orange"><b>オレンジ太字</b></span>

> 引用1行目
> 引用2行目

↓罫線
<hr>

- キーボードショートカット<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>、<kbd>Alt+R</kbd>、<kbd>Ctrl+K M</kbd>

<div class="footnote">
  1: 脚注<br>
  2: 脚注
</div>

---

# 画像☺️

## 画像のサンプル
![h:10em](./images/landscape.svg)
<span>高さ`10em`の図</span>

---

# 画像を並べる

<div class="gallery">
  <figure>
    <img src="./images/landscape.svg" height="200" alt="横長の画像">
    <figcaption>図1 横長（16:9）</figcaption>
  </figure>
  <figure>
    <img src="./images/square.svg" height="200" alt="正方形の画像">
    <figcaption>図2 正方形（1:1）</figcaption>
  </figure>
  <figure>
    <img src="./images/portrait.svg" height="200" alt="縦長の画像">
    <figcaption>図3 縦長（9:16）<br>キャプションの改行</figcaption>
  </figure>
</div>

---

<!-- _class: compact -->

# 表

| 番号 | 分類 | 設定項目 | 指定例 | 適用範囲 | 記述位置 | 説明 |
| ---: | :---: | :--- | :--- | :---: | :---: | :--- |
| 01 | テーマ | `theme` | `user` | 全体 | 先頭 | スライド全体に適用するテーマを指定します。 |
| 02 | ページ番号 | `paginate` | `true` | 全体 | 先頭 | 各スライドにページ番号を表示します。 |
| 03 | レイアウト | `_class` | `compact` | 個別 | ページ内 | 文字サイズや余白を縮小し、情報量の多い表を収めやすくします。 |
| 04 | 背景色 | `_backgroundColor` | `#eeeeee` | 個別 | ページ内 | 指定したスライドだけ背景色を変更します。 |
| 05 | 文字色 | `_color` | `#333333` | 個別 | ページ内 | スライドの基本となる文字色を指定します。 |

---

# コードブロック

<style scoped>
  pre {
    font-size: 0.75em;
  }
</style>

```javascript
function hello() {
  // コメント
  console.log('Hello, Marp!');
}
```

```sh
alias xargs='xargs '
alias gds='git diff --staged'
```

```shell
$ echo file_{001..003}.txt
file_001.txt file_002.txt file_003.txt
```

```diff
- aaa
+ bbb
```

<ul>
<pre><code><span class="cyan">aaa
aaa</span>
bbb   <span class="red">bbb</span>
<span class="green">bbb</span>
</code></pre>
</ul>

---

# 数式

- エネルギーと質量には$E=mc^2$の関係がある。

$$
\begin{align*}
  \left( \int_0^\infty \frac{\sin x}{\sqrt{x}} \mathrm{d}x \right)^2 =
  \sum_{k=0}^\infty \frac{(2k)!}{2^{2k}(k!)^2} \frac{1}{2k+1} =
  \prod_{k=1}^\infty \frac{4k^2}{4k^2 - 1} = \frac{\pi}{2}
\end{align*}
$$

$$
\begin{aligned}
a& = b+c \\
a_v &= \frac{a}{b} \times 2 \pi \\
T_a&\colon \text{添字が斜体} \\
T_\mathrm{a}&\colon \text{添字が立体} \\
V_\mathrm{a} &= 12 \thinspace \mathrm{V} \\
V_\mathrm{a} &= 12 \, \mathrm{V} \\
\end{aligned}
$$

---

# アラート

<div class="note info">
  <strong>Note</strong>
  <p>aaa</p>
  <p>bbb</p>
</div>

<div class="note warn">
  <p>○○に注意してください。</p>
  <p>■■に注意してください。</p>
</div>

<div class="note alert">
  <p><code>aaa</code>は禁止です。</p>
</div>

<div class="note check">
  <p><code>bbb</code>になりました。</p>
</div>

<div class="note"><p>これは補足事項に使います</p></div>

---

<div class="center-text">

# この見出しを中央に
これは中央寄せされる段落です。

</div>

<div class="right-text">

### この見出しは右寄せ
この段落は右寄せ

</div>

<div class="left-text">左に配置</div>
