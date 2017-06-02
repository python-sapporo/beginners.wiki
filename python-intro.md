# Python 使ってみよう

## Python　の起動

さっそくPythonで遊んでみましょう。

以下の各OSの python 起動方法にしたがって Python を対話モードで起動してください。

* [Windows の場合](python-exec-win.md)
* [macOS の場合](python-exec-macos.md)
* [Ubuntu の場合](python-exec-ubuntu.md)

## Hello, world

C言語の入門書、[『プログラミング言語Ｃ』](https://ja.wikipedia.org/wiki/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9EC)が登場以来、なぜかプログラミング言語入門の最初には ["Hello, world!"](https://ja.wikipedia.org/wiki/Hello_world)を画面に出すというのが慣例になっています。Python でこれをやってみましょう。

REPL から以下を入力して、リターンキーを押してください。

```python
>>> print('Hello, world!')
```

以下のように表示されます。

```
Hello, world!
```

この１文では Python の２つの文法を使っています。

* 画面に出力するのに print 関数を使っています。
* 関数の引数は括弧で囲んだ中に指定します。
* 関数の引数として「文字列」を指定しています。文字列は単一引用符（'）で囲んだ中に文字の並びを指定します。単一引用符の代わりに二重引用符（"）で囲むこともできます。

RE*P*L なので、print 関数を使わなくても文字列を入力するだけで
表示されます。ただし、REPL は評価した結果を表示するので、
値が文字列であることを表すために引用符で囲まれて表示されます。

```python
>>> 'Hello, world!'
'Hello, world!'
```

## 電卓代わりに使ってみよう

REPL では画面に表示するのにいちいち print する必要がないので、数式を入力するだけで計算結果が表示されます。これを利用して電卓代わりに使うことができます。

加算には + 記号を使います。

```python
>>> 2+5
7
```

減算には - 記号を使います。

```python
>>> 9-3
6
```

乗算には * 記号を使います。

```python
>>> 5*4
20
```

除算には / 記号を使います。加減乗算と違って整数の除算でも結果は実数(浮動小数点数)になります。

```python
>>> 10/3
3.3333333333333335
```

結果が整数になる除算には // を使います。

```python
>>> 10//3
3
```

ただし、この演算子はちょっと仕様が変わっています。
演算結果より大きくならいように値を丸めるので、結果が負の値の場合には意図しない結果となる可能性があるので注意してください。

```python
>>> -10/3
-3.3333333333333335
>>> -10//3
-4
```

剰余（除算の余り）を得るには % 記号を使います。

```python
>>> 10%3
1
```

べき乗には ** を使います。

```python
>>> 2**3
8
```

電卓には（使いにくいですが）演算結果を一時的に記憶する機能があります。
python でも「変数」を使って値を記憶しておくことができます。
変数とはデータを一時的に記憶する名前つきの入れ物のようなものです。
変数にデータを入れるには = 記号を使います。また、変数にデータを入れることを「代入」といいます。

以下は加算の結果を val という名前の変数に代入し、val の値とと乗算しています。

```python
>>> val = 2+5
>>> val
7
>>> val*3
21
```


### 演習問題

台形の面積を計算してみましょう。

上底が 3cm、下底が 5cm、高さが 4cm の台形の面積を REPL で計算してください。

![intro-image1](images/intro-image1.png)

ヒント：
* 数学でも演算に優先順位があるように(加減算よりも乗除算を優先するなど)、python にも演算子の優先順位があります。
* 乗除算よりも加減算を優先させたい場合には、先に説明した変数を使って加減算の結果を記憶しておくという方法が使えます。また、通常の計算式と同様に丸括弧で優先順位を変更できます。
* 台形の面積の計算式は以下です。

    (上底 + 下底) × 高さ ÷ 2


## 関数電卓の代わりに使ってみる

math モジュールで数学関数が使えるようになります。
math モジュールを使えるようにするのは、以下のように import 文を使います。

```python
>>> import math
```

""math."" と入力して TAB キーを２回押すと、math モジュールで使えるものの
一覧が出力されます。

```python
>>> math.
math.acos(       math.erf(        math.inf         math.pi
math.acosh(      math.erfc(       math.isclose(    math.pow(
math.asin(       math.exp(        math.isfinite(   math.radians(
math.asinh(      math.expm1(      math.isinf(      math.sin(
math.atan(       math.fabs(       math.isnan(      math.sinh(
math.atan2(      math.factorial(  math.ldexp(      math.sqrt(
math.atanh(      math.floor(      math.lgamma(     math.tan(
math.ceil(       math.fmod(       math.log(        math.tanh(
math.copysign(   math.frexp(      math.log10(      math.tau
math.cos(        math.fsum(       math.log1p(      math.trunc(
math.cosh(       math.gamma(      math.log2(       
math.degrees(    math.gcd(        math.modf(       
math.e           math.hypot(      math.nan
```

たとえば円周率は math.pi を使えます。
直径 10cm の円の円周の長さを求めるには次のようにします。

```python
>>> 10 * math.pi
31.41592653589793
```

2の平方根を求めるには以下のようにmath.sqrt()関数を使います。

```python
>>> math.sqrt(2)
1.4142135623730951
```

### 演習問題

以下の直角三角形の斜辺の長さを求めてください。

![intro-image2](images/intro-image2.png)

ヒント：
* [ピタゴラスの定理](https://ja.wikipedia.org/wiki/%E3%83%94%E3%82%BF%E3%82%B4%E3%83%A9%E3%82%B9%E3%81%AE%E5%AE%9A%E7%90%86)を使います。
* べき乗には ** 演算子を使います
* 平方根の計算には math.sqrt() 関数を使います。

## プログラマ電卓の代わりに使う

プログラマがよく使う10進数 と 16, 8, 2進数との変換も容易にできます。

10進数→16進数

```python
>>> hex(145)
'0x91'
```

10進数→8進数

```python
>>> oct(145)
'0o221'
```

10進数→2進数

```python
>>> bin(145)
'0b10010001'
```

16進数→10進数

```python
>>> 0x91
145
```

8進数→10進数

```python
>>> 0o221
145
```

2進数→10進数

```python
>>> 0b10010001
145
```

