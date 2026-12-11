---
title: '【超初心者向け】最高の教材「IBM Quantum Learning」で始める量子情報 #1-4 複数系の量子情報'
tags:
  - 初心者
  - 量子コンピュータ
  - IBM
  - QISKIT
  - 量子情報
private: false
updated_at: '2026-12-10T16:50:32+09:00'
id: 229538f148db53a32bda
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
　　　└── [#1-3 複数系の古典情報](https://qiita.com/yutaki0702/items/edf20c8fc975cc220a99)

# 複数系の量子情報を始める前に

前回は、コインやビットを**複数並べた系**について、古典情報の立場から学びました。今回はそれを**量子**に拡張します。

1-1（単一系の古典）から1-2（単一系の量子）に進んだときのことを思い出してください。あのときは

- 確率ベクトル　→　量子状態ベクトル
- 確率行列　→　ユニタリ行列

と置き換えるだけで、話の骨組みはほとんどそのままでした。今回もまったく同じです。前回の内容（直積集合・テンソル積・一部の系の測定）を、量子の言葉に置き換えていきます。

だからこそ、今回も大切なのは

　**古典情報との対応関係を常に意識しながら学習を進めていく**

ことです。

ただし、置き換えるだけでは済まない部分も出てきます。それが量子情報の主役の一つ、**もつれ（エンタングルメント）** です。古典の「相関」とどこが同じでどこが違うのか、意識しながら読んでみてください。

# 前回の復習

まずは、今回の材料になる内容を振り返っておきましょう。

:::note
復習：**複数系の古典状態**
- 系$\mathsf{X}$（状態のセット$\Sigma$）と系$\mathsf{Y}$（状態のセット$\Gamma$）をまとめた系$(\mathsf{X},\mathsf{Y})$の状態のセットは**直積集合**$\Sigma \times \Gamma$
- ビット2つなら$\lbrace 00, 01, 10, 11 \rbrace$で、ベクトルの成分はこの順（辞書順）に並べる
- 独立な状態は**テンソル積**$\ket{\phi} \otimes \ket{\psi}$で書ける（**積状態**）
- 積状態で書けない状態は**相関**がある　例：$\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$
:::

:::note
復習：**一部の系を測定するときの手順（古典）**
1. 双線形性を使い、**測定する系の状態ごとにまとめる**
2. カッコ内の成分の**和**が、その**測定結果の確率**
3. カッコ内をその確率で**割った**ものが、**測定後の残りの系の状態**
:::

:::note
復習：**単一系の量子情報**
- 量子状態ベクトル：各要素は**複素数**、**ユークリッドノルムが1**（絶対値の二乗の和が1）
- 標準基底測定で$a$が出る確率は$|\bra{a}\ket{\psi}|^2$（**ボルンの規則**）
- 量子状態への操作は**ユニタリ行列**（$U^{\dagger}U = I$）
:::

:::note warn
前回の記事と同じく、2つの系$(\mathsf{X}, \mathsf{Y})$を考えるときは、**左が$\mathsf{X}$、右が$\mathsf{Y}$** です。$\ket{01}$なら「$\mathsf{X}$が0、$\mathsf{Y}$が1」です。
:::

# 複数系の量子状態　``📍重要！``

## 量子状態ベクトルの形

複数の系も、まとめて「ひとつの大きな系」とみなせるのでした。古典ではこう考えることで、複数系の状態を「直積集合の要素に確率を割り当てたベクトル」として表しました。

量子でも同じです。複数系の量子状態は、

- 成分を**直積集合の要素**（ビット2つなら$00, 01, 10, 11$）に対応させた
- **各要素が複素数**で、**ユークリッドノルムが1**の

ベクトルで表します。単一系の量子状態ベクトルの条件はそのままで、成分の「名前」が直積集合の要素になっただけですね。

:::note
用語：**複数系の量子状態ベクトル**
系$(\mathsf{X}, \mathsf{Y})$の量子状態ベクトルは
```math
\ket{\psi} = \sum_{(a,b) \in \Sigma \times \Gamma} \alpha_{ab}\ket{ab}　　　\sum_{(a,b) \in \Sigma \times \Gamma} |\alpha_{ab}|^2 = 1
```
を満たすベクトル（$\alpha_{ab}$は複素数）。
:::

量子ビット2つ$(\mathsf{X}, \mathsf{Y})$で、具体例を見てみましょう。教材では、次の3つが例として挙げられています。

```math
\frac{1}{\sqrt{2}}\ket{00} - \frac{1}{\sqrt{6}}\ket{01} + \frac{i}{\sqrt{6}}\ket{10} + \frac{1}{\sqrt{6}}\ket{11}　　　
\frac{3}{5}\ket{00} - \frac{4}{5}\ket{11}　　　
\ket{01}
```

> ### 例１
> ```math
> \frac{1}{\sqrt{2}}\ket{00} - \frac{1}{\sqrt{6}}\ket{01} + \frac{i}{\sqrt{6}}\ket{10} + \frac{1}{\sqrt{6}}\ket{11}
> ```
> <details open><summary>理由</summary>
>
> ```math
> \left|\frac{1}{\sqrt{2}}\right|^2 + \left|-\frac{1}{\sqrt{6}}\right|^2 + \left|\frac{i}{\sqrt{6}}\right|^2 + \left|\frac{1}{\sqrt{6}}\right|^2
> = \frac{1}{2} + \frac{1}{6} + \frac{1}{6} + \frac{1}{6} = 1
> ```
> よって、各要素が複素数で絶対値の二乗の和が1なので、量子状態ベクトルである。
> </details>
>
> ### 例２
> ```math
> \frac{3}{5}\ket{00} - \frac{4}{5}\ket{11}
> ```
> <details><summary>理由</summary>
>
> ```math
> \left|\frac{3}{5}\right|^2 + \left|-\frac{4}{5}\right|^2 = \frac{9}{25} + \frac{16}{25} = 1
> ```
> よって量子状態ベクトルである。
> </details>
>
> ### 例３
> ```math
> \ket{01}
> ```
> <details><summary>理由</summary>
>
> $\ket{01}$の係数だけが1で、他は0なので、絶対値の二乗の和は$1^2 = 1$。よって量子状態ベクトルである。
> これは「$\mathsf{X}$が0、$\mathsf{Y}$が1」と確定している状態ですね。
> </details>

### いろいろな書き方

複数系の量子状態には、いくつかの書き方があります。例１を色々な書き方で書いてみましょう。

```math
\begin{aligned}
&\frac{1}{\sqrt{2}}\ket{0}\ket{0} - \frac{1}{\sqrt{6}}\ket{0}\ket{1} + \frac{i}{\sqrt{6}}\ket{1}\ket{0} + \frac{1}{\sqrt{6}}\ket{1}\ket{1} &&(\ket{ab} = \ket{a}\ket{b}\ \text{を使う}) \\
&\frac{1}{\sqrt{2}}\ket{0}\otimes\ket{0} - \frac{1}{\sqrt{6}}\ket{0}\otimes\ket{1} + \frac{i}{\sqrt{6}}\ket{1}\otimes\ket{0} + \frac{1}{\sqrt{6}}\ket{1}\otimes\ket{1} &&(\otimes\ \text{を明示する}) \\
&\frac{1}{\sqrt{2}}\ket{0}_{\mathsf{X}}\ket{0}_{\mathsf{Y}} - \frac{1}{\sqrt{6}}\ket{0}_{\mathsf{X}}\ket{1}_{\mathsf{Y}} + \frac{i}{\sqrt{6}}\ket{1}_{\mathsf{X}}\ket{0}_{\mathsf{Y}} + \frac{1}{\sqrt{6}}\ket{1}_{\mathsf{X}}\ket{1}_{\mathsf{Y}} &&(\text{どの系かを添字で示す})
\end{aligned}
```

もちろん、列ベクトルで書いてもOKです（成分は$00, 01, 10, 11$の順）。

```math
\begin{pmatrix}
\frac{1}{\sqrt{2}}\\
-\frac{1}{\sqrt{6}}\\
\frac{i}{\sqrt{6}}\\
\frac{1}{\sqrt{6}}
\end{pmatrix}
```

書き方が違っても、**表しているベクトルはすべて同じ**です。場面に応じて見やすいものを選べばよい、くらいに考えておきましょう。3つ目の添字を付ける書き方は、あとで「3つ以上の系の一部を測定する」ときに役立ちます。

## テンソル積と積状態　``📍重要！``

前回、確率ベクトルのテンソル積は**独立**を表すことを学びました。量子でも同じことが言えます。

:::note
用語：**積状態**
系$\mathsf{X}$の量子状態ベクトル$\ket{\phi}$と、系$\mathsf{Y}$の量子状態ベクトル$\ket{\psi}$に対して、テンソル積
```math
\ket{\phi} \otimes \ket{\psi}　\left(= \ket{\phi}\ket{\psi} = \ket{\phi \otimes \psi}\right)
```
は$(\mathsf{X}, \mathsf{Y})$の量子状態ベクトルになる。この形の状態を**積状態**という。
:::

直感的には、「$\mathsf{X}$は$\ket{\phi}$、$\mathsf{Y}$は$\ket{\psi}$という状態にあって、**お互いに何の関係もない**」という意味です。前回の「コインとサイコロを別々に投げる」のと同じイメージですね。

テンソル積の計算方法は前回と同じ「成分の全組み合わせの掛け算」です。小さい例で確かめてみましょう。

> ### 例　$\ket{+} \otimes \ket{0}$
> ```math
> \begin{aligned}
> \ket{+} \otimes \ket{0}
> &= \begin{pmatrix}\frac{1}{\sqrt{2}}\\\frac{1}{\sqrt{2}}\end{pmatrix} \otimes \begin{pmatrix}1\\0\end{pmatrix}
> = \begin{pmatrix}\frac{1}{\sqrt{2}} \cdot 1\\\frac{1}{\sqrt{2}} \cdot 0\\\frac{1}{\sqrt{2}} \cdot 1\\\frac{1}{\sqrt{2}} \cdot 0\end{pmatrix}
> = \begin{pmatrix}\frac{1}{\sqrt{2}}\\0\\\frac{1}{\sqrt{2}}\\0\end{pmatrix} \\
> &= \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{10}
> \end{aligned}
> ```
> 絶対値の二乗の和は$\frac{1}{2} + \frac{1}{2} = 1$なので、ちゃんと量子状態ベクトルになっています。

### テンソル積が量子状態ベクトルになる理由

上の例では、たまたまノルムが1になったのでしょうか？実は、量子状態ベクトル同士のテンソル積は**必ず**量子状態ベクトルになります。その理由は、ユークリッドノルムがテンソル積について**掛け算になる**（乗法的である）からです。

:::note
性質：**ノルムの乗法性**
```math
\bigl\| \ket{\phi} \otimes \ket{\psi} \bigr\| = \bigl\| \ket{\phi} \bigr\| \, \bigl\| \ket{\psi} \bigr\|
```
:::

<details><summary>証明</summary>

$\ket{\phi} \otimes \ket{\psi}$の$ab$成分は、$\ket{\phi}$の$a$成分と$\ket{\psi}$の$b$成分の積$\bra{a}\ket{\phi}\bra{b}\ket{\psi}$なので

```math
\begin{aligned}
\bigl\| \ket{\phi} \otimes \ket{\psi} \bigr\|
&= \sqrt{\sum_{(a,b) \in \Sigma \times \Gamma} \bigl|\bra{ab}\ket{\phi \otimes \psi}\bigr|^2} \\
&= \sqrt{\sum_{a \in \Sigma}\sum_{b \in \Gamma} \bigl|\bra{a}\ket{\phi}\bra{b}\ket{\psi}\bigr|^2} \\
&= \sqrt{\left(\sum_{a \in \Sigma} \bigl|\bra{a}\ket{\phi}\bigr|^2\right)\left(\sum_{b \in \Gamma} \bigl|\bra{b}\ket{\psi}\bigr|^2\right)} 　(\because |zw|^2 = |z|^2|w|^2) \\
&= \bigl\| \ket{\phi} \bigr\| \, \bigl\| \ket{\psi} \bigr\|
\end{aligned}
```
$\square$

</details>

$\ket{\phi}$も$\ket{\psi}$も量子状態ベクトルなのでノルムは1です。よって

```math
\bigl\| \ket{\phi} \otimes \ket{\psi} \bigr\| = 1 \times 1 = 1
```

となり、テンソル積も量子状態ベクトルであることがわかります。

3つ以上の系でも同じです。$\ket{\psi_0}, \ldots, \ket{\psi_{n-1}}$がそれぞれ系$\mathsf{X}_0, \ldots, \mathsf{X}_{n-1}$の量子状態ベクトルなら

```math
\bigl\| \ket{\psi_{n-1}} \otimes \cdots \otimes \ket{\psi_0} \bigr\| = \bigl\| \ket{\psi_{n-1}} \bigr\| \cdots \bigl\| \ket{\psi_0} \bigr\| = 1^n = 1
```

なので、$\ket{\psi_{n-1}} \otimes \cdots \otimes \ket{\psi_0}$は$(\mathsf{X}_{n-1}, \ldots, \mathsf{X}_0)$の積状態を表す量子状態ベクトルです。

> 古典では「確率ベクトル同士のテンソル積は確率ベクトル」（成分の**和**が$1 \times 1 = 1$）でした。量子では「量子状態ベクトル同士のテンソル積は量子状態ベクトル」（ノルムが$1 \times 1 = 1$）。ここでもきれいに対応していますね。

## もつれ（エンタングルメント）　``📍重要！``

では、複数系の量子状態は**すべて**積状態で書けるのでしょうか？

答えはNOです。次の状態を考えてみましょう。

```math
\frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11}　　\cdots(1)
```

前回、古典で「相関のある状態」として$\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$を扱いました。(1)はその係数を$\frac{1}{2}$から$\frac{1}{\sqrt{2}}$に変えたものです。そして、前回と**まったく同じ議論**で、(1)が積状態ではないことが示せます。

<details open><summary>証明</summary>

><方針>
>積状態だと仮定して、矛盾を導く（背理法）。

(1)が積状態だと仮定すると、ある量子状態ベクトル$\ket{\phi}, \ket{\psi}$を使って

```math
\ket{\phi} \otimes \ket{\psi} = \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11}
```

と書けるはずです。両辺の$01$成分を比べると、右辺には$\ket{01}$がないので

```math
\bra{0}\ket{\phi}\bra{1}\ket{\psi} = \bra{01}\ket{\phi \otimes \psi} = 0
```

よって、$\bra{0}\ket{\phi} = 0$または$\bra{1}\ket{\psi} = 0$（あるいは両方）です。

一方で、$00$成分と$11$成分を比べると

```math
\bra{0}\ket{\phi}\bra{0}\ket{\psi} = \bra{00}\ket{\phi \otimes \psi} = \frac{1}{\sqrt{2}}　　　
\bra{1}\ket{\phi}\bra{1}\ket{\psi} = \bra{11}\ket{\phi \otimes \psi} = \frac{1}{\sqrt{2}}
```

で、どちらも0ではありません。1つ目から$\bra{0}\ket{\phi} \neq 0$、2つ目から$\bra{1}\ket{\psi} \neq 0$となり、先ほどの結果と矛盾します。

したがって、(1)は積状態ではありません。$\square$

</details>

このように、2つの系の間に相関がある量子状態のことを、**もつれている**（エンタングルしている）と言います。

:::note
用語：**もつれ（エンタングルメント）**
積状態で書けない量子状態ベクトルは、系の間に相関を持つ。このとき、系は**もつれている**という。
:::

証明を見返すとわかるように、$\frac{1}{\sqrt{2}}$という値そのものは大事ではありません。大事なのは「$00$成分と$11$成分が0でなく、$01$成分が0」ということだけです。なので、例えば

```math
\frac{3}{5}\ket{00} + \frac{4}{5}\ket{11}
```

も、同じ議論でもつれていることがわかります。

:::note warn
**注！**
もつれは量子情報の最も特徴的な性質の一つで、教材でも後のレッスンで詳しく扱われます。
実は、ノイズを含む状態（**密度行列**という道具で表す状態。コース3で扱います）まで考えると、もつれの話は「相関がある＝もつれ」ほど単純ではなくなります。ですが、今扱っている量子状態ベクトルの範囲では、**積状態でなければもつれている**と考えて大丈夫です。
:::

逆に、一見ごちゃごちゃしていても積状態であるものもあります。

> ### 例　積状態の例
> ```math
> \frac{1}{2}\ket{00} + \frac{i}{2}\ket{01} - \frac{1}{2}\ket{10} - \frac{i}{2}\ket{11}
> = \left(\frac{1}{\sqrt{2}}\ket{0} - \frac{1}{\sqrt{2}}\ket{1}\right) \otimes \left(\frac{1}{\sqrt{2}}\ket{0} + \frac{i}{\sqrt{2}}\ket{1}\right)
> ```
> <details><summary>確認</summary>
>
> 右辺を双線形性で展開すると
> ```math
> \begin{aligned}
> &\frac{1}{\sqrt{2}} \cdot \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}} \cdot \frac{i}{\sqrt{2}}\ket{01} - \frac{1}{\sqrt{2}} \cdot \frac{1}{\sqrt{2}}\ket{10} - \frac{1}{\sqrt{2}} \cdot \frac{i}{\sqrt{2}}\ket{11} \\
> &= \frac{1}{2}\ket{00} + \frac{i}{2}\ket{01} - \frac{1}{2}\ket{10} - \frac{i}{2}\ket{11}
> \end{aligned}
> ```
> となり、左辺と一致する。
> </details>
>
> したがって、この状態はもつれていません。

:::note info
古典と量子で整理してみましょう。
||古典|量子|
|:-:|:-:|:-:|
|**独立な状態**|確率ベクトルのテンソル積|量子状態ベクトルのテンソル積（積状態）|
|**独立でない状態**|相関がある|相関がある＝**もつれている**|
|**例**|$\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$|$\frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11}$|

見た目はとても似ていますが、量子の方は「もつれ」という特別な名前が付いています。古典の相関との本質的な違いは、後のレッスン（量子テレポーテーションなど）で少しずつ見えてきます。
:::

## ベル状態

ここからは、複数の量子ビットの代表的な状態を見ていきます。まずは**ベル状態**です。物理学者ジョン・ベルにちなんで名付けられた、次の4つの2量子ビット状態です。

:::note
用語：**ベル状態**
```math
\begin{aligned}
\ket{\phi^+} &= \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11} \\
\ket{\phi^-} &= \frac{1}{\sqrt{2}}\ket{00} - \frac{1}{\sqrt{2}}\ket{11} \\
\ket{\psi^+} &= \frac{1}{\sqrt{2}}\ket{01} + \frac{1}{\sqrt{2}}\ket{10} \\
\ket{\psi^-} &= \frac{1}{\sqrt{2}}\ket{01} - \frac{1}{\sqrt{2}}\ket{10}
\end{aligned}
```
:::

$\ket{\phi^+}$は、先ほどもつれを証明した(1)そのものですね。他の3つも、同じ議論（0になっている成分と0でない成分を比べる）で積状態でないことが示せます。つまり、**4つのベル状態はすべてもつれた状態**です。

> 覚え方としては、$\phi$（ファイ）は「$\mathsf{X}$と$\mathsf{Y}$が**同じ**値（$00$と$11$）」、$\psi$（プサイ）は「$\mathsf{X}$と$\mathsf{Y}$が**違う**値（$01$と$10$）」、$\pm$は真ん中の符号、と整理するとわかりやすいです。

### ベル基底

4つのベル状態をまとめた集合

```math
\lbrace \ket{\phi^+}, \ket{\phi^-}, \ket{\psi^+}, \ket{\psi^-} \rbrace
```

は**ベル基底**と呼ばれます。名前の通り「基底」なので、2量子ビットのどんな状態（もっと言えば、4成分のどんな複素ベクトル）も、ベル状態の線形結合で書けます。例えば

```math
\ket{00} = \frac{1}{\sqrt{2}}\ket{\phi^+} + \frac{1}{\sqrt{2}}\ket{\phi^-}
```

です。

<details><summary>確認</summary>

```math
\begin{aligned}
\frac{1}{\sqrt{2}}\ket{\phi^+} + \frac{1}{\sqrt{2}}\ket{\phi^-}
&= \frac{1}{\sqrt{2}}\left(\frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11}\right) + \frac{1}{\sqrt{2}}\left(\frac{1}{\sqrt{2}}\ket{00} - \frac{1}{\sqrt{2}}\ket{11}\right) \\
&= \frac{1}{2}\ket{00} + \frac{1}{2}\ket{11} + \frac{1}{2}\ket{00} - \frac{1}{2}\ket{11} \\
&= \ket{00}
\end{aligned}
```

同じように計算すると、残りの標準基底も
```math
\ket{01} = \frac{1}{\sqrt{2}}\ket{\psi^+} + \frac{1}{\sqrt{2}}\ket{\psi^-}　　
\ket{10} = \frac{1}{\sqrt{2}}\ket{\psi^+} - \frac{1}{\sqrt{2}}\ket{\psi^-}　　
\ket{11} = \frac{1}{\sqrt{2}}\ket{\phi^+} - \frac{1}{\sqrt{2}}\ket{\phi^-}
```
と書けることがわかります。

</details>

$\ket{00}$はもつれていない状態ですが、もつれた状態2つの組み合わせで書けてしまうのは面白いですね。

## GHZ状態とW状態

次は、3量子ビットの面白い状態を2つ紹介します。

:::note
用語：**GHZ状態**
```math
\frac{1}{\sqrt{2}}\ket{000} + \frac{1}{\sqrt{2}}\ket{111}
```
（この状態の性質を最初に研究したグリーンバーガー、ホーン、ツァイリンガーの頭文字から）
:::

:::note
用語：**W状態**
```math
\frac{1}{\sqrt{3}}\ket{001} + \frac{1}{\sqrt{3}}\ket{010} + \frac{1}{\sqrt{3}}\ket{100}
```
:::

どちらも絶対値の二乗の和を計算すると$\frac{1}{2} + \frac{1}{2} = 1$、$\frac{1}{3} + \frac{1}{3} + \frac{1}{3} = 1$で、量子状態ベクトルになっています。

GHZ状態は「3つとも0」か「3つとも1」、W状態は「どれか1つだけが1」という状態です。そしてどちらも、**3つの量子ビットの状態のテンソル積では書けない**（積状態ではない）状態です。この2つの違いは、後で「一部の系の測定」をするときに見えてきます。

## その他の例

ここまでは量子ビットばかりでしたが、状態のセットが$\lbrace 0, 1 \rbrace$以外の系でも、もちろん同じように考えられます。

> ### 例１　トランプのマークを状態に持つ系
> $\mathsf{X}$は量子ビット、$\mathsf{Y}$と$\mathsf{Z}$は状態のセットが$\lbrace \clubsuit, \diamondsuit, \heartsuit, \spadesuit \rbrace$の系とします。このとき
> ```math
> \frac{1}{2}\ket{0}\ket{\heartsuit}\ket{\heartsuit} + \frac{1}{2}\ket{1}\ket{\spadesuit}\ket{\heartsuit} - \frac{1}{\sqrt{2}}\ket{0}\ket{\heartsuit}\ket{\diamondsuit}
> ```
> は$(\mathsf{X}, \mathsf{Y}, \mathsf{Z})$の量子状態です（$\frac{1}{4} + \frac{1}{4} + \frac{1}{2} = 1$）。

1-1で「状態の名前は付ける人の勝手」という話をしましたね。複数系でも、ケットの中身が数字でもマークでも、やることは同じです。

> ### 例２　0, 1, 2を状態に持つ系
> $\mathsf{X}$, $\mathsf{Y}$, $\mathsf{Z}$の状態のセットがすべて$\lbrace 0, 1, 2 \rbrace$のとき
> ```math
> \frac{\ket{012} - \ket{021} + \ket{120} - \ket{102} + \ket{201} - \ket{210}}{\sqrt{6}}
> ```
> は$(\mathsf{X}, \mathsf{Y}, \mathsf{Z})$の量子状態です（6項それぞれ$\frac{1}{6}$なので、和は1）。

:::note info
用語：**トリット / クトリット / クディット**
- 状態のセットが$\lbrace 0, 1, 2 \rbrace$の系を**トリット**、それが量子状態をとれるとき**クトリット**（qutrit）という
- 一般に、状態のセットが$\lbrace 0, 1, \ldots, d-1 \rbrace$の系を**クディット**（qudit）という

ビット（bit）と量子ビット（qubit）の関係を、3つや$d$個に広げたものですね。
:::

## 練習問題[1]

次の量子ビット2つ$(\mathsf{X}, \mathsf{Y})$の状態が、積状態かもつれた状態かを答えよ。積状態の場合は、1量子ビットの状態のテンソル積の形で表せ。

```math
1.　\frac{1}{2}\ket{00} - \frac{1}{2}\ket{01} + \frac{1}{2}\ket{10} - \frac{1}{2}\ket{11}　　　
2.　\frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{01}　　　
3.　\frac{1}{\sqrt{2}}\ket{01} - \frac{1}{\sqrt{2}}\ket{10}
```

> ヒント
> 積状態っぽいものは、$\mathsf{X}$の状態（左側）でくくってみましょう。もつれを示すには、本文の証明のように「0になっている成分」と「0でない成分」に注目します。

<details><summary>解答</summary>

1. 積状態：$\ket{+} \otimes \ket{-}$
2. 積状態：$\ket{0} \otimes \ket{+}$
3. もつれた状態（ベル状態$\ket{\psi^-}$）

</details>

<details><summary>解説</summary>

1
$\mathsf{X}$の状態でくくると
```math
\begin{aligned}
&\frac{1}{2}\ket{00} - \frac{1}{2}\ket{01} + \frac{1}{2}\ket{10} - \frac{1}{2}\ket{11} \\
&= \ket{0} \otimes \left(\frac{1}{2}\ket{0} - \frac{1}{2}\ket{1}\right) + \ket{1} \otimes \left(\frac{1}{2}\ket{0} - \frac{1}{2}\ket{1}\right) \\
&= \left(\ket{0} + \ket{1}\right) \otimes \frac{1}{2}\left(\ket{0} - \ket{1}\right) \\
&= \frac{1}{\sqrt{2}}\left(\ket{0} + \ket{1}\right) \otimes \frac{1}{\sqrt{2}}\left(\ket{0} - \ket{1}\right) 　(\because \tfrac{1}{2} = \tfrac{1}{\sqrt{2}} \cdot \tfrac{1}{\sqrt{2}}) \\
&= \ket{+} \otimes \ket{-}　　\cdots\text{(答)}
\end{aligned}
```

2
```math
\begin{aligned}
\frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{01}
&= \ket{0} \otimes \left(\frac{1}{\sqrt{2}}\ket{0} + \frac{1}{\sqrt{2}}\ket{1}\right) \\
&= \ket{0} \otimes \ket{+}　　\cdots\text{(答)}
\end{aligned}
```
「$\mathsf{X}$は0に確定、$\mathsf{Y}$は$\ket{+}$」で、お互いに関係がない状態ですね。

3
積状態$\ket{\phi} \otimes \ket{\psi}$だと仮定すると、$00$成分が0なので
```math
\bra{0}\ket{\phi}\bra{0}\ket{\psi} = 0
```
より、$\bra{0}\ket{\phi} = 0$または$\bra{0}\ket{\psi} = 0$。
一方、$01$成分と$10$成分は
```math
\bra{0}\ket{\phi}\bra{1}\ket{\psi} = \frac{1}{\sqrt{2}} \neq 0　　　
\bra{1}\ket{\phi}\bra{0}\ket{\psi} = -\frac{1}{\sqrt{2}} \neq 0
```
なので、1つ目から$\bra{0}\ket{\phi} \neq 0$、2つ目から$\bra{0}\ket{\psi} \neq 0$となり矛盾。
よって積状態ではなく、もつれた状態である。$\square$

</details>

---

# 測定

## すべての系を測定する場合

1-2では、単一系の量子状態$\ket{\psi}$を標準基底測定すると、状態$a$が確率$|\bra{a}\ket{\psi}|^2$で得られることを学びました。

複数系を「ひとつの大きな系」とみなせば、**すべての系を測定する**場合はこれとまったく同じです。系$(\mathsf{X}_{n-1}, \ldots, \mathsf{X}_0)$が量子状態$\ket{\psi}$にあるとき、すべての系を測定すると、結果$(a_{n-1}, \ldots, a_0)$が

```math
P\bigl(\text{outcome} = (a_{n-1}, \ldots, a_0)\bigr) = \bigl|\bra{a_{n-1} \cdots a_0}\ket{\psi}\bigr|^2
```

の確率で得られます。

> ### 例
> $\mathsf{X}$は量子ビット、$\mathsf{Y}$は状態のセットが$\lbrace \clubsuit, \diamondsuit, \heartsuit, \spadesuit \rbrace$の系で、$(\mathsf{X}, \mathsf{Y})$が
> ```math
> \frac{3}{5}\ket{0}\ket{\heartsuit} - \frac{4i}{5}\ket{1}\ket{\spadesuit}
> ```
> にあるとします。両方を測定すると
> ```math
> P\bigl(\text{outcome} = (0, \heartsuit)\bigr) = \left|\frac{3}{5}\right|^2 = \frac{9}{25}　　　
> P\bigl(\text{outcome} = (1, \spadesuit)\bigr) = \left|-\frac{4i}{5}\right|^2 = \frac{16}{25}
> ```
> ```mermaid
> graph TB
> Start(["3/5|0>|♡> - 4i/5|1>|♠>"])-->|9/25| A["|0>|♡>"]
> Start(["3/5|0>|♡> - 4i/5|1>|♠>"])-->|16/25| B["|1>|♠>"]
> ```
> $\frac{9}{25} + \frac{16}{25} = 1$で、確率の和もちゃんと1になっています。

## 一部の系だけを測定する場合　``📍重要！``

前回の古典と同じく、本題は**一部の系だけを測定する**場合です。2つの系$(\mathsf{X}, \mathsf{Y})$で、$\mathsf{X}$だけを測定することを考えましょう。

量子状態ベクトルを

```math
\ket{\psi} = \sum_{(a,b) \in \Sigma \times \Gamma} \alpha_{ab}\ket{ab}
```

とします。

### Xの結果が出る確率

もし$\mathsf{Y}$も一緒に測っていたら、結果$(a, b)$が出る確率は$|\alpha_{ab}|^2$です。$\mathsf{X}$だけを測ったときに$a$が出る確率は、古典と同じく「$\mathsf{Y}$がどんな値でもいいので**足し合わせたもの**」になるはずです。

```math
P(\mathsf{X} = a) = \sum_{b \in \Gamma} |\alpha_{ab}|^2
```

:::note info
これは前回の「周辺確率」と同じ考え方です。もし「$\mathsf{Y}$を測るかどうか」で$\mathsf{X}$の結果の確率が変わってしまうと、遠く離れた$\mathsf{Y}$を操作するだけで手元の$\mathsf{X}$に情報を送れてしまい、**光より速い通信**ができてしまいます。量子でもそんなことは起きない、ということですね。
:::

### 測定後の状態

$\mathsf{X}$の結果が$a$だったとき、$\mathsf{X}$の状態は単一系のときと同じく$\ket{a}$になります。では、測っていない$\mathsf{Y}$の状態はどうなるでしょうか？

ここでも前回と同じく、**測定する系の状態ごとにまとめる**ところから始めます。

```math
\ket{\psi} = \sum_{a \in \Sigma} \ket{a} \otimes \ket{\phi_a}　　　
\ket{\phi_a} = \sum_{b \in \Gamma} \alpha_{ab}\ket{b}
```

このとき、

- $\mathsf{X}$の結果が$a$になる確率：
```math
P(\mathsf{X} = a) = \sum_{b \in \Gamma} |\alpha_{ab}|^2 = \bigl\| \ket{\phi_a} \bigr\|^2
```
- 結果が$a$だったときの、$(\mathsf{X}, \mathsf{Y})$全体の状態：
```math
\ket{a} \otimes \frac{\ket{\phi_a}}{\bigl\| \ket{\phi_a} \bigr\|}
```

となります。

式だけ見ると難しそうですが、言っていることは単純です。$\ket{a} \otimes \ket{\phi_a}$は、$\ket{\psi}$のうち「$\mathsf{X}$が$a$である」ことと矛盾しない部分です。測定で$a$が出たら、その部分だけが残ります（状態が「**収縮**」する）。ただしそのままではノルムが1にならないので、**ノルムで割って1に調整（正規化）** します。

古典の手順と並べてみましょう。

:::note
**一部の系を測定するときの手順（古典と量子）**
||古典|量子|
|:-:|:-:|:-:|
|**手順1**|測定する系の状態ごとにまとめる|測定する系の状態ごとにまとめる|
|**手順2（確率）**|カッコ内の成分の**和**|カッコ内のベクトルの**ノルムの二乗**|
|**手順3（測定後）**|カッコ内を成分の**和で割る**|カッコ内を**ノルムで割る**|
:::

「和」が「ノルムの二乗（絶対値の二乗の和）」に、「和で割る」が「ノルムで割る」に変わっただけですね。1-1→1-2で「要素の和が1」が「絶対値の二乗の和が1」に変わったのとまったく同じ対応です。

それでは、具体例で計算してみましょう。

> ### 例１　Xを測定する
> 量子ビット2つ$(\mathsf{X}, \mathsf{Y})$が、この節の最初に出てきた
> ```math
> \ket{\psi} = \frac{1}{\sqrt{2}}\ket{00} - \frac{1}{\sqrt{6}}\ket{01} + \frac{i}{\sqrt{6}}\ket{10} + \frac{1}{\sqrt{6}}\ket{11}
> ```
> にあるとし、$\mathsf{X}$だけを測定します。
>
> **Step1** $\mathsf{X}$の状態ごとにまとめる
> ```math
> \ket{\psi} = \ket{0} \otimes \left(\frac{1}{\sqrt{2}}\ket{0} - \frac{1}{\sqrt{6}}\ket{1}\right) + \ket{1} \otimes \left(\frac{i}{\sqrt{6}}\ket{0} + \frac{1}{\sqrt{6}}\ket{1}\right)
> ```
>
> **Step2** カッコ内のノルムの二乗から、確率を求める
> ```math
> \begin{aligned}
> P(\mathsf{X} = 0) &= \left\|\frac{1}{\sqrt{2}}\ket{0} - \frac{1}{\sqrt{6}}\ket{1}\right\|^2 = \frac{1}{2} + \frac{1}{6} = \frac{2}{3} \\
> P(\mathsf{X} = 1) &= \left\|\frac{i}{\sqrt{6}}\ket{0} + \frac{1}{\sqrt{6}}\ket{1}\right\|^2 = \frac{1}{6} + \frac{1}{6} = \frac{1}{3}
> \end{aligned}
> ```
>
> **Step3** カッコ内をノルムで割って、測定後の状態を求める
> ```math
> \begin{aligned}
> \text{X=0のとき：}&\ \ket{0} \otimes \frac{\frac{1}{\sqrt{2}}\ket{0} - \frac{1}{\sqrt{6}}\ket{1}}{\sqrt{\frac{2}{3}}} = \ket{0} \otimes \left(\frac{\sqrt{3}}{2}\ket{0} - \frac{1}{2}\ket{1}\right) \\
> \text{X=1のとき：}&\ \ket{1} \otimes \frac{\frac{i}{\sqrt{6}}\ket{0} + \frac{1}{\sqrt{6}}\ket{1}}{\sqrt{\frac{1}{3}}} = \ket{1} \otimes \left(\frac{i}{\sqrt{2}}\ket{0} + \frac{1}{\sqrt{2}}\ket{1}\right)
> \end{aligned}
> ```
> <details><summary>割り算の計算</summary>
>
> ```math
> \begin{aligned}
> &\frac{1}{\sqrt{2}} \div \sqrt{\frac{2}{3}} = \frac{1}{\sqrt{2}} \cdot \frac{\sqrt{3}}{\sqrt{2}} = \frac{\sqrt{3}}{2}　　
> \frac{1}{\sqrt{6}} \div \sqrt{\frac{2}{3}} = \frac{1}{\sqrt{6}} \cdot \frac{\sqrt{3}}{\sqrt{2}} = \frac{\sqrt{3}}{\sqrt{12}} = \frac{1}{2} \\
> &\frac{1}{\sqrt{6}} \div \sqrt{\frac{1}{3}} = \frac{\sqrt{3}}{\sqrt{6}} = \frac{1}{\sqrt{2}}
> \end{aligned}
> ```
> 測定後の$\mathsf{Y}$の状態のノルムの二乗は、$\frac{3}{4} + \frac{1}{4} = 1$、$\frac{1}{2} + \frac{1}{2} = 1$で、どちらも1になっています。
> </details>
>
> ```mermaid
> graph TB
> Start(["|ψ>"])-->|"2/3 (X=0)"| A["|0>⊗(√3/2|0> - 1/2|1>)"]
> Start(["|ψ>"])-->|"1/3 (X=1)"| B["|1>⊗(i/√2|0> + 1/√2|1>)"]
> ```

$\mathsf{Y}$を測定する場合も、左右を入れ替えて同じように計算できます。

> ### 例２　Yを測定する
> 同じ$\ket{\psi}$で、今度は$\mathsf{Y}$だけを測定します。
>
> **Step1** $\mathsf{Y}$の状態（右側）ごとにまとめる
> ```math
> \ket{\psi} = \left(\frac{1}{\sqrt{2}}\ket{0} + \frac{i}{\sqrt{6}}\ket{1}\right) \otimes \ket{0} + \left(-\frac{1}{\sqrt{6}}\ket{0} + \frac{1}{\sqrt{6}}\ket{1}\right) \otimes \ket{1}
> ```
>
> **Step2** 確率
> ```math
> \begin{aligned}
> P(\mathsf{Y} = 0) &= \left\|\frac{1}{\sqrt{2}}\ket{0} + \frac{i}{\sqrt{6}}\ket{1}\right\|^2 = \frac{1}{2} + \frac{1}{6} = \frac{2}{3} \\
> P(\mathsf{Y} = 1) &= \left\|-\frac{1}{\sqrt{6}}\ket{0} + \frac{1}{\sqrt{6}}\ket{1}\right\|^2 = \frac{1}{6} + \frac{1}{6} = \frac{1}{3}
> \end{aligned}
> ```
>
> **Step3** 測定後の状態
> ```math
> \begin{aligned}
> \text{Y=0のとき：}&\ \frac{\frac{1}{\sqrt{2}}\ket{0} + \frac{i}{\sqrt{6}}\ket{1}}{\sqrt{\frac{2}{3}}} \otimes \ket{0} = \left(\frac{\sqrt{3}}{2}\ket{0} + \frac{i}{2}\ket{1}\right) \otimes \ket{0} \\
> \text{Y=1のとき：}&\ \frac{-\frac{1}{\sqrt{6}}\ket{0} + \frac{1}{\sqrt{6}}\ket{1}}{\frac{1}{\sqrt{3}}} \otimes \ket{1} = \left(-\frac{1}{\sqrt{2}}\ket{0} + \frac{1}{\sqrt{2}}\ket{1}\right) \otimes \ket{1}
> \end{aligned}
> ```
>
> ```mermaid
> graph TB
> Start(["|ψ>"])-->|"2/3 (Y=0)"| A["(√3/2|0> + i/2|1>)⊗|0>"]
> Start(["|ψ>"])-->|"1/3 (Y=1)"| B["(-1/√2|0> + 1/√2|1>)⊗|1>"]
> ```

もう一つ、もつれた状態$\ket{\phi^+}$でも試してみましょう（教材にはない例ですが、前回との対応がよくわかります）。

> ### 例３　ベル状態$\ket{\phi^+}$のXを測定する
> ```math
> \ket{\phi^+} = \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11} = \ket{0} \otimes \left(\frac{1}{\sqrt{2}}\ket{0}\right) + \ket{1} \otimes \left(\frac{1}{\sqrt{2}}\ket{1}\right)
> ```
> より、$P(\mathsf{X}=0) = P(\mathsf{X}=1) = \frac{1}{2}$で、測定後の状態は
> ```mermaid
> graph TB
> Start(["1/√2|00> + 1/√2|11>"])-->|"1/2 (X=0)"| A["|0>⊗|0>"]
> Start(["1/√2|00> + 1/√2|11>"])-->|"1/2 (X=1)"| B["|1>⊗|1>"]
> ```
> となります。$\mathsf{Y}$を測っていないのに、$\mathsf{Y}$の状態まで確定してしまいました。前回の古典の例$\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$とまったく同じ結果ですね。

## 縮約された量子状態についての注意

前回の古典では、$(\mathsf{X}, \mathsf{Y})$の確率状態$\sum p_{ab}\ket{ab}$から、$\mathsf{X}$だけの状態（**縮約**された状態、周辺確率の状態）を

```math
\sum_{a \in \Sigma}\left(\sum_{b \in \Gamma} p_{ab}\right)\ket{a}
```

と、$\mathsf{Y}$について足し合わせるだけで作ることができました。

では量子状態でも、同じように$\mathsf{Y}$について足し合わせた

```math
\sum_{(a,b) \in \Sigma \times \Gamma} \alpha_{ab}\ket{a}
```

を「$\mathsf{X}$だけの状態」と考えてよいでしょうか？

実は**これはうまくいきません**。一般に、これは量子状態ベクトルにすらなりません。

> ### 例
> 上の例１の$\ket{\psi}$で計算してみると
> ```math
> \left(\frac{1}{\sqrt{2}} - \frac{1}{\sqrt{6}}\right)\ket{0} + \left(\frac{i}{\sqrt{6}} + \frac{1}{\sqrt{6}}\right)\ket{1}
> ```
> で、ノルムの二乗は
> ```math
> \left(\frac{1}{\sqrt{2}} - \frac{1}{\sqrt{6}}\right)^2 + \left|\frac{1+i}{\sqrt{6}}\right|^2
> = \left(\frac{1}{2} - \frac{2}{\sqrt{12}} + \frac{1}{6}\right) + \frac{2}{6}
> = 1 - \frac{1}{\sqrt{3}} \neq 1
> ```
> となり、量子状態ベクトルではありません。

:::note warn
**注！**
このように、今学んでいる「量子状態ベクトル」による記述では、複数系のうち**一部の系だけの状態**をうまく表すことができません。これは今の記述の限界です。
これを解決するのが**密度行列**という道具で、コース3「量子情報の一般的な定式化」で扱われます。今は「量子では、古典のように単純に足し合わせて一部の系の状態を作ることはできない」とだけ知っておけば大丈夫です。
:::

## 3つ以上の系の一部を測定する場合

3つ以上の系の一部を測定する場合も、「**測定する系**」と「**測定しない系**」の2つのグループに分ければ、2つの系の場合に帰着できます。

ただし、測定する系と測定しない系が**交互に並んでいる**と、まとめるのが少し大変です。そこで役立つのが、先ほど紹介した「ケットに添字を付ける」書き方です。教材の例で見てみましょう。

5つの系$(\mathsf{X}_4, \mathsf{X}_3, \mathsf{X}_2, \mathsf{X}_1, \mathsf{X}_0)$があり、状態のセットはすべて$\lbrace \clubsuit, \diamondsuit, \heartsuit, \spadesuit \rbrace$とします。状態は次の通りです。

```math
\begin{aligned}
&\sqrt{\frac{1}{7}}\ket{\heartsuit}\ket{\clubsuit}\ket{\diamondsuit}\ket{\spadesuit}\ket{\spadesuit}
+ \sqrt{\frac{2}{7}}\ket{\diamondsuit}\ket{\clubsuit}\ket{\diamondsuit}\ket{\spadesuit}\ket{\clubsuit}
+ \sqrt{\frac{1}{7}}\ket{\spadesuit}\ket{\spadesuit}\ket{\clubsuit}\ket{\diamondsuit}\ket{\clubsuit} \\
&- i\sqrt{\frac{2}{7}}\ket{\heartsuit}\ket{\clubsuit}\ket{\diamondsuit}\ket{\heartsuit}\ket{\heartsuit}
- \sqrt{\frac{1}{7}}\ket{\spadesuit}\ket{\heartsuit}\ket{\clubsuit}\ket{\spadesuit}\ket{\clubsuit}
\end{aligned}
```

（絶対値の二乗の和は$\frac{1}{7} + \frac{2}{7} + \frac{1}{7} + \frac{2}{7} + \frac{1}{7} = 1$です。）

ここで、**左から1番目と3番目**、つまり$\mathsf{X}_4$と$\mathsf{X}_2$だけを測定します。

**Step0** どの系のケットかを添字で書く

```math
\begin{aligned}
&\sqrt{\frac{1}{7}}\ket{\heartsuit}_4\ket{\clubsuit}_3\ket{\diamondsuit}_2\ket{\spadesuit}_1\ket{\spadesuit}_0
+ \sqrt{\frac{2}{7}}\ket{\diamondsuit}_4\ket{\clubsuit}_3\ket{\diamondsuit}_2\ket{\spadesuit}_1\ket{\clubsuit}_0
+ \sqrt{\frac{1}{7}}\ket{\spadesuit}_4\ket{\spadesuit}_3\ket{\clubsuit}_2\ket{\diamondsuit}_1\ket{\clubsuit}_0 \\
&- i\sqrt{\frac{2}{7}}\ket{\heartsuit}_4\ket{\clubsuit}_3\ket{\diamondsuit}_2\ket{\heartsuit}_1\ket{\heartsuit}_0
- \sqrt{\frac{1}{7}}\ket{\spadesuit}_4\ket{\heartsuit}_3\ket{\clubsuit}_2\ket{\spadesuit}_1\ket{\clubsuit}_0
\end{aligned}
```

中身は何も変わっていません。どのケットがどの系のものかを書き添えただけです。

**Step1** 測定する系（4と2）を前に集めて、まとめる

```math
\begin{aligned}
&\ket{\heartsuit}_4\ket{\diamondsuit}_2\left(\sqrt{\frac{1}{7}}\ket{\clubsuit}_3\ket{\spadesuit}_1\ket{\spadesuit}_0 - i\sqrt{\frac{2}{7}}\ket{\clubsuit}_3\ket{\heartsuit}_1\ket{\heartsuit}_0\right) \\
&+ \ket{\diamondsuit}_4\ket{\diamondsuit}_2\left(\sqrt{\frac{2}{7}}\ket{\clubsuit}_3\ket{\spadesuit}_1\ket{\clubsuit}_0\right) \\
&+ \ket{\spadesuit}_4\ket{\clubsuit}_2\left(\sqrt{\frac{1}{7}}\ket{\spadesuit}_3\ket{\diamondsuit}_1\ket{\clubsuit}_0 - \sqrt{\frac{1}{7}}\ket{\heartsuit}_3\ket{\spadesuit}_1\ket{\clubsuit}_0\right)
\end{aligned}
```

:::note warn
**注！　テンソル積は交換できない**
ケットの順番を入れ替えましたが、これは「テンソル積は順番を入れ替えてもよい」という意味では**ありません**。一般に$\ket{\phi} \otimes \ket{\pi} \neq \ket{\pi} \otimes \ket{\phi}$です。例えば
```math
\ket{0} \otimes \ket{1} = \ket{01} \neq \ket{10} = \ket{1} \otimes \ket{0}
```
ですね。
ここでは、計算しやすいように系の並び順を$(\mathsf{X}_4, \mathsf{X}_3, \mathsf{X}_2, \mathsf{X}_1, \mathsf{X}_0)$から$(\mathsf{X}_4, \mathsf{X}_2, \mathsf{X}_3, \mathsf{X}_1, \mathsf{X}_0)$に**並べ替えて考えることにした**だけです。添字があるので、どのケットがどの系かを見失わず、後で元の順番に戻すこともできます。
:::

**Step2** 確率を求める（0でないものだけ）

```math
\begin{aligned}
P\bigl((\mathsf{X}_4, \mathsf{X}_2) = (\heartsuit, \diamondsuit)\bigr) &= \frac{1}{7} + \frac{2}{7} = \frac{3}{7} \\
P\bigl((\mathsf{X}_4, \mathsf{X}_2) = (\diamondsuit, \diamondsuit)\bigr) &= \frac{2}{7} \\
P\bigl((\mathsf{X}_4, \mathsf{X}_2) = (\spadesuit, \clubsuit)\bigr) &= \frac{1}{7} + \frac{1}{7} = \frac{2}{7}
\end{aligned}
```

$\frac{3}{7} + \frac{2}{7} + \frac{2}{7} = 1$で、ちゃんと確率になっています。

**Step3** 測定後の状態を求める

例えば結果が$(\heartsuit, \diamondsuit)$だったとき、カッコ内を$\sqrt{\frac{3}{7}}$で割って、元の並び順に戻すと

```math
\sqrt{\frac{1}{3}}\ket{\heartsuit}_4\ket{\clubsuit}_3\ket{\diamondsuit}_2\ket{\spadesuit}_1\ket{\spadesuit}_0
- i\sqrt{\frac{2}{3}}\ket{\heartsuit}_4\ket{\clubsuit}_3\ket{\diamondsuit}_2\ket{\heartsuit}_1\ket{\heartsuit}_0
```

となります（$\sqrt{\frac{1}{7}} \div \sqrt{\frac{3}{7}} = \sqrt{\frac{1}{3}}$、$\sqrt{\frac{2}{7}} \div \sqrt{\frac{3}{7}} = \sqrt{\frac{2}{3}}$）。他の結果についても同じように計算できます。

## GHZ状態とW状態の部分測定

最後に、先ほど「後で見る」と言ったGHZ状態とW状態の、**最初の（左端の）量子ビット**だけを測定してみましょう。

> ### 例１　GHZ状態
> ```math
> \frac{1}{\sqrt{2}}\ket{000} + \frac{1}{\sqrt{2}}\ket{111} = \ket{0}\left(\frac{1}{\sqrt{2}}\ket{00}\right) + \ket{1}\left(\frac{1}{\sqrt{2}}\ket{11}\right)
> ```
> ```mermaid
> graph TB
> Start(["1/√2|000> + 1/√2|111>"])-->|1/2| A["|000>"]
> Start(["1/√2|000> + 1/√2|111>"])-->|1/2| B["|111>"]
> ```
> 1つ測っただけで、残りの2つも確定してしまいます。

> ### 例２　W状態
> ```math
> \frac{1}{\sqrt{3}}\ket{001} + \frac{1}{\sqrt{3}}\ket{010} + \frac{1}{\sqrt{3}}\ket{100}
> = \ket{0}\left(\frac{1}{\sqrt{3}}\ket{01} + \frac{1}{\sqrt{3}}\ket{10}\right) + \ket{1}\left(\frac{1}{\sqrt{3}}\ket{00}\right)
> ```
> 結果が0になる確率は
> ```math
> \left\|\frac{1}{\sqrt{3}}\ket{01} + \frac{1}{\sqrt{3}}\ket{10}\right\|^2 = \frac{1}{3} + \frac{1}{3} = \frac{2}{3}
> ```
> で、このとき状態は
> ```math
> \ket{0} \otimes \frac{\frac{1}{\sqrt{3}}\ket{01} + \frac{1}{\sqrt{3}}\ket{10}}{\sqrt{\frac{2}{3}}}
> = \ket{0}\left(\frac{1}{\sqrt{2}}\ket{01} + \frac{1}{\sqrt{2}}\ket{10}\right)
> = \ket{0}\ket{\psi^+}
> ```
> 結果が1になる確率は$\frac{1}{3}$で、このとき状態は$\ket{100}$です。
> ```mermaid
> graph TB
> Start(["W状態"])-->|2/3| A["|0>|ψ+>"]
> Start(["W状態"])-->|1/3| B["|100>"]
> ```

GHZ状態では、1つ測ると残りの2つは$\ket{00}$か$\ket{11}$という**もつれていない**状態になりました。一方W状態では、結果が0なら残りの2つは**ベル状態$\ket{\psi^+}$というもつれた状態のまま**残ります。どちらも「3量子ビットのもつれた状態」ですが、性質はかなり違うことがわかりますね。

また、W状態は量子ビットをどう並べ替えても変わらない（対称な）状態なので、2番目や3番目の量子ビットを測っても同じような結果になります。

:::note warn
**注！　Qiskitの並び順**
前回学んだように、Qiskitでは**右端が0番目（qubit 0）** です。教材の「最初の（左端の）量子ビット」は、3量子ビットのQiskitでは**qubit 2**にあたります。Qiskitで「qubit 0を測定する」と書くと、**右端**の量子ビットを測定することになるので注意しましょう。
:::

---

# 操作（ユニタリ演算）

## 複数系へのユニタリ演算

1-2では、量子状態への操作は**ユニタリ行列**で表されることを学びました。複数系でも、まとめて「ひとつの系」とみなせば同じです。

:::note
**複数系のユニタリ演算**
系$(\mathsf{X}, \mathsf{Y})$への操作は、行と列が$\Sigma \times \Gamma$の要素に対応するユニタリ行列で表される。
行と列の並び順は、量子状態ベクトルの成分の並び順（辞書順）と同じ。
:::

前回の古典で「行と列が$\Sigma \times \Gamma$の要素に対応する確率行列」を考えたのと同じですね。「確率行列」が「ユニタリ行列」に変わっただけです。

教材の例を見てみましょう。$\Sigma = \lbrace 1, 2, 3 \rbrace$、$\Gamma = \lbrace 0, 1 \rbrace$とすると、$\Sigma \times \Gamma$の要素の並び順は

```math
(1,0),\ (1,1),\ (2,0),\ (2,1),\ (3,0),\ (3,1)
```

です。このとき、次の$6 \times 6$行列$U$は$(\mathsf{X}, \mathsf{Y})$へのユニタリ演算の一例です。

```math
U =
\begin{pmatrix}
\frac{1}{2} & \frac{1}{2} & \frac{1}{2} & 0 & 0 & \frac{1}{2}\\
\frac{1}{2} & \frac{i}{2} & -\frac{1}{2} & 0 & 0 & -\frac{i}{2}\\
\frac{1}{2} & -\frac{1}{2} & \frac{1}{2} & 0 & 0 & -\frac{1}{2}\\
0 & 0 & 0 & \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0\\
\frac{1}{2} & -\frac{i}{2} & -\frac{1}{2} & 0 & 0 & \frac{i}{2}\\
0 & 0 & 0 & -\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0
\end{pmatrix}
```

この行列に特別な意味はなく、ただの例です。ユニタリであることは、$U^{\dagger}U = I$を計算するか、列（または行）が互いに直交して長さ1であることを確かめればわかります。

$U$を$\ket{1, 1}$に作用させると、$\ket{1,1}$は2番目の状態なので、$U$の**第2列**がそのまま答えになります。

```math
U\ket{1, 1} = \frac{1}{2}\ket{1, 0} + \frac{i}{2}\ket{1, 1} - \frac{1}{2}\ket{2, 0} - \frac{i}{2}\ket{3, 0}
```

（第2列は上から$\frac{1}{2}, \frac{i}{2}, -\frac{1}{2}, 0, -\frac{i}{2}, 0$で、それぞれ$(1,0), (1,1), (2,0), (2,1), (3,0), (3,1)$に対応します。）

:::note info
$U$をディラック記法（$\ket{b}\bra{a}$の和）で書くこともできますが、0でない成分が20個あるので20項になってしまいます。このように、**ディラック記法がいつも一番見やすいとは限らない**ので、行列とうまく使い分けましょう。
:::

### 可逆な操作

3つ以上の系でも同じです。実は前回、すでに3ビットの例を見ています。

```math
\sum_{k=0}^{7}\ket{(k+1) \bmod 8}\bra{k}
```

（ケットやブラの中の数字は3ビットの2進数表記）という「1を足して8で割った余りをとる」操作です。この行列は各列に1が1つだけある行列なので、**決定的な操作**（確率行列）であると同時に、**ユニタリ行列**でもあります。このように、決定的かつユニタリな操作を**可逆な操作**といいます。

この行列の共役転置は

```math
\sum_{k=0}^{7}\ket{k}\bra{(k+1) \bmod 8} = \sum_{k=0}^{7}\ket{(k-1) \bmod 8}\bra{k}
```

で、これは「1を引く」操作、つまり元の操作の**逆**になっています。ユニタリ行列$U$は$U^{\dagger}U = I$を満たすので、$U^{\dagger}$は$U$の逆行列です。共役転置が「元に戻す操作」になるのは、ユニタリ行列なら当然のことですね。

> 古典の確率行列の中には、ユニタリ行列でもあるものがある、というのは面白いポイントです。古典の世界で「元に戻せる」操作は、量子の世界でもそのまま使えるということですね。

## 独立な操作とテンソル積　``📍重要！``

前回、古典で「それぞれの系に別々の操作を独立に行う」と、全体の操作は確率行列の**テンソル積**$M \otimes N$になることを学びました。量子でもまったく同じです。

:::note
**独立なユニタリ演算**
系$\mathsf{X}_0, \ldots, \mathsf{X}_{n-1}$に、ユニタリ演算$U_0, \ldots, U_{n-1}$を独立に行うとき、$(\mathsf{X}_{n-1}, \ldots, \mathsf{X}_0)$全体への操作は
```math
U_{n-1} \otimes \cdots \otimes U_0
```
で表される。
:::

これが操作として許されるためには、$U_{n-1} \otimes \cdots \otimes U_0$が**ユニタリ行列**でなければなりません。実際、ユニタリ行列のテンソル積はユニタリ行列になります。

<details><summary>証明</summary>

次の2つの性質を使います。（どちらも、テンソル積と共役転置の定義に戻って成分を比べれば確かめられます。）

- 共役転置はテンソル積の各因子に分配できる：$(M_{n-1} \otimes \cdots \otimes M_0)^{\dagger} = M_{n-1}^{\dagger} \otimes \cdots \otimes M_0^{\dagger}$
- テンソル積と行列の積は入れ替えられる：$(A_{n-1} \otimes \cdots \otimes A_0)(B_{n-1} \otimes \cdots \otimes B_0) = (A_{n-1}B_{n-1}) \otimes \cdots \otimes (A_0B_0)$

これらを使うと

```math
\begin{aligned}
&(U_{n-1} \otimes \cdots \otimes U_0)^{\dagger}(U_{n-1} \otimes \cdots \otimes U_0) \\
&= (U_{n-1}^{\dagger} \otimes \cdots \otimes U_0^{\dagger})(U_{n-1} \otimes \cdots \otimes U_0) \\
&= (U_{n-1}^{\dagger}U_{n-1}) \otimes \cdots \otimes (U_0^{\dagger}U_0) \\
&= I_{n-1} \otimes \cdots \otimes I_0 　(\because U_k\text{はユニタリ}) \\
&= I
\end{aligned}
```

ここで$I_k$は系$\mathsf{X}_k$の状態の数と同じサイズの単位行列で、それらのテンソル積は$(\mathsf{X}_{n-1}, \ldots, \mathsf{X}_0)$全体の単位行列になります。
よって$U_{n-1} \otimes \cdots \otimes U_0$はユニタリ行列です。$\square$

</details>

### 一部の系だけに操作する

特によく出てくるのが、**一部の系だけに操作をして、残りの系には何もしない**場面です。

ここで大事なのは、「何もしない」は「**恒等操作$I$をする**」と同じだということです。したがって、$(\mathsf{X}, \mathsf{Y})$の$\mathsf{X}$だけにユニタリ演算$U$を行う操作は

```math
U \otimes I_{\mathsf{Y}}
```

で表されます（$I_{\mathsf{Y}}$は、$\mathsf{Y}$の状態の数と同じサイズの単位行列）。

> ### 例１　Xにアダマール演算、Yには何もしない
> ```math
> H \otimes I_{\mathsf{Y}} =
> \begin{pmatrix}\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}}\\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}}\end{pmatrix}
> \otimes
> \begin{pmatrix}1 & 0\\0 & 1\end{pmatrix}
> =
> \begin{pmatrix}
> \frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} & 0\\
> 0 & \frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}}\\
> \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} & 0\\
> 0 & \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}}
> \end{pmatrix}
> ```

> ### 例２　Yにアダマール演算、Xには何もしない
> ```math
> I_{\mathsf{X}} \otimes H =
> \begin{pmatrix}1 & 0\\0 & 1\end{pmatrix}
> \otimes
> \begin{pmatrix}\frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}}\\ \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}}\end{pmatrix}
> =
> \begin{pmatrix}
> \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}} & 0 & 0\\
> \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}} & 0 & 0\\
> 0 & 0 & \frac{1}{\sqrt{2}} & \frac{1}{\sqrt{2}}\\
> 0 & 0 & \frac{1}{\sqrt{2}} & -\frac{1}{\sqrt{2}}
> \end{pmatrix}
> ```

同じ「アダマール演算を1回」でも、どちらの系に行うかで行列が変わります。行列のテンソル積は「左の行列の各成分に、右の行列を丸ごと掛けて並べる」計算でしたね。

> 例１を$\ket{00}$に作用させると、第1列を取り出して
> ```math
> (H \otimes I)\ket{00} = \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{10} = \ket{+} \otimes \ket{0}
> ```
> となります。$\mathsf{X}$だけが$\ket{0} \to \ket{+}$と変わり、$\mathsf{Y}$は$\ket{0}$のまま。テンソル積の例で計算した$\ket{+} \otimes \ket{0}$がちゃんと出てきました。

:::note warn
**注！　Qiskitの並び順**
Qiskitでは**右端がqubit 0**なので、2量子ビットの回路で「qubit 0にHをかける」操作は、行列では$I \otimes H$（例２）になります。「qubit 1にHをかける」操作が$H \otimes I$（例１）です。教材の$(\mathsf{X}, \mathsf{Y})$と対応させるなら、$\mathsf{X}$がqubit 1、$\mathsf{Y}$がqubit 0です。
:::

ただし、状態に積状態でないもの（もつれた状態）があったように、**すべてのユニタリ演算がテンソル積で書けるわけではありません**。例えば、次に見るSWAP演算や制御NOT演算は、ユニタリ演算のテンソル積では書けません。

## SWAP演算

$\mathsf{X}$と$\mathsf{Y}$が同じ状態のセット$\Sigma$を持つとします。**SWAP演算**は、2つの系の**中身を入れ替える**操作です（系の位置はそのままで、$\mathsf{X}$は左、$\mathsf{Y}$は右にいます）。

:::note
用語：**SWAP演算**
すべての$a, b \in \Sigma$について
```math
\mathrm{SWAP}\ket{a}\ket{b} = \ket{b}\ket{a}
```
となる操作。ディラック記法では
```math
\mathrm{SWAP} = \sum_{c, d \in \Sigma}\ket{c}\bra{d} \otimes \ket{d}\bra{c}
```
:::

ディラック記法の式は一見わかりにくいですが、$\ket{a}\ket{b}$に作用させてみると確かめられます。

<details><summary>確認</summary>

```math
\begin{aligned}
\mathrm{SWAP}\ket{a}\ket{b}
&= \sum_{c, d \in \Sigma}\left(\ket{c}\bra{d}\ket{a}\right) \otimes \left(\ket{d}\bra{c}\ket{b}\right) \\
&= \sum_{c, d \in \Sigma}\bra{d}\ket{a}\bra{c}\ket{b}\ \ket{c} \otimes \ket{d}
\end{aligned}
```

$\bra{d}\ket{a}$は$d = a$のときだけ1、$\bra{c}\ket{b}$は$c = b$のときだけ1で、それ以外は0なので、残るのは$c = b, d = a$の項だけです。

```math
\mathrm{SWAP}\ket{a}\ket{b} = \ket{b} \otimes \ket{a}
```
$\square$

</details>

量子ビット2つの場合は、$\ket{00} \mapsto \ket{00}$、$\ket{01} \mapsto \ket{10}$、$\ket{10} \mapsto \ket{01}$、$\ket{11} \mapsto \ket{11}$なので、行列は

```math
\mathrm{SWAP} =
\begin{pmatrix}
1 & 0 & 0 & 0\\
0 & 0 & 1 & 0\\
0 & 1 & 0 & 0\\
0 & 0 & 0 & 1
\end{pmatrix}
```

です（第n列は「n番目の状態の移り先」）。各列に1が1つだけなので、これも古典の決定的な操作であり、同時にユニタリでもある可逆な操作ですね。

## 制御ユニタリ演算　``📍重要！``

最後に、**制御ユニタリ演算**を見ていきます。

$\mathsf{Q}$を量子ビット、$\mathsf{R}$を任意の系とします。$\mathsf{R}$へのユニタリ演算$U$に対して、

:::note
用語：**制御ユニタリ演算（制御-$U$演算）**
```math
CU = \ket{0}\bra{0} \otimes I_{\mathsf{R}} + \ket{1}\bra{1} \otimes U
```
:::

という$(\mathsf{Q}, \mathsf{R})$へのユニタリ演算を**制御-$U$演算**といいます。$\mathsf{Q}$を**制御ビット**、$\mathsf{R}$を**標的**と呼びます。

式の意味は、「$\mathsf{Q}$が$\ket{0}$なら$\mathsf{R}$には何もしない（$I$）、$\mathsf{Q}$が$\ket{1}$なら$\mathsf{R}$に$U$をする」です。前回の古典の制御NOTの説明「Xが1ならば、YにNOT操作をする。そうでなければ何もしない」と同じ形をしていますね。

> 行列で見ると、$\ket{0}\bra{0} = \begin{pmatrix}1&0\\0&0\end{pmatrix}$、$\ket{1}\bra{1} = \begin{pmatrix}0&0\\0&1\end{pmatrix}$なので
> ```math
> CU = \begin{pmatrix}I_{\mathsf{R}} & 0\\ 0 & U\end{pmatrix}
> ```
> という、左上に$I$、右下に$U$が入ったブロック対角行列になります。こう覚えておくと、具体的な行列がすぐ書けて便利です。

### 制御X（CNOT）

$\mathsf{R}$も量子ビットで、$U$をパウリ$X$（NOT）にすると

```math
CX = \ket{0}\bra{0} \otimes I + \ket{1}\bra{1} \otimes X =
\begin{pmatrix}
1 & 0 & 0 & 0\\
0 & 1 & 0 & 0\\
0 & 0 & 0 & 1\\
0 & 0 & 1 & 0
\end{pmatrix}
```

です。これは**前回の古典で見たCNOTの行列とまったく同じ**です。古典の決定的な操作であるCNOTは、ユニタリでもあるので、量子の操作としてもそのまま使えるわけですね。

### 制御Z

$U$をパウリ$Z$にすると

```math
CZ = \ket{0}\bra{0} \otimes I + \ket{1}\bra{1} \otimes Z =
\begin{pmatrix}
1 & 0 & 0 & 0\\
0 & 1 & 0 & 0\\
0 & 0 & 1 & 0\\
0 & 0 & 0 & -1
\end{pmatrix}
```

です。$\ket{11}$だけに$-1$が掛かる操作です。こちらは成分に$-1$があるので確率行列ではなく、**古典には対応する操作がない、量子ならではの操作**です。

### 制御SWAP（フレドキンゲート）

$\mathsf{R}$を量子ビット2つにして、$U$をSWAP演算にすると、$8 \times 8$の行列

```math
\mathrm{CSWAP} =
\begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 0 & 1 & 0 & 0 & 0 & 0\\
0 & 0 & 0 & 0 & 1 & 0 & 0 & 0\\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0\\
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0\\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1
\end{pmatrix}
```

が得られます。左上$4 \times 4$が$I$、右下$4 \times 4$がSWAPの行列になっていますね。これは**フレドキン演算**（**フレドキンゲート**）とも呼ばれ、標準基底には

```math
\mathrm{CSWAP}\ket{0bc} = \ket{0bc}　　　
\mathrm{CSWAP}\ket{1bc} = \ket{1cb}
```

と作用します。左端が1のときだけ、右の2つを入れ替えます。

### 制御制御NOT（トフォリゲート）

最後に、**制御が2つ**ある制御NOT、$CCX$です。**トフォリ演算**（**トフォリゲート**）と呼ばれます。

```math
CCX =
\begin{pmatrix}
1 & 0 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 1 & 0 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 1 & 0 & 0 & 0 & 0 & 0\\
0 & 0 & 0 & 1 & 0 & 0 & 0 & 0\\
0 & 0 & 0 & 0 & 1 & 0 & 0 & 0\\
0 & 0 & 0 & 0 & 0 & 1 & 0 & 0\\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1\\
0 & 0 & 0 & 0 & 0 & 0 & 1 & 0
\end{pmatrix}
```

ディラック記法では

```math
CCX = \bigl(\ket{00}\bra{00} + \ket{01}\bra{01} + \ket{10}\bra{10}\bigr) \otimes I + \ket{11}\bra{11} \otimes X
```

と書けます。「左2つが両方1のときだけ、右端にNOT」という操作ですね。$\ket{110} \leftrightarrow \ket{111}$だけが入れ替わるので、行列も最後の2行2列だけが入れ替わっています。

:::note warn
**注！　Qiskitでの制御演算の行列**
教材では**左側が制御ビット**です。一方Qiskitでは右端がqubit 0なので、例えば`cx(0, 1)`（qubit 0が制御、qubit 1が標的）の行列は
```math
\begin{pmatrix}
1 & 0 & 0 & 0\\
0 & 0 & 0 & 1\\
0 & 0 & 1 & 0\\
0 & 1 & 0 & 0
\end{pmatrix}
```
となり、上の$CX$とは**違う行列**になります（前回の「Yを制御ビット、Xを標的ビットにしたCNOT」と同じ行列です）。Qiskitの出力と教材の行列を見比べるときは、どちらが制御ビットかに注意しましょう。
:::

## 練習問題[2]

量子ビット2つ$(\mathsf{X}, \mathsf{Y})$が$\ket{00}$にあるとする。

(1) $\mathsf{X}$にアダマール演算を行い（$\mathsf{Y}$には何もしない）、続けて$\mathsf{X}$を制御ビット、$\mathsf{Y}$を標的とする$CX$を行う。操作後の状態$\ket{\Psi}$を求めよ。
(2) $\ket{\Psi}$の$\mathsf{X}$だけを測定する。それぞれの結果が出る確率と、測定後の状態を求めよ。

> ヒント
> (1) 全体の操作は$CX(H \otimes I)$です。行列の積の順番（右から先に作用）に注意しましょう。

<details><summary>解答</summary>

(1)
```math
\ket{\Psi} = \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11}　(= \ket{\phi^+})　　\cdots\text{(答)}
```
(2)
```math
P(\mathsf{X} = 0) = \frac{1}{2}\ \text{（測定後は}\ \ket{00}\text{）}　　
P(\mathsf{X} = 1) = \frac{1}{2}\ \text{（測定後は}\ \ket{11}\text{）}　　\cdots\text{(答)}
```

</details>

<details><summary>解説</summary>

(1)
まず$H \otimes I$を作用させます。本文の例で計算したように
```math
(H \otimes I)\ket{00} =
\begin{pmatrix}
\frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}} & 0\\
0 & \frac{1}{\sqrt{2}} & 0 & \frac{1}{\sqrt{2}}\\
\frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} & 0\\
0 & \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}}
\end{pmatrix}
\begin{pmatrix}1\\0\\0\\0\end{pmatrix}
= \begin{pmatrix}\frac{1}{\sqrt{2}}\\0\\\frac{1}{\sqrt{2}}\\0\end{pmatrix}
= \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{10}
```
次に$CX$を作用させます。
```math
CX\begin{pmatrix}\frac{1}{\sqrt{2}}\\0\\\frac{1}{\sqrt{2}}\\0\end{pmatrix}
=
\begin{pmatrix}
1 & 0 & 0 & 0\\
0 & 1 & 0 & 0\\
0 & 0 & 0 & 1\\
0 & 0 & 1 & 0
\end{pmatrix}
\begin{pmatrix}\frac{1}{\sqrt{2}}\\0\\\frac{1}{\sqrt{2}}\\0\end{pmatrix}
= \begin{pmatrix}\frac{1}{\sqrt{2}}\\0\\0\\\frac{1}{\sqrt{2}}\end{pmatrix}
= \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11}
```
$CX$は$\ket{00} \mapsto \ket{00}$、$\ket{10} \mapsto \ket{11}$と作用するので、線形性からも
```math
CX\left(\frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{10}\right) = \frac{1}{\sqrt{2}}\ket{00} + \frac{1}{\sqrt{2}}\ket{11}
```
とすぐにわかります。これはベル状態$\ket{\phi^+}$です。

(2)
$\mathsf{X}$の状態ごとにまとめると
```math
\ket{\Psi} = \ket{0} \otimes \left(\frac{1}{\sqrt{2}}\ket{0}\right) + \ket{1} \otimes \left(\frac{1}{\sqrt{2}}\ket{1}\right)
```
より
```math
P(\mathsf{X} = 0) = \left\|\frac{1}{\sqrt{2}}\ket{0}\right\|^2 = \frac{1}{2}　　　
P(\mathsf{X} = 1) = \left\|\frac{1}{\sqrt{2}}\ket{1}\right\|^2 = \frac{1}{2}
```
測定後の状態は、カッコ内をノルム$\frac{1}{\sqrt{2}}$で割って
```math
\text{X=0のとき：}\ \ket{0} \otimes \ket{0} = \ket{00}　　　
\text{X=1のとき：}\ \ket{1} \otimes \ket{1} = \ket{11}
```

**ポイント**
もつれていない$\ket{00}$から、**アダマール演算＋CX**という2つの操作だけで、もつれた状態$\ket{\phi^+}$が作れました。
前回の古典でも、「ランダムなビット」にCNOTをかけると相関のある状態$\frac{1}{2}\ket{00} + \frac{1}{2}\ket{11}$が作れましたね（$\left(\frac{1}{2}\ket{0} + \frac{1}{2}\ket{1}\right) \otimes \ket{0}$にCNOTを作用させてみてください）。量子では、その「ランダムなビット」の役割を$\ket{+}$（$H\ket{0}$）が担っているわけです。

</details>

# まとめ

- 複数系の量子状態は、成分が**直積集合の要素**に対応した、**ユークリッドノルム1**の複素ベクトルで表される
- 量子状態ベクトルのテンソル積は**積状態**（独立）を表し、積状態で書けない状態は**もつれている**。代表例は**ベル状態**、**GHZ状態**、**W状態**
- 一部の系を測定すると、「まとめたカッコ内の**ノルムの二乗**」の確率で結果が出て、残りの系は「カッコ内を**ノルムで割った**」状態になる。量子状態ベクトルでは、古典のように一部の系だけの状態（縮約状態）は作れない
- 独立な操作はユニタリ行列の**テンソル積**で表されるが、**SWAP**や**制御ユニタリ演算**（$CX$, $CZ$, フレドキン, トフォリ）のようにテンソル積で書けない操作もある

最後に、1-1から今回までの対応関係を表にまとめておきます。

||古典|量子|
|:-:|:-:|:-:|
|**状態**|確率ベクトル（和が1）|量子状態ベクトル（ノルムが1）|
|**独立な状態**|テンソル積|テンソル積（積状態）|
|**独立でない状態**|相関|もつれ|
|**一部の測定の確率**|成分の和|ノルムの二乗|
|**測定後の状態**|和で割る|ノルムで割る|
|**操作**|確率行列|ユニタリ行列|
|**独立な操作**|確率行列のテンソル積|ユニタリ行列のテンソル積|

# 最後に

今回は複数系の量子情報を学びました。前回の古典の内容を「確率ベクトル → 量子状態ベクトル」「確率行列 → ユニタリ行列」「和 → ノルムの二乗」と置き換えるだけで、ほとんどの話がそのまま成り立つことがわかったと思います。

一方で、古典の「相関」に対応する**もつれ**は、量子情報ならではの重要な性質です。今回は「積状態で書けない状態」という定義と、測定したときの振る舞いを見ただけですが、このもつれこそが量子コンピュータの力の源の一つになっています。

これで1-1から続いた「量子情報の基礎」の、状態・測定・操作という基本的な道具が揃いました。次回からは、いよいよこれらの道具を使って**量子アルゴリズム**の世界に入っていきます。古典のアルゴリズムと比べて何がすごいのか、ここでも古典との対応関係を意識しながら学んでいきましょう。

**次回はこちら**
(近日公開予定！フォローしてお待ちください)
