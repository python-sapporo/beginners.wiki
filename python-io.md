# 入出力

本節では、Python の入出力について説明します。

## input と print

Python にはキーボードと画面を利用した基本的な入出力として input() と print() の組み込み関数を持っています。

input() 関数の引数には、入力時に画面に表示するプロンプトの文字列を指定します。
input() の返却値は入力された文字列です。

```python
>>> ivalue = input('Input value: ')
Input value: 123
>>> print(ivalue)
'123'
```

## ファイル操作

プログラムには何らかの入出力が不可欠です。ここでは入力元、出力先としてファイルを操作する方法を説明します。

### ファイルのオープン

Python からファイルを読み込む前に、現在のディレクトリ直下に todo.txt というファイルを作成しましょう。

内容は以下のようにします。

```
Write the book
Try new python libraries
```

Python でファイルを開くには open() 関数を使います。 第1引数にファイルのパスを指定します。

```python
>>> f = open('todo.txt', encoding='utf-8')
>>> f
<_io.TextIOWrapper name='todo.txt' mode='r' encoding='utf-8'>
```

open() 関数は、ファイルオブジェクトを返します。 ファイルオブジェクトは実際のファイルに対応するオブジェクトです。

encoding 引数にはファイルの文字コード(この場合は utf-8)を指定します。

### ファイルの読み込み

ファイルの内容を読み込むには、ファイルオブジェクトの read() メソッドを呼び出します。

```python
>>> todo_str = f.read()
>>> print(todo_str)
Write the book
Try new python libraries
```

read() メソッドは、ファイルの内容の文字列（str）を返します。

### ファイルのクローズ

ファイルを使った後は閉じる必要があります。クローズにより、ファイルを開くために使われていたシステム資源を解放します。

ファイルを閉じるには、ファイルオブジェクトの close() メソッドを呼び出します。

```python
>>> f.close()
```

### with 文

ファイルを扱う際には、 with文 を使うと便利です。 with 文を使うことで、ファイルのクローズを自動で行えます。処理中に例外が発生しても必ずファイルを閉じることができます。

with 文を使うと、ファイルのオープン、読み込み、クローズの処理は以下のように書き換えられます。

```python
>>> with open('todo.txt', encoding='utf-8') as f:
...     todo_str = f.read()
...
>>> print(todo_str)
```

### ファイルへの書き込み

ファイルへ書き込む場合にも、最初に open() 関数を使ってファイルを開きます。 その際、第2引数に 'w' を渡します。これでファイルを「書き込みモード」で開けます （第2引数を渡さない場合は、読み込みモード（'r'）で開かれます）。

memo.txt というファイルを実行環境直下に作る例を リスト 5.6 に示します。

```python
>>> f = open('memo.txt', 'w', encoding='utf-8')
>>> f
<_io.TextIOWrapper name='memo.txt' mode='w' encoding='utf-8'>
書き込みを行うには .write() メソッドを使います。 引数に文字列を渡して書き込みます（リスト 5.7）。
>>> f.write('Hello')
5
>>> f.write(' world\n')
7
f.close()
```

この実行の結果、実行環境直下に memo.txt というファイルが次のような内容で作成されます。

```
Hello world
```

### 追記モードでの書き込み

書き込みモードでファイルを開くと、ファイルの内容は常に新しく上書きされてしまいます。

すでに存在するファイルを対象に、末尾に追記するには、ファイルを追記モードで開きます。 追記モードでファイルを開くには、 open() 関数の第2引数に 'a' を指定します。

```python
>>> f = open('memo.txt', 'a', encoding='utf-8')
>>> f.write('こんにちは世界\n')
8
f.close()
```

追記後の memo.txt の内容は次のようになります

```
Hello world
こんにちは世界
```

