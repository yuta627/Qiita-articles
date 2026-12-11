---
title: '【超初心者向け】最高の教材「IBM Quantum Learning」で始める量子情報 #1-3 複数系の古典情報'
tags:
  - 初心者
  - 量子コンピュータ
  - IBM
  - QISKIT
  - 量子情報
private: false
updated_at: '2026-12-11T14:11:55+09:00'
id: edf20c8fc975cc220a99
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
# 本連載について
IBM Quantum Learning で学んだことを日本語でわかりやすくまとめて連載しています。詳しくはこちら⇨[【超初心者向け】最高の教材「IBM Quantum Learning」で始める量子情報 #0 はじめに](https://qiita.com/yutaki0702/items/30549cc80b4b2a515c59)

> ### 🎓 本連載の内容
> - IBM Quantum Learning
└── シリーズ：量子情報と量子計算
　　　　└── コース１：量子情報の基礎
　　　　　　　　└── 複数システム　``📍今回の内容``
> 📖 [公式教材はこちら](https://quantum.cloud.ibm.com/learning/ja)

# 前提知識
- ある程度の高校数学
- 行列計算とディラック記法
　　　└── 記事はこちら(近日公開予定！フォローしてお待ちください)
- 前回までの記事
　　　└── [#1-1 単一系の古典情報](https://qiita.com/yutaki0702/items/c7a2e5cb1320dc29a54f)
　　　└── [#1-2 単一系の量子情報](https://qiita.com/yutaki0702/items/0eb929817624292890ec)

# 複数の系を考える意義

前回までは、サイコロ1個、コイン1枚、ビット1個のように、**一つの系**だけを考えてきました。

しかし、実際のコンピュータはビットを1個だけ使うわけではありませんね。何十億個ものビットが並んで、お互いに影響しあいながら計算をしています。量子コンピュータも同じで、量子ビットを**たくさん並べて**初めて意味のある計算ができます。

そこで今回からは**複数の系**をまとめて扱う方法を学びます。そして、この単元でも大切なことは変わりません。

　**古典情報との対応関係を常に意識しながら学習を進めていく**

ことです。1-1・1-2と同じく、まずは馴染みのある**古典**の複数系から学び、次回それを量子に拡張します。

今回は特に「**テンソル積**」という道具が主役になります。名前はいかついですが、計算自体はただの掛け算の組み合わせです。量子情報ではこの先ずっと使い続けるので、今回じっくり慣れておきましょう。

# 前回の復習

1-1で学んだ古典情報の内容を思い出しておきましょう。今回の内容は、すべてこれを「複数の系」に広げたものです。

:::note
復習：**古典状態ベクトル（確率ベクトル）**
各要素を「その状態になる確率」とするベクトル
- **各要素は非負**
- **各要素の和が1**

例：ビットの状態
```math
\ket{0} = \begin{pmatrix}1\\0\end{pmatrix}　　　
\ket{1} = \begin{pmatrix}0\\1\end{pmatrix}　　　
\frac{1}{2}\ket{0}+\frac{1}{2}\ket{1} = \begin{pmatrix}\frac{1}{2}\\\frac{1}{2}\end{pmatrix}
```
:::

:::note
復習：**測定**
系の状態を確定させること。状態$\ket{\phi}$を測定してaが出る確率は
```math
P(outcome = a) = \bra{a}\ket{\phi}
```
測定後、状態は$\ket{a}$に変わる。
:::

:::note
復習：**古典的操作**
古典状態間の操作は**確率行列**（要素が非負で、各列の和が1の行列）で表される。
例：NOT操作
```math
X = \begin{pmatrix}0&1\\1&0\end{pmatrix}
```
:::

1-1と同じく「**状態 → 測定 → 操作**」の順で、複数系バージョンを見ていきましょう。

# 複数系の古典状態　``📍重要！``

## 2つの系をまとめる

系Xと系Yの2つがあるとします。Xの状態のセットを$\Sigma$、Yの状態のセットを$\Gamma$とします。

例えば、Xをコイン、Yをサイコロにしてみましょう。

```math
\Sigma = \lbrace 表, 裏 \rbrace　　　
\Gamma = \lbrace 1, 2, 3, 4, 5, 6 \rbrace
```

このコインとサイコロを横に並べて、「**2つでひとつの系**」とみなすことにします。この系を$(\mathsf{X}, \mathsf{Y})$と書きます。

では、この合体した系の「状態」には何があるでしょうか？

「コインが表で、サイコロが3」のように、**Xの状態とYの状態のペア**がひとつの状態になりますね。これをペア$(表, 3)$で表すことにすると、考えられる状態は

```math
(表, 1),\ (表, 2),\ \ldots,\ (表, 6),\ (裏, 1),\ \ldots,\ (裏, 6)
```

の$2 \times 6 = 12$通りです。

このように、2つの集合から1つずつ要素を取り出してペアにしたものを全部集めた集合を**直積集合**（**デカルト積**）といいます。

:::note
用語：**直積集合（デカルト積）**
```math
\Sigma \times \Gamma = \lbrace (a, b) \,:\, a \in \Sigma \;\text{かつ}\; b \in \Gamma \rbrace
```
系Xの状態のセットが$\Sigma$、系Yの状態のセットが$\Gamma$のとき、
合体した系$(\mathsf{X}, \mathsf{Y})$の状態のセットは$\Sigma \times \Gamma$になる。
:::

つまり「$(\mathsf{X}, \mathsf{Y})$が状態$(a, b)$にある」とは、「Xが状態aにあり、**かつ**Yが状態bにある」という意味です。とても自然ですね。

:::note info
要素の個数は掛け算になります。
```math
（\Sigma \times \Gamma\ \text{の要素数}）= （\Sigma\ \text{の要素数}）\times（\Gamma\ \text{の要素数}）
```
:::

## 3つ以上の系

3つ以上でも同じです。系$\mathsf{X}_1, \ldots, \mathsf{X}_n$の状態のセットがそれぞれ$\Sigma_1, \ldots, \Sigma_n$なら、まとめた系の状態のセットは

```math
\Sigma_1 \times \cdots \times \Sigma_n = \lbrace (a_1, \ldots, a_n) \,:\, a_1 \in \Sigma_1,\ \ldots,\ a_n \in \Sigma_n \rbrace
```

となります。n個の系の状態を並べた「n個組」がひとつの状態です。

## 状態を文字列で書く

$(a, b)$のようにいちいちカッコとカンマを書くのは面倒なので、**文字列**として$ab$と書いてしまうことがよくあります。

例えばビット2つなら、状態のセットは

```math
\lbrace 0, 1 \rbrace \times \lbrace 0, 1 \rbrace = \lbrace 00, 01, 10, 11 \rbrace
```

です。見慣れた「2ビットの値」になりましたね。

ビット10個なら、$2^{10} = 1024$通りの状態

```math
0000000000,\ 0000000001,\ 0000000010,\ \ldots,\ 1111111111
```

があります。これを$\lbrace 0, 1 \rbrace^{10}$と書きます。

## 系の番号の付け方（Qiskitの並び順）　``📍重要！``

ここで一つ、後々とても大事になる**約束事**があります。

n個の系に名前をつけるとき、教材（とQiskit）では
```math
\mathsf{X}_0, \mathsf{X}_1, \ldots, \mathsf{X}_{n-1}
```
と**0から**番号をつけ、**右から左へ**並べます。

```math
(\mathsf{X}_{n-1}, \ldots, \mathsf{X}_1, \mathsf{X}_0)
```

つまり、文字列$a_{n-1} \cdots a_1 a_0$の**一番右が0番目**の系の状態です。

> ### 例
> 10個のビット$(\mathsf{X}_9, \ldots, \mathsf{X}_0)$の状態が$0000000110$のとき、
> ```math
> \begin{array}{cccccccccc}
> 0&0&0&0&0&0&0&1&1&0\\
> \mathsf{X}_9&\mathsf{X}_8&\mathsf{X}_7&\mathsf{X}_6&\mathsf{X}_5&\mathsf{X}_4&\mathsf{X}_3&\mathsf{X}_2&\mathsf{X}_1&\mathsf{X}_0
> \end{array}
> ```
> より、1になっているのは$\mathsf{X}_1$と$\mathsf{X}_2$で、それ以外は0です。

:::note warn
**注！**
私たちは普段、左から順に「1番目、2番目…」と数えるので、つい**左端を0番目**だと思ってしまいがちです。しかしQiskitでは**右端が0番目（qubit 0）** です。
例えば、Qiskitで量子ビットを3つ使い、測定結果が`'001'`と表示されたら、1になっているのは**qubit 0**です（qubit 2ではありません）。
これは2進数で「右端が1の位（$2^0$の位）」になっているのと同じだ、と覚えておくと混乱しにくいです。
:::

この並び順は、次回以降の量子回路で頻繁に出てくるので、今のうちに慣れておきましょう。

# 確率状態

1-1では、まだ確定していない状態を「各状態になる確率」で表しました。複数系でもまったく同じで、**直積集合の各要素に確率を割り当てる**だけです。

ビット2つ$(\mathsf{X}, \mathsf{Y})$の例を見てみましょう。

```math
\begin{aligned}
P\bigl((\mathsf{X},\mathsf{Y}) = (0,0)\bigr) &= \frac{1}{2} \\
P\bigl((\mathsf{X},\mathsf{Y}) = (0,1)\bigr) &= 0 \\
P\bigl((\mathsf{X},\mathsf{Y}) = (1,0)\bigr) &= 0 \\
P\bigl((\mathsf{X},\mathsf{Y}) = (1,1)\bigr) &= \frac{1}{2}
\end{aligned}
```

XもYも、それぞれ単体で見れば「0か1が確率1/2で出るランダムなビット」です。ですが、**XとYの値は必ず一致**しています（$01$や$10$にはなりません）。

このように、2つの系の値に関係があることを**相関**と言います（あとで正確に定義します）。

イメージとしては、「1枚のコインを投げて、その結果を2枚の紙に書き写した」ような状況です。片方の紙を見れば、もう片方に何が書いてあるかが分かってしまいますね。

## 状態ベクトルの成分の並べ方

この確率状態を、1-1と同じように**ベクトル**で表したいです。

そのためには「どの成分が、どの状態の確率なのか」を決めておく必要があります。ビット1つなら「第1成分が0、第2成分が1」と自然に決まりました。

複数系では、**辞書の順番（アルファベット順）** で並べるという約束を使います。左の文字ほど優先度が高い、つまり**左から順に比べる**ということです。

> ### 例１
> $\lbrace 1, 2, 3 \rbrace \times \lbrace 0, 1 \rbrace$を辞書順に並べると
> ```math
> (1,0),\ (1,1),\ (2,0),\ (2,1),\ (3,0),\ (3,1)
> ```

> ### 例２
> $\lbrace 0, 1 \rbrace \times \lbrace 0, 1 \rbrace$を辞書順に並べると
> ```math
> 00,\ 01,\ 10,\ 11
> ```

> ### 例３
> $\lbrace 0, 1, \ldots, 9 \rbrace \times \lbrace 0, 1, \ldots, 9 \rbrace$を文字列として辞書順に並べると
> ```math
> 00,\ 01,\ 02,\ \ldots,\ 98,\ 99
> ```
> と、2桁の数を小さい順に並べたものになります。

例3から分かるように、この辞書順は普段の**10進数の数の並び**と同じルールです。ビットの場合も、文字列を**2進数として小さい順**に並べたものになります。

この約束を使うと、先ほどの確率状態は次のベクトルで表せます。

```math
\begin{pmatrix}
\frac{1}{2}\\[1mm]
0\\[1mm]
0\\[1mm]
\frac{1}{2}
\end{pmatrix}
\begin{array}{l}
\leftarrow 00\ \text{になる確率}\\[1mm]
\leftarrow 01\ \text{になる確率}\\[1mm]
\leftarrow 10\ \text{になる確率}\\[1mm]
\leftarrow 11\ \text{になる確率}
\end{array}
=
\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}
```

要素は非負で、和は$\frac{1}{2}+0+0+\frac{1}{2}=1$なので、ちゃんと古典状態ベクトルになっていますね。

:::note
**ビット2つの標準基底**
```math
\ket{00} = \begin{pmatrix}1\\0\\0\\0\end{pmatrix}　
\ket{01} = \begin{pmatrix}0\\1\\0\\0\end{pmatrix}　
\ket{10} = \begin{pmatrix}0\\0\\1\\0\end{pmatrix}　
\ket{11} = \begin{pmatrix}0\\0\\0\\1\end{pmatrix}
```
:::

## 独立　``📍重要！``

さて、先ほどの例ではXとYに「相関」がありました。逆に、XとYがお互いに**まったく関係ない**のはどんな状態でしょうか。

例えば、コインを2枚、別々に投げる場合を考えます。1枚目が表だったと分かっても、2枚目が表になる確率は変わりませんね。このように

**片方の結果を知っても、もう片方の確率がまったく変わらない**

とき、2つの系は**独立**であると言います。

高校数学の確率で「独立な試行では$P(A \cap B) = P(A)P(B)$」と習ったのを覚えているでしょうか。まさにそれです。

:::note
用語：**独立**
系$(\mathsf{X}, \mathsf{Y})$の確率状態が、すべての$a \in \Sigma,\ b \in \Gamma$について
```math
P\bigl((\mathsf{X},\mathsf{Y}) = (a,b)\bigr) = P(\mathsf{X} = a)\, P(\mathsf{Y} = b)
```
を満たすとき、XとYは**独立**であるという。
:::

これをベクトルの言葉で言い換えましょう。$(\mathsf{X}, \mathsf{Y})$の状態を

```math
\sum_{(a,b) \in \Sigma \times \Gamma} p_{ab} \ket{ab}
```

と書くとき、XとYが独立であることは、X単体・Y単体の確率ベクトル

```math
\ket{\phi} = \sum_{a \in \Sigma} q_a \ket{a}　　　
\ket{\psi} = \sum_{b \in \Gamma} r_b \ket{b}
```

が存在して、すべての$a, b$について

```math
p_{ab} = q_a r_b
```

が成り立つことと同じです。つまり「**合体した系の確率が、それぞれの確率の掛け算で書ける**」ということですね。

> ### 例１　独立な状態
> ```math
> \frac{1}{6}\ket{00} + \frac{1}{12}\ket{01} + \frac{1}{2}\ket{10} + \frac{1}{4}\ket{11}
> ```
> は、XとYが独立な状態です。実際
> ```math
> \ket{\phi} = \frac{1}{4}\ket{0} + \frac{3}{4}\ket{1}　　　
> \ket{\psi} = \frac{2}{3}\ket{0} + \frac{1}{3}\ket{1}
> ```
> とすると、$p_{ab} = q_a r_b$がすべて成り立ちます。
>
> <details open><summary>確認</summary>
>
> ```math
> \begin{aligned}
> q_0 r_0 &= \frac{1}{4} \times \frac{2}{3} = \frac{1}{6} = p_{00} \\
> q_0 r_1 &= \frac{1}{4} \times \frac{1}{3} = \frac{1}{12} = p_{01} \\
> q_1 r_0 &= \frac{3}{4} \times \frac{2}{3} = \frac{1}{2} = p_{10} \\
> q_1 r_1 &= \frac{3}{4} \times \frac{1}{3} = \frac{1}{4} = p_{11}
> \end{aligned}
> ```
> なお、確率の和は$\frac{1}{6}+\frac{1}{12}+\frac{1}{2}+\frac{1}{4} = \frac{2+1+6+3}{12} = 1$で、ちゃんと確率ベクトルになっています。
> </details>

では、最初に出てきた「値が必ず一致する」状態はどうでしょうか。

> ### 例２　独立でない状態
> ```math
> \frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}
> ```
> は、XとYが独立**ではありません**。
>
> <details><summary>証明</summary>
>
> 独立だと仮定して、$p_{ab} = q_a r_b$を満たす$\ket{\phi}, \ket{\psi}$があったとします。
> $01$になる確率は0なので
> ```math
> q_0 r_1 = p_{01} = 0
> ```
> 掛けて0になるので、$q_0 = 0$または$r_1 = 0$です。
> - $q_0 = 0$のとき：$p_{00} = q_0 r_0 = 0$
> - $r_1 = 0$のとき：$p_{11} = q_1 r_1 = 0$
>
> しかし実際は$p_{00} = p_{11} = \frac{1}{2}$なので、どちらの場合も矛盾します。
> したがって、条件を満たす$\ket{\phi}, \ket{\psi}$は存在せず、XとYは独立ではありません。$\square$
> </details>

直感的にも、「Xが0だと分かったらYも0に確定する」ので、片方を知るともう片方の確率が変わってしまいますね。独立でないのは納得です。

:::note
用語：**相関**
**独立でない**こと。
:::

例2の状態は独立でないので、定義どおり「XとYには相関がある」と言えます。

## テンソル積（ベクトル）　``📍重要！``

独立の条件「$p_{ab} = q_a r_b$」は、**テンソル積**という演算を使うととてもスッキリ書けます。

### 定義

:::note
用語：**テンソル積（ベクトル）**
2つのベクトル
```math
\ket{\phi} = \sum_{a \in \Sigma} \alpha_a \ket{a}　　　
\ket{\psi} = \sum_{b \in \Gamma} \beta_b \ket{b}
```
に対して、テンソル積$\ket{\phi} \otimes \ket{\psi}$を
```math
\ket{\phi} \otimes \ket{\psi} = \sum_{(a,b) \in \Sigma \times \Gamma} \alpha_a \beta_b \ket{ab}
```
と定義する。
:::

式だけ見ると難しそうですが、やっていることは

**「$\ket{\phi}$の成分」と「$\ket{\psi}$の成分」を、すべての組み合わせで掛け算して並べる**

だけです。ブラケット記法で言えば、$\ket{\pi} = \ket{\phi} \otimes \ket{\psi}$の$ab$成分は

```math
\bra{ab}\ket{\pi} = \bra{a}\ket{\phi}\bra{b}\ket{\psi}
```

となります。「$ab$成分 ＝（$a$成分）×（$b$成分）」ということですね。

### 成分で計算してみる

一番大事な、2成分どうしの場合を書いてみましょう。辞書順（$00, 01, 10, 11$）に並べると

```math
\begin{pmatrix}\alpha_0\\\alpha_1\end{pmatrix}
\otimes
\begin{pmatrix}\beta_0\\\beta_1\end{pmatrix}
=
\begin{pmatrix}
\alpha_0 \beta_0\\
\alpha_0 \beta_1\\
\alpha_1 \beta_0\\
\alpha_1 \beta_1
\end{pmatrix}
```

となります。覚え方としては

```math
\begin{pmatrix}\alpha_0\\\alpha_1\end{pmatrix}
\otimes
\begin{pmatrix}\beta_0\\\beta_1\end{pmatrix}
=
\begin{pmatrix}
\alpha_0 \begin{pmatrix}\beta_0\\\beta_1\end{pmatrix}\\[3mm]
\alpha_1 \begin{pmatrix}\beta_0\\\beta_1\end{pmatrix}
\end{pmatrix}
```

のように、「**左のベクトルの各成分に、右のベクトルを丸ごと掛けて縦に積む**」と考えると分かりやすいです。

一般のサイズでも同じで、

```math
\begin{pmatrix}\alpha_1\\\vdots\\\alpha_m\end{pmatrix}
\otimes
\begin{pmatrix}\beta_1\\\vdots\\\beta_k\end{pmatrix}
=
\begin{pmatrix}
\alpha_1 \beta_1\\
\vdots\\
\alpha_1 \beta_k\\
\alpha_2 \beta_1\\
\vdots\\
\alpha_2 \beta_k\\
\vdots\\
\alpha_m \beta_1\\
\vdots\\
\alpha_m \beta_k
\end{pmatrix}
```

と、$m$次元と$k$次元のベクトルのテンソル積は$mk$次元のベクトルになります。状態の数が「掛け算」になったことと、ちゃんと対応していますね。

> ### 例１　独立な状態をテンソル積で作る
> 先ほどの$\ket{\phi} = \frac{1}{4}\ket{0} + \frac{3}{4}\ket{1}$、$\ket{\psi} = \frac{2}{3}\ket{0} + \frac{1}{3}\ket{1}$で計算すると
> ```math
> \begin{pmatrix}\frac{1}{4}\\[1mm]\frac{3}{4}\end{pmatrix}
> \otimes
> \begin{pmatrix}\frac{2}{3}\\[1mm]\frac{1}{3}\end{pmatrix}
> =
> \begin{pmatrix}
> \frac{1}{4}\cdot\frac{2}{3}\\[1mm]
> \frac{1}{4}\cdot\frac{1}{3}\\[1mm]
> \frac{3}{4}\cdot\frac{2}{3}\\[1mm]
> \frac{3}{4}\cdot\frac{1}{3}
> \end{pmatrix}
> =
> \begin{pmatrix}
> \frac{1}{6}\\[1mm]
> \frac{1}{12}\\[1mm]
> \frac{1}{2}\\[1mm]
> \frac{1}{4}
> \end{pmatrix}
> ```
> となり、先ほどの「独立な状態」がそのまま出てきました。

> ### 例２　標準基底どうしのテンソル積
> ```math
> \ket{0} \otimes \ket{1}
> = \begin{pmatrix}1\\0\end{pmatrix} \otimes \begin{pmatrix}0\\1\end{pmatrix}
> = \begin{pmatrix}1 \cdot 0\\1 \cdot 1\\0 \cdot 0\\0 \cdot 1\end{pmatrix}
> = \begin{pmatrix}0\\1\\0\\0\end{pmatrix}
> = \ket{01}
> ```
> <details><summary>残りの3つ</summary>
>
> ```math
> \begin{aligned}
> \ket{0} \otimes \ket{0} &= \begin{pmatrix}1\\0\end{pmatrix} \otimes \begin{pmatrix}1\\0\end{pmatrix} = \begin{pmatrix}1\\0\\0\\0\end{pmatrix} = \ket{00} \\
> \ket{1} \otimes \ket{0} &= \begin{pmatrix}0\\1\end{pmatrix} \otimes \begin{pmatrix}1\\0\end{pmatrix} = \begin{pmatrix}0\\0\\1\\0\end{pmatrix} = \ket{10} \\
> \ket{1} \otimes \ket{1} &= \begin{pmatrix}0\\1\end{pmatrix} \otimes \begin{pmatrix}0\\1\end{pmatrix} = \begin{pmatrix}0\\0\\0\\1\end{pmatrix} = \ket{11}
> \end{aligned}
> ```
> </details>

例2から、標準基底については

:::note
性質：**標準基底のテンソル積**
```math
\ket{a} \otimes \ket{b} = \ket{ab}
```
:::

が成り立つことが分かります。「Xが$a$、Yが$b$」という状態は、$\ket{a}$と$\ket{b}$のテンソル積で表されるわけです。

:::note warn
**注！**
テンソル積は**順番を入れ替えると結果が変わります**。例えば
```math
\ket{0} \otimes \ket{1} = \ket{01} \neq \ket{10} = \ket{1} \otimes \ket{0}
```
です。左に書いたものが左の系（文字列の左側）に対応する、と意識しておきましょう。
:::

### 独立をテンソル積で言い換える

テンソル積の$ab$成分は$\alpha_a \beta_b$でした。これは独立の条件$p_{ab} = q_a r_b$と全く同じ形です。つまり

:::note
性質：**独立とテンソル積**
系$(\mathsf{X}, \mathsf{Y})$の確率状態$\ket{\pi}$について、XとYが独立であることは、
X、Yそれぞれの確率ベクトル$\ket{\phi}, \ket{\psi}$を用いて
```math
\ket{\pi} = \ket{\phi} \otimes \ket{\psi}
```
と書けることと同じ。このような状態を**積状態**（**積ベクトル**）という。
:::

と言い換えられます。「独立 ＝ テンソル積で書ける」と覚えておきましょう。

逆に、$\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$のように**テンソル積で書けない状態は相関がある**ことになります。

### 書き方の省略

テンソル積はこの先何度も出てくるので、いくつかの省略記法があります。どれも同じ意味です。

```math
\ket{\phi} \otimes \ket{\psi}
= \ket{\phi}\ket{\psi}
= \ket{\phi \otimes \psi}
```

標準基底なら

```math
\ket{a} \otimes \ket{b} = \ket{ab} = \ket{a, b}
```

とも書きます。$\ket{a,b}$のカンマ付きの書き方は、例えば状態の名前が2桁以上の数のときなど、文字列だと紛らわしい場合に便利です。

### 双線形性

テンソル積には、**双線形性**というとても便利な性質があります。片方を固定すると、もう片方について「線形」（分配法則が使えて、定数を外に出せる）という性質です。

:::note
性質：**双線形性**
1. 第1引数について線形
```math
\begin{aligned}
\bigl(\ket{\phi_1} + \ket{\phi_2}\bigr) \otimes \ket{\psi} &= \ket{\phi_1} \otimes \ket{\psi} + \ket{\phi_2} \otimes \ket{\psi} \\
\bigl(\alpha\ket{\phi}\bigr) \otimes \ket{\psi} &= \alpha \bigl(\ket{\phi} \otimes \ket{\psi}\bigr)
\end{aligned}
```
2. 第2引数について線形
```math
\begin{aligned}
\ket{\phi} \otimes \bigl(\ket{\psi_1} + \ket{\psi_2}\bigr) &= \ket{\phi} \otimes \ket{\psi_1} + \ket{\phi} \otimes \ket{\psi_2} \\
\ket{\phi} \otimes \bigl(\alpha\ket{\psi}\bigr) &= \alpha \bigl(\ket{\phi} \otimes \ket{\psi}\bigr)
\end{aligned}
```
:::

これは、普通の掛け算の**展開**$(a+b)c = ac + bc$と同じ感覚で使えるということです。ただし、先ほど注意したように**順番だけは入れ替えてはいけません**。

> ### 例
> ```math
> \begin{aligned}
> &\left(\frac{1}{2}\ket{0} + \frac{1}{2}\ket{1}\right) \otimes \ket{0} \\
> &= \frac{1}{2}\ket{0} \otimes \ket{0} + \frac{1}{2}\ket{1} \otimes \ket{0} \\
> &= \frac{1}{2}\ket{00} + \frac{1}{2}\ket{10}
> \end{aligned}
> ```
> 成分で計算した
>```math
>\begin{pmatrix}\frac{1}{2} \\ \frac{1}{2}\end{pmatrix} \otimes \begin{pmatrix}1 \\ 0\end{pmatrix} = \begin{pmatrix}\frac{1}{2} \\ 0 \\ \frac{1}{2} \\ 0\end{pmatrix}
>```
と一致しますね。

また、各式の2行目から、定数（スカラー）はテンソル積の中を**自由に移動できる**ことが分かります。

```math
\bigl(\alpha\ket{\phi}\bigr) \otimes \ket{\psi}
= \ket{\phi} \otimes \bigl(\alpha\ket{\psi}\bigr)
= \alpha\bigl(\ket{\phi} \otimes \ket{\psi}\bigr)
```

なので、どこに定数を書いても同じ意味になり、単に$\alpha\ket{\phi}\ket{\psi}$と書いて構いません。

### 3つ以上の系

3つ以上の系でも、独立とテンソル積はそのまま拡張できます。

:::note
用語：**テンソル積（3つ以上）**
```math
\ket{\psi} = \ket{\phi_{n-1}} \otimes \cdots \otimes \ket{\phi_0}
```
は、すべての成分について
```math
\bra{a_{n-1} \cdots a_0}\ket{\psi} = \bra{a_{n-1}}\ket{\phi_{n-1}} \cdots \bra{a_0}\ket{\phi_0}
```
が成り立つベクトル。（各成分は、それぞれの成分の掛け算）
:::

2つずつ順番に計算する

```math
\ket{\phi_{n-1}} \otimes \cdots \otimes \ket{\phi_0}
= \ket{\phi_{n-1}} \otimes \bigl(\ket{\phi_{n-2}} \otimes \cdots \otimes \ket{\phi_0}\bigr)
```

という定義の仕方もあり、どちらも同じ結果になります。また2つのときと同じく、それぞれの引数について線形です（**多重線形性**）。

標準基底についても

```math
\ket{a_{n-1}} \otimes \cdots \otimes \ket{a_0} = \ket{a_{n-1} \cdots a_0}
```

が成り立ちます。例えば$\ket{1} \otimes \ket{0} \otimes \ket{1} = \ket{101}$です。

> ### 例　ランダムなビット3つ
> 3つのビットがそれぞれ独立に確率1/2で0か1になる状態は
> ```math
> \begin{pmatrix}\frac{1}{2}\\\frac{1}{2}\end{pmatrix} \otimes \begin{pmatrix}\frac{1}{2}\\\frac{1}{2}\end{pmatrix} \otimes \begin{pmatrix}\frac{1}{2}\\\frac{1}{2}\end{pmatrix}
> = \begin{pmatrix}\frac{1}{2}\\\frac{1}{2}\end{pmatrix} \otimes \begin{pmatrix}\frac{1}{4}\\\frac{1}{4}\\\frac{1}{4}\\\frac{1}{4}\end{pmatrix}
> = \frac{1}{8}\sum_{s \in \lbrace 0,1 \rbrace^3} \ket{s}
> ```
> となり、$000$から$111$の8通りがすべて確率1/8で出る状態になります。

:::note info
系がテンソル積で書ける状態にあるとき、3つ以上の場合は正確には「**互いに独立**」と言います。3つ以上の系には「どの2つを取っても独立（ペアごとの独立）」など別の種類の独立もありますが、このコースでは扱いません。
:::

## 練習問題[1]
(1) 次のテンソル積を計算し、ブラケット記法で表せ。
```math
\left(\frac{1}{3}\ket{0} + \frac{2}{3}\ket{1}\right) \otimes \left(\frac{3}{4}\ket{0} + \frac{1}{4}\ket{1}\right)
```
(2) ビット2つ$(\mathsf{X}, \mathsf{Y})$の次の確率状態について、XとYが独立かどうかを判定せよ。
```math
\frac{1}{3}\ket{00} + \frac{1}{6}\ket{01} + \frac{1}{6}\ket{10} + \frac{1}{3}\ket{11}
```

> ヒント
> (2) 独立だと仮定して$p_{ab} = q_a r_b$とおき、$p_{00}\,p_{11}$と$p_{01}\,p_{10}$をそれぞれ$q, r$で表してみましょう。

<details><summary>解答</summary>

(1)

```math
\begin{aligned}
&\begin{pmatrix}\frac{1}{3}\\[1mm]\frac{2}{3}\end{pmatrix} \otimes \begin{pmatrix}\frac{3}{4}\\[1mm]\frac{1}{4}\end{pmatrix}
= \begin{pmatrix}\frac{1}{3}\cdot\frac{3}{4}\\[1mm]\frac{1}{3}\cdot\frac{1}{4}\\[1mm]\frac{2}{3}\cdot\frac{3}{4}\\[1mm]\frac{2}{3}\cdot\frac{1}{4}\end{pmatrix}
= \begin{pmatrix}\frac{1}{4}\\[1mm]\frac{1}{12}\\[1mm]\frac{1}{2}\\[1mm]\frac{1}{6}\end{pmatrix} \\
&= \frac{1}{4}\ket{00} + \frac{1}{12}\ket{01} + \frac{1}{2}\ket{10} + \frac{1}{6}\ket{11}　　\cdots\text{(答)}
\end{aligned}
```

（検算：$\frac{1}{4}+\frac{1}{12}+\frac{1}{2}+\frac{1}{6} = \frac{3+1+6+2}{12} = 1$）

(2) 独立ではない（相関がある）$\cdots\text{(答)}$

独立だと仮定し、$p_{ab} = q_a r_b$を満たす確率ベクトル$\ket{\phi}, \ket{\psi}$があったとする。このとき

```math
p_{00}\,p_{11} = (q_0 r_0)(q_1 r_1) = (q_0 r_1)(q_1 r_0) = p_{01}\,p_{10}
```

が成り立つはずである。しかし実際には

```math
p_{00}\,p_{11} = \frac{1}{3} \cdot \frac{1}{3} = \frac{1}{9}　　
p_{01}\,p_{10} = \frac{1}{6} \cdot \frac{1}{6} = \frac{1}{36}
```

であり、$\frac{1}{9} \neq \frac{1}{36}$なので矛盾する。したがってXとYは独立ではない。$\square$

</details>

<details><summary>解説</summary>

(2)の状態では、XもYも単体で見ると0と1が確率1/2ずつです（例えば$P(\mathsf{X}=0) = \frac{1}{3}+\frac{1}{6} = \frac{1}{2}$）。もし独立なら、すべての組み合わせが$\frac{1}{2}\times\frac{1}{2} = \frac{1}{4}$になるはずですが、実際には「同じ値（$00, 11$）」が出やすく（$\frac{1}{3}$）、「違う値（$01, 10$）」が出にくい（$\frac{1}{6}$）ので、相関があることが分かります。

なお、ビット2つの場合「$p_{00}\,p_{11} = p_{01}\,p_{10}$」は独立であるための**必要条件**です。（実は十分条件でもありますが、ここでは使いません。）

</details>

---

# 測定

## すべての系を測定する場合

すべての系を測定する場合は簡単です。複数系を「ひとつの大きな系」とみなせば、1-1の測定とまったく同じです。

例えば$\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$を、XとYの両方とも測定すると

```mermaid
graph TB
Start(["1/2|00>+1/2|11>"])-->|1/2| A["|00>"]
Start(["1/2|00>+1/2|11>"])-->|1/2| B["|11>"]
```

となります。$00$（Xが0、Yが0）が確率1/2、$11$が確率1/2で得られ、測定後の状態はそれぞれ$\ket{00}$、$\ket{11}$になります。

## 一部の系だけを測定する場合　``📍重要！``

では、**Xだけを測定して、Yは測定しない**場合はどうなるでしょうか。

このとき、

1. Xの測定結果がそれぞれ出る確率
2. 測定後、（まだ測定していない）Yの状態

の2つを考える必要があります。

:::note info
3つ以上の系の一部を測定する場合も、「測定する系をまとめて1つ」「測定しない系をまとめて1つ」とみなせば、2つの系の場合に帰着できます。
:::

### Xの結果が出る確率

Xだけを測ったときに$a$が出る確率は、「もしYも一緒に測っていたら」と考えたときの確率と一致するはずです。Yがどんな値でもよいので、Yについて**足し合わせれば**よいですね。

:::note
用語：**周辺確率（縮約された確率状態）**
```math
P(\mathsf{X} = a) = \sum_{b \in \Gamma} P\bigl((\mathsf{X},\mathsf{Y}) = (a,b)\bigr)
```
:::

例えば、「コインとサイコロを同時に投げて、コインだけ見る」とき、コインが表になる確率は「(表,1)〜(表,6)の確率の合計」になる、ということです。

これが成り立たないと、とても奇妙なことが起きます。もし「Yを測るかどうか」でXの確率が変わってしまうなら、遠く離れた場所（例えば別の銀河）にあるYを測るかどうかで、手元のXの確率を変えられることになり、**光より速く情報を送れて**しまいます。これは物理的にありえません。

また、確率を「どれくらいそう信じているか」と解釈しても、他の誰かがYを見たかどうか（しかも何が見えたかは知らない）で、Xについての自分の予想が変わるのはおかしいですね。

### 測定後のYの状態

Xの結果が$a$だと分かったあとも、Yはまだ測定していないので、Yについては不確かさが残ります。そこで、「Xが$a$だった」という条件のもとでのYの確率、つまり**条件付き確率**を使います。

:::note
用語：**条件付き確率**
```math
P(\mathsf{Y} = b \mid \mathsf{X} = a) = \frac{P\bigl((\mathsf{X},\mathsf{Y}) = (a,b)\bigr)}{P(\mathsf{X} = a)}
```
「Xがaである」と分かったときに「Yがbである」確率。
:::

:::note warn
$P(\mathsf{X} = a) = 0$のときは0で割ることになってしまいますが、その場合はそもそも$a$が測定結果として出てこないので、気にしなくて大丈夫です。
:::

### ベクトルで書くと

状態を$\ket{\pi} = \sum_{(a,b)} p_{ab}\ket{ab}$とすると

- Xの結果が$a$になる確率：
```math
P(\mathsf{X} = a) = \sum_{c \in \Gamma} p_{ac}
```
- 結果が$a$だったときの、Yの状態：
```math
\ket{\psi_a} = \frac{\sum_{b \in \Gamma} p_{ab}\ket{b}}{\sum_{c \in \Gamma} p_{ac}}
```
- 結果が$a$だったときの、$(\mathsf{X}, \mathsf{Y})$全体の状態：
```math
\ket{a} \otimes \ket{\psi_a}
```

$\ket{\psi_a}$は、「Xが$a$の部分だけを取り出したベクトル$\sum_b p_{ab}\ket{b}$」を、**成分の和が1になるように割って調整（正規化）したもの**です。

文字ばかりで分かりにくいので、具体例で計算してみましょう。

> ### 例１　相関のあるビット2つ
> $\ket{\pi} = \frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$で、Xだけを測定します。
>
> 双線形性を使って、Xの状態ごとにまとめると
> ```math
> \ket{\pi} = \ket{0} \otimes \left(\frac{1}{2}\ket{0}\right) + \ket{1} \otimes \left(\frac{1}{2}\ket{1}\right)
> ```
> カッコの中の成分の和がXの結果の確率なので、$P(\mathsf{X}=0) = \frac{1}{2}$、$P(\mathsf{X}=1) = \frac{1}{2}$です。
> カッコの中をその確率で割ると、測定後のYの状態は
> - Xが0のとき：$\frac{\frac{1}{2}\ket{0}}{\frac{1}{2}} = \ket{0}$
> - Xが1のとき：$\frac{\frac{1}{2}\ket{1}}{\frac{1}{2}} = \ket{1}$
>
> ```mermaid
> graph TB
> Start(["1/2|00>+1/2|11>"])-->|"1/2 (X=0)"| A["|0>⊗|0>"]
> Start(["1/2|00>+1/2|11>"])-->|"1/2 (X=1)"| B["|1>⊗|1>"]
> ```
> Yを測っていないのに、Yの状態まで確定してしまいました。これが「相関がある」ということの意味ですね。

> ### 例２　教材の例
> Xの状態のセットを$\Sigma = \lbrace 0, 1 \rbrace$、Yの状態のセットを$\Gamma = \lbrace 1, 2, 3 \rbrace$とし、
> ```math
> \ket{\pi} = \frac{1}{2}\ket{0,1} + \frac{1}{12}\ket{0,3} + \frac{1}{12}\ket{1,1} + \frac{1}{6}\ket{1,2} + \frac{1}{6}\ket{1,3}
> ```
> のXだけを測定します。
>
> **Step1** Xの状態ごとにまとめる（双線形性）
> ```math
> \ket{\pi} = \ket{0} \otimes \left(\frac{1}{2}\ket{1} + \frac{1}{12}\ket{3}\right) + \ket{1} \otimes \left(\frac{1}{12}\ket{1} + \frac{1}{6}\ket{2} + \frac{1}{6}\ket{3}\right)
> ```
>
> **Step2** カッコ内の和から、Xの結果の確率を求める
> ```math
> \begin{aligned}
> P(\mathsf{X} = 0) &= \frac{1}{2} + \frac{1}{12} = \frac{7}{12} \\
> P(\mathsf{X} = 1) &= \frac{1}{12} + \frac{1}{6} + \frac{1}{6} = \frac{5}{12}
> \end{aligned}
> ```
> $\frac{7}{12} + \frac{5}{12} = 1$なので、ちゃんと確率になっています。
>
> **Step3** カッコ内をその確率で割って、Yの状態を求める
> ```math
> \begin{aligned}
> \text{X=0のとき：}&\ \frac{\frac{1}{2}\ket{1} + \frac{1}{12}\ket{3}}{\frac{7}{12}} = \frac{6}{7}\ket{1} + \frac{1}{7}\ket{3} \\
> \text{X=1のとき：}&\ \frac{\frac{1}{12}\ket{1} + \frac{1}{6}\ket{2} + \frac{1}{6}\ket{3}}{\frac{5}{12}} = \frac{1}{5}\ket{1} + \frac{2}{5}\ket{2} + \frac{2}{5}\ket{3}
> \end{aligned}
> ```
>
> ```mermaid
> graph TB
> Start(["|π>"])-->|"7/12 (X=0)"| A["|0>⊗(6/7|1>+1/7|3>)"]
> Start(["|π>"])-->|"5/12 (X=1)"| B["|1>⊗(1/5|1>+2/5|2>+2/5|3>)"]
> ```

:::note
**一部の系を測定するときの手順**
1. 双線形性を使い、**測定する系の状態ごとにまとめる**
2. カッコ内の成分の和が、その**測定結果の確率**
3. カッコ内をその確率で割ったものが、**測定後の残りの系の状態**
:::

---

# 操作

1-1では、古典状態間の操作は**確率行列**で表されることを学びました。

複数系でも、まとめて「ひとつの系」とみなせば同じです。$(\mathsf{X}, \mathsf{Y})$への操作は、行と列が$\Sigma \times \Gamma$の要素（辞書順）に対応する確率行列で表されます。ビット2つなら$4 \times 4$の確率行列です。

## 制御NOT（CNOT）

ビット2つ$(\mathsf{X}, \mathsf{Y})$に対する、次の操作を考えます。

:::note
**操作**
Xが1ならば、YにNOT操作をする。そうでなければ何もしない。
:::

これは**制御NOT（CNOT）** と呼ばれる操作で、Xを**制御ビット**、Yを**標的ビット**と言います。各状態がどう変わるかを書くと

```math
\begin{aligned}
\ket{00} &\mapsto \ket{00} \\
\ket{01} &\mapsto \ket{01} \\
\ket{10} &\mapsto \ket{11} \\
\ket{11} &\mapsto \ket{10}
\end{aligned}
```

です。1-1で見たように、行列の**第n列は「n番目の状態が移る先」** なので、これを並べると

```math
\text{CNOT} =
\begin{pmatrix}
1 & 0 & 0 & 0\\
0 & 1 & 0 & 0\\
0 & 0 & 0 & 1\\
0 & 0 & 1 & 0
\end{pmatrix}
```

となります。

<details><summary>確認（|10>への作用）</summary>

```math
\text{CNOT}\ket{10} =
\begin{pmatrix}
1 & 0 & 0 & 0\\
0 & 1 & 0 & 0\\
0 & 0 & 0 & 1\\
0 & 0 & 1 & 0
\end{pmatrix}
\begin{pmatrix}0\\0\\1\\0\end{pmatrix}
= \begin{pmatrix}0\\0\\0\\1\end{pmatrix}
= \ket{11}
```
</details>

役割を入れ替えて、**Yを制御ビット、Xを標的ビット**にすると

```math
\begin{aligned}
\ket{00} &\mapsto \ket{00} \\
\ket{01} &\mapsto \ket{11} \\
\ket{10} &\mapsto \ket{10} \\
\ket{11} &\mapsto \ket{01}
\end{aligned}
\qquad
\begin{pmatrix}
1 & 0 & 0 & 0\\
0 & 0 & 0 & 1\\
0 & 0 & 1 & 0\\
0 & 1 & 0 & 0
\end{pmatrix}
```

となり、行列が変わります。どちらが制御ビットかで別の操作になるので注意しましょう。

## 確率的な操作の例

次の操作を考えます。

:::note
**操作**
次の2つのうち一方を、それぞれ確率1/2で行う。
1. YをXと同じ値にする
2. XをYと同じ値にする
:::

1、2の操作はそれぞれ

```math
\begin{array}{ll}
\text{1. YをXと同じに：} & \ket{00} \mapsto \ket{00},\ \ket{01} \mapsto \ket{00},\ \ket{10} \mapsto \ket{11},\ \ket{11} \mapsto \ket{11} \\
\text{2. XをYと同じに：} & \ket{00} \mapsto \ket{00},\ \ket{01} \mapsto \ket{11},\ \ket{10} \mapsto \ket{00},\ \ket{11} \mapsto \ket{11}
\end{array}
```

なので、それぞれの行列を確率1/2ずつ足し合わせて

```math
\begin{pmatrix}
1 & \frac{1}{2} & \frac{1}{2} & 0\\
0 & 0 & 0 & 0\\
0 & 0 & 0 & 0\\
0 & \frac{1}{2} & \frac{1}{2} & 1
\end{pmatrix}
=
\frac{1}{2}
\begin{pmatrix}
1 & 1 & 0 & 0\\
0 & 0 & 0 & 0\\
0 & 0 & 0 & 0\\
0 & 0 & 1 & 1
\end{pmatrix}
+
\frac{1}{2}
\begin{pmatrix}
1 & 0 & 1 & 0\\
0 & 0 & 0 & 0\\
0 & 0 & 0 & 0\\
0 & 1 & 0 & 1
\end{pmatrix}
```

となります。各列の和はどれも1（例えば第2列は$\frac{1}{2}+\frac{1}{2}=1$）なので、確率行列になっていますね。各状態は

```math
\begin{aligned}
\ket{00} &\mapsto \ket{00} \\
\ket{01} &\mapsto \frac{1}{2}\ket{00} + \frac{1}{2}\ket{11} \\
\ket{10} &\mapsto \frac{1}{2}\ket{00} + \frac{1}{2}\ket{11} \\
\ket{11} &\mapsto \ket{11}
\end{aligned}
```

と変わります。$\ket{01}$から、最初に見た「相関のある状態」$\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$が作られていますね。

## 3ビットの例

3ビット以上でも同じです。例えば、3ビットを0〜7の2進数とみなして「1を足し、8で割った余りをとる」操作は

```math
\sum_{k=0}^{7} \ket{(k+1) \bmod 8}\bra{k}
= \ket{001}\bra{000} + \ket{010}\bra{001} + \cdots + \ket{111}\bra{110} + \ket{000}\bra{111}
```

と書けます（ケットの中の0〜7は3ビットの2進数表記のこと）。$\ket{b}\bra{a}$は「$a$を$b$に移す」部品だと思ってください。行列で書くと

```math
\begin{pmatrix}
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1\\
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 0 & 1 & 0 & 0 & 0 & 0\\
0 & 0 & 0 & 0 & 1 & 0 & 0 & 0\\
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0\\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0
\end{pmatrix}
```

です。

## 独立な操作とテンソル積（行列）　``📍重要！``

最後に、**それぞれの系に別々の操作を独立に行う**場合を考えます。

Xには確率行列$M$の操作を、Yには（Xとは無関係に）確率行列$N$の操作を行うとします。このとき、$(\mathsf{X}, \mathsf{Y})$全体への操作はどんな行列になるでしょうか。

答えは、ベクトルのときと同じく**テンソル積**です。そこでまず、行列のテンソル積を定義しましょう。

:::note
用語：**テンソル積（行列）**
```math
M = \sum_{a,b \in \Sigma} \alpha_{ab}\ket{a}\bra{b}　　　
N = \sum_{c,d \in \Gamma} \beta_{cd}\ket{c}\bra{d}
```
に対して
```math
M \otimes N = \sum_{a,b \in \Sigma}\sum_{c,d \in \Gamma} \alpha_{ab}\beta_{cd}\ket{ac}\bra{bd}
```
成分で書くと
```math
\bra{ac}M \otimes N\ket{bd} = \bra{a}M\ket{b}\bra{c}N\ket{d}
```
:::

ベクトルのときと同じく、「**成分どうしを、すべての組み合わせで掛ける**」だけです。2×2行列どうしなら

```math
\begin{pmatrix}\alpha_{00} & \alpha_{01}\\\alpha_{10} & \alpha_{11}\end{pmatrix} \otimes N
=
\begin{pmatrix}\alpha_{00}N & \alpha_{01}N\\\alpha_{10}N & \alpha_{11}N\end{pmatrix}
```

のように、「**左の行列の各成分に、右の行列を丸ごと掛けて敷き詰める**」と計算できます。ベクトルの「丸ごと掛けて縦に積む」と同じ発想ですね。（教材には一般サイズでの書き下しがありますが、やっていることはこれと同じです。）

:::note
性質：**行列のテンソル積**
1. ベクトルのテンソル積との関係
```math
(M \otimes N)\bigl(\ket{\phi} \otimes \ket{\psi}\bigr) = \bigl(M\ket{\phi}\bigr) \otimes \bigl(N\ket{\psi}\bigr)
```
2. 積との関係（乗法性）
```math
(M_1 \otimes N_1)(M_2 \otimes N_2) = (M_1 M_2) \otimes (N_1 N_2)
```
:::

性質1は「それぞれに操作してからテンソル積をとる」のと「テンソル積をとってから$M \otimes N$で操作する」のが同じ、ということです。実はこの性質を満たす行列は$M \otimes N$ただ一つなので、これを定義にすることもできます。

この性質1から、

:::note
性質：**独立な操作**
Xに$M$、Yに$N$を独立に行う操作は、$(\mathsf{X}, \mathsf{Y})$全体への操作として
```math
M \otimes N
```
で表される。
:::

と言えます。ここまでをまとめると、

　**状態でも操作でも、テンソル積は「独立」を表す**

ということになります。

3つ以上の行列のテンソル積も、ベクトルのときと同じように定義でき、乗法性も同様に成り立ちます。

> ### 例１　ランダムなリセットとNOT
> 1-1で扱った「0ならそのまま、1なら確率1/2で0にする」操作
> ```math
> P = \begin{pmatrix}1 & \frac{1}{2}\\0 & \frac{1}{2}\end{pmatrix}
> ```
> をXに、NOT操作
>```math
>X = \pmatrix{0&1\\1&0}
>```
>をYに、独立に行います。
> ```math
> \begin{aligned}
> P \otimes X
> &= \begin{pmatrix}1 \cdot X & \frac{1}{2} X\\0 \cdot X & \frac{1}{2} X\end{pmatrix} \\
> &= \begin{pmatrix}
> 0 & 1 & 0 & \frac{1}{2}\\
> 1 & 0 & \frac{1}{2} & 0\\
> 0 & 0 & 0 & \frac{1}{2}\\
> 0 & 0 & \frac{1}{2} & 0
> \end{pmatrix}
> \end{aligned}
> ```
> 各列の和はすべて1で、確率行列になっています。
>
> <details><summary>性質1の確認（|10>への作用）</summary>
>
> 行列で直接計算すると（第3列を取り出す）
> ```math
> (P \otimes X)\ket{10} = \begin{pmatrix}0\\\frac{1}{2}\\0\\\frac{1}{2}\end{pmatrix} = \frac{1}{2}\ket{01} + \frac{1}{2}\ket{11}
> ```
> 一方、別々に計算すると
> ```math
> \begin{aligned}
> (P\ket{1}) \otimes (X\ket{0})
> &= \left(\frac{1}{2}\ket{0} + \frac{1}{2}\ket{1}\right) \otimes \ket{1} \\
> &= \frac{1}{2}\ket{01} + \frac{1}{2}\ket{11}
> \end{aligned}
> ```
> となり、一致します。
> </details>

> ### 例２　片方には何もしない
> 片方の系に**何もしない**ときは、「何もしない操作」＝**単位行列$I$** を使います。
> 例えば、Xを0にリセットし、Yには何もしない操作は
> ```math
> \begin{pmatrix}1 & 1\\0 & 0\end{pmatrix} \otimes \begin{pmatrix}1 & 0\\0 & 1\end{pmatrix}
> = \begin{pmatrix}1 \cdot I & 1 \cdot I\\0 \cdot I & 0 \cdot I\end{pmatrix}
> = \begin{pmatrix}
> 1 & 0 & 1 & 0\\
> 0 & 1 & 0 & 1\\
> 0 & 0 & 0 & 0\\
> 0 & 0 & 0 & 0
> \end{pmatrix}
> ```
> です。例えば$\ket{11}$（第4列）は$\ket{01}$に移り、Xだけが0になっていますね。

例1を見ると、確率行列どうしのテンソル積は確率行列になっています。実はこれは**いつでも成り立ちます**。練習問題で確かめてみましょう。

## 練習問題[2]
(1) $X \otimes I$を行列で表し、$(X \otimes I)\ket{01}$を計算せよ。（$X$はNOT操作、$I$は単位行列）
(2) 2×2の確率行列$M, N$のテンソル積$M \otimes N$は、確率行列であることを示せ。

> ヒント
> (2)
> ```math
> M = \begin{pmatrix}a&b\\c&d\end{pmatrix}　　　
> N = \begin{pmatrix}p&q\\r&s\end{pmatrix}
> ```
> とおき、$M \otimes N$を成分で書いてみましょう。確率行列の条件は「全ての要素が非負」「各列の和が1」でした。

<details><summary>解答</summary>

(1)

```math
X \otimes I
= \begin{pmatrix}0 \cdot I & 1 \cdot I\\1 \cdot I & 0 \cdot I\end{pmatrix}
= \begin{pmatrix}
0 & 0 & 1 & 0\\
0 & 0 & 0 & 1\\
1 & 0 & 0 & 0\\
0 & 1 & 0 & 0
\end{pmatrix}　　\cdots\text{(答)}
```

```math
(X \otimes I)\ket{01}
= \begin{pmatrix}
0 & 0 & 1 & 0\\
0 & 0 & 0 & 1\\
1 & 0 & 0 & 0\\
0 & 1 & 0 & 0
\end{pmatrix}
\begin{pmatrix}0\\1\\0\\0\end{pmatrix}
= \begin{pmatrix}0\\0\\0\\1\end{pmatrix}
= \ket{11}　　\cdots\text{(答)}
```

（検算：$(X\ket{0}) \otimes (I\ket{1}) = \ket{1} \otimes \ket{1} = \ket{11}$で一致。XだけがNOTされています。）

(2)

><方針>
>$M \otimes N$の
>1. 全ての要素が非負
>2. 各列の和が1
>
>を示す

$M, N$は確率行列なので

```math
a, b, c, d, p, q, r, s \ge 0　　
a + c = 1　　b + d = 1　　p + r = 1　　q + s = 1　　\cdots\text{①}
```

である。$M \otimes N$を計算すると

```math
M \otimes N
= \begin{pmatrix}aN & bN\\cN & dN\end{pmatrix}
= \begin{pmatrix}
ap & aq & bp & bq\\
ar & as & br & bs\\
cp & cq & dp & dq\\
cr & cs & dr & ds
\end{pmatrix}
```

1について、各要素は非負の数どうしの積なので、すべて非負である。

2について、各列の和を計算すると

```math
\begin{aligned}
\text{第1列：}&\ ap + ar + cp + cr = (a+c)(p+r) = 1 \cdot 1 = 1 \\
\text{第2列：}&\ aq + as + cq + cs = (a+c)(q+s) = 1 \cdot 1 = 1 \\
\text{第3列：}&\ bp + br + dp + dr = (b+d)(p+r) = 1 \cdot 1 = 1 \\
\text{第4列：}&\ bq + bs + dq + ds = (b+d)(q+s) = 1 \cdot 1 = 1
\end{aligned}
\quad (\because \text{①})
```

よって、$M \otimes N$は確率行列である。$\square$

</details>

<details><summary>解説</summary>

(2)のポイントは、各列の和が「$M$の列の和」×「$N$の列の和」に**因数分解できる**ことです。これは2×2に限らず、どんなサイズでも同じように成り立ちます。一般には、$M \otimes N$の$(b,d)$列の和は

```math
\sum_{a}\sum_{c} \alpha_{ab}\beta_{cd} = \left(\sum_{a}\alpha_{ab}\right)\left(\sum_{c}\beta_{cd}\right) = 1 \cdot 1 = 1
```

となります。3つ以上のテンソル積でも同様です。

直感的には、「それぞれの系に許される操作（確率行列）を独立に行ったら、全体としても許される操作になる」という当たり前のことを確かめた、ということですね。

</details>

# まとめ

- 複数の系をまとめた系の状態のセットは、それぞれの状態のセットの**直積集合**（成分は辞書順に並べる。Qiskitでは**右端が0番目**）
- 片方を知っても、もう片方の確率が変わらないとき**独立**、独立でないとき**相関**がある
- 独立な状態は**テンソル積**$\ket{\phi} \otimes \ket{\psi}$で書ける（**積状態**）。テンソル積は「成分の全組み合わせの掛け算」で、**双線形**
- 一部の系だけ測定すると、**周辺確率**で結果が出て、残りの系は**条件付き確率**の状態になる
- 独立な操作は行列のテンソル積$M \otimes N$で表される。**状態でも操作でも、テンソル積は独立を表す**

# 最後に

今回は、複数の系の古典情報を学びました。単一系の「状態 → 測定 → 操作」が、直積集合とテンソル積を使ってそのまま拡張できることが分かったと思います。

次回は、これを**量子**に拡張します。1-1から1-2に進んだときと同じように、「確率ベクトル → 量子状態ベクトル」「確率行列 → ユニタリ行列」と置き換えていくと、今回学んだテンソル積がそのまま活躍します。そして、今回の「相関」の量子版として、量子情報ならではの不思議な性質も登場します。

古典との対応関係を意識しながら、引き続き一緒に学んでいきましょう。

**次回はこちら**
[【超初心者向け】最高の教材「IBM Quantum Learning」で始める量子情報 #1-4 複数系の量子情報](https://qiita.com/yutaki0702/items/229538f148db53a32bda)
