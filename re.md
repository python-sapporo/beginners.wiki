# 正規表現

[正規表現](https://ja.wikipedia.org/wiki/%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE)
(Regular Expression) は、文字列のパターンを表現するもので、テキスト処理をする上で強力な道具となります。

## re モジュール

Python で正規表現を使うには re モジュールをインポートする必要があります。

```python
import re
```
re モジュールの詳細は[ここ](https://docs.python.jp/3/library/re.html)にあります。

## バックスラッシュとraw文字列

正規表現ではバックスラッシュ(Windows の日本語環境では円記号 '￥')を多用します。通常の文字列でバックスラッシュはエスケープ文字に使われているため、通常の文字列で正規表現のバックスラッシュを表そうとするといちいち '\\' のように二重にバックスラッシュを指定しなければならない煩わしさがあります。

そのため、Python では正規表現を使う際には先頭に r の付いた raw文字列を使うことが推奨されています。raw 文字列ではバックスラッシュがエスケープとして解釈されず、そのままの文字として解釈されます。

```python
>>> print('\\')
\
>>> print(r'\\')
\\
>>> 
```

エスケープ文字を含まない正規表現パターンの指定では特に raw 文字列をお使う必要はありませんが、慣習的に正規表現であることを明示するために r をつけておくことが多いようです。

## 単純なパターンマッチ

reモジュールのsearch()関数は、文字列内を検索して、正規表現がどこにマッチするか調べます。

```python
re.search(パターン, 文字列)
```

例：

```python
pattern = r'python'
text = "This python application is 500 yen"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print('text に python が含まれています')
```

re.search() は正規表現パターンにマッチした情報を持つオブジェクトを返します。
パターンにマッチしなかった場合は None を返します。

オブジェクトから情報を取り出すメソッドには以下のものがあります。

| メソッド | 説明 |
|:--|:--|
| group() | 正規表現にマッチした文字列を返す |
| start() | マッチした文字列の開始位置のインデックスを返す |
| end() | マッチした文字列の終了位置のインデックスを返す |
| span() | マッチした文字列の位置インデックスを (開始, 終了) のタプルで返す。 |

例：

```python
pattern = r'python'
text = "This python application is 500 yen"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print(matchObj.group())
    print(matchObj.start())
    print(matchObj.end())
    print(matchObj.span())
```

## テキストの先頭と末尾のマッチング

正規表現の ^ はテキストの先頭にマッチします。

例：

```python
pattern = r'^This'
text = "This python application is 500 yen"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print('text の先頭に This が含まれています')
```

正規表現の $ はテキストの末尾にマッチします。

例：

```python
pattern = r'yen$'
text = "This python application is 500 yen"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print('text は yen で終わっています')
```

## 任意の１文字と繰り返し

. (ドット)は任意の１文字を表します。

直前のパターン指定を繰り返しを表しのに以下の３つのパターンがあります。

| 繰り返しパターン | 説明 |
|:--|:--|
| + | 直前のパターンが１回以上繰り返えされることを意味します |
| * | 直前のパターンが０回以上繰り返されることを意味します |
| ? | 直前のパターンが０回か１回かの繰り返しを意味します |

例：

```python
pattern = r'^This .+ yen$'
text = "This python application is 500 yen"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print('text は This で始まり、yen で終わっています')
```

中括弧で繰り返す回数を指定できます。
{m} は m 回繰り返す、(m, n} は m 回以上、n 回以下の繰り返しを意味します。

例：

```python
pattern = r'0{2}'
text = "This python application is 500 yen"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print('text には 0 が２つ連続したパターンがあります')
```


## 文字集合を含んだパターン

正規表現パターンに [] で囲った複数文字を指定すると、その中の１文字にマッチするかを調べます。

```python
pattern = r'[Pp]ython'
text = "This Python application is 500 yen"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print('text に python が含まれています')
```

[] には - を使って複数の文字の連続した範囲を指定できます。たとえば [A-F] は [ABCDEF] と同じ意味であり、
[0-5] は [012345] と同じ意味です。[a-zA-Z0-9]は任意の英数字を表します。


## パターンの選択

複数パターンの選択を行う際には (パターン１|パターン２) のように指定できます。

```python
pattern = r'(python|perl|ruby)'
text = "This python application is 500 yen"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print('text に python か perl か ruby が含まれています')
```

## グループ

前のパターンの選択にも出てみましたが、括弧で囲ったパターンはグループでまとめることができます。

```python
pattern = r'^(\d{4})/(\d{1,2})/(\d{1,2})'
text = "2017/10/21 python application terminate: status=1"
matchObj = re.search(pattern , text)
if matchObj is not None:
    print(matchObj.group(0))
    print(matchObj.group(1))
    print(matchObj.group(2))
    print(matchObj.group(3))
    print(matchObj.groups())
```

## 上記パターンで \d は任意の数字を表現します。

group() の引数を省略した場合または 0 を指定した場合は一致した全体、1以上を指定した場合は括弧で指定したグループにマッチしたものを個々に取り出せます。groups() はグループすべてにマッチしたものをタプルで返します。

例：

```python
pattern = r'^(\d{4})/(\d{1,2})/(\d{1,2})'
text = "2017/10/21 python application terminate: status=1"
matchObj = re.sub(pattern , text)
if matchObj is not None:
    print(matchObj.group(0))
    print(matchObj.group(1))
    print(matchObj.group(2))
    print(matchObj.groups())
```

このグループを使うと、表現形式の置換などに便利です。

```python
pattern = r'^(\d{4})/(\d{1,2})/(\d{1,2})'
text = "2017/10/21 python application terminate: status=1"
text2 = = re.sub(pattern , r'\1年\2月\3日', text)
print(text2)
```

sub() 関数は第３引数の文字列について第１引数のパターンにマッチした箇所を第２引数で置換します。
置換文字列中の \1, \2, \3 は group(1), group(2), grpoup(3) と同じ意味です。


## 複数箇所のマッチ

search()関数はマッチする箇所が複数ある場合でも、最初の箇所しか返しません。すべてマッチさせるには、findall() か finditer() を使います。

| 関数 | 説明 |
|:--|:--|
| findall(パターン, 文字列) | 正規表現にマッチする部分文字列を全て探しだし文字列のリストとして返します | 
| finditer(パターン, 文字列) | 正規表現にマッチする部分文字列を全て探しだし、イテレータとして返します |

例１：

```python
pattern = r'[a-zA-Z]+'
text = "This python application is 500 yen"
matchList = re.findall(pattern , text)
for matchStr in matchList:
    print(matchStr)
```

例２：

```python
pattern = r'[a-zA-Z]+'
text = "This python application is 500 yen"
matchIter = re.finditer(pattern , text)
for matchObj in matchIter:
    print(matchObj.group())
```

## パターンのコンパイル

同じパターンを何度も使う場合、パターンを事前にコンパイルしておくと高速になります。

```python
pattern = r'python'
cpattern = re.compile(pattern)
text = "This python application is 500 yen"
matchObj = cpattern.search(text)
if matchObj is not None:
    print('text に python が含まれています')
```

## 練習問題

```puyhon
text = 'I am python coder.'
```

この text 変数に格納された文字列を正規表現パターンを使った置換を使って 'I am python expert.' に置換して表示してください。
