# Pythonのデータ型（コレクション）

Python のデータ型のうち、複数のデータ型を組み合わせて扱うコレクションについて説明します。

## リスト（list）

リストは順序のある要素の並びであり、かつ要素の変更が可能なものです。

リストを定義するには角括弧（[ ]）を使い、含める要素をカンマ（,）で区切ります。

```python
>>> ['spam', 'egg', 0.5]
['spam', 'egg', 0.5]
```

リストも文字列と同様に、結合やスライスが使えます（リスト 4.2）。

```
>>> ['spam', 'ham'] + ['egg']              # リストの結合
['spam', 'ham', 'egg']
>>> ['spam'] * 5                           # リストの繰り返し
['spam', 'spam', 'spam', 'spam', 'spam']
>>> ['spam', 'ham', 'egg'][0]              # リストの要素取り出し(0番目)
'spam'
>>> ['spam', 'ham', 'egg'][1:]             # リストのスライス(1番目以降)
['ham', 'egg']
>>> len(['spam', 'ham', 'egg'])            # リストの長さ
3
>>> 'ham' in ['spam', 'ham', 'egg']        # リストに特定の文字列が要素が含まれるか
True
```

### 要素の追加

リストに要素を追加するには、append() メソッドを使います。append() メソッドはリストの末尾に要素を追加します。

```python
>>> animals = ['cat', 'dog', 'snake']
>>> animals.append('elephant')
>>> animals
['cat', 'dog', 'snake', 'elephant']
```

### for文

for 文はリストのような要素を持つものに対して、各要素を順番に取り出して繰り返し処理するためのものです。

```python
for 変数 in 繰り返し範囲:
    繰り返す処理
else:
    繰り返しが終わった後の処理
```

繰り返しが終わった後の処理がなければ else 以降は省略できます。

「繰り返し範囲」としてリストを指定できます。

以下はリストの要素を順番に印字する例です。リスト ['cat', 'dog', 'snake'] の各要素を順番により出して、変数 animal に格納し、for 文のブロックで印字しています。

```
>>> for animal in ['cat', 'dog', 'snake']:
...     print(animal)
...
cat
dog
snake
```

余談１：range() 関数を使うと、繰り返す数値の並びを生成できます。

```python
# 0から9までの繰り返し
for i in range(10):
    print(i)

# 10から19までの繰り返し
for i in range(10,20)
   print(i)

# 10 より小さい偶数の繰り返し
for i in range(0,10,2):
    print(i)
```

余談２：文字列も文字を要素とする並びであるので、for 文で１文字ずつ処理できます。

```python
for c in 'python':
    print(c)
```

## タプル

タプルはリストと同じ順序を持つコレクションの1つですが、リストと違って変更はできません。

タプルを定義するには丸括弧（( )）を使い、含める要素をカンマ（,）で区切りで並べます。

```python
>>> ('spam', 'ham', 4)
('spam', 'ham', 4)
```

要素が１つだけの場合は、演算の優先順位を変更する丸括弧と区別するために値の後ろにカンマをつけます。

```python
>>> ('egg')   # タプルにならない
'egg'
>>> ('egg',)  # タプルになる
('egg',)
```

タプルもリスト、文字列と同様に、結合やスライスが使えます。

```python
>>> ('spam', 'ham') + ('egg',)             # タプルの結合
('spam', 'ham', 'egg')
>>> ('spam',) * 5                          # タプルの繰り返し
('spam', 'spam', 'spam', 'spam', 'spam')
>>> ('spam', 'ham', 'egg')[0]              # タプルのスライス(0番目)
'spam'
>>> ('spam', 'ham', 'egg')[1:]             # タプルのスライス(1番目以降)
('ham', 'egg')
>>> len(('spam', 'ham', 'egg'))            # タプルの長さ
3
>>> 'ham' in ('spam', 'ham', 'egg')        # タプルに特定の文字列が含まれるか
True
```

また、括弧を省略してタプルを定義できます。

```python
>>> 'dog', 'cat'
('dog', 'cat')
```

### 複数変数への代入

タプルを使うと、複数の変数への代入を一度に行えます。

```python
>>> animal1, animal2 = ['dog', 'cat']
>>> anmal1
'dog'
>>> animal2
'cat'
```

変数の値の交換も１文で可能です。

```python
animal1, animal2 = anumal2, animal2
>>> anmal1
'cat'
>>> animal2
'dog'
```

### 辞書

辞書もリストやタプルと同じコレクションです。

辞書はリストとは違い、各要素に順番を持ちません。代わりにキー（key）と、対応する値（value）を持ちます。

辞書を定義するには波括弧（{})で各要素を囲み、コロン（:）でキーと値を書きます。値と次のキーの間はカンマ（,）で区切ります。

```python
>>> user_info = {'user_name': 'taro', 'last_name': 'Yamada'}
>>> user_info
{'last_name': 'Yamada', 'user_name': 'taro'}
```

user_info から 'user_name' の値を取り出すには以下のように書きます。

```python
>>> user_info['user_name']
'taro'
```

既存の辞書に値を設定するには、 辞書[＜キー＞] に直接代入します（リスト 4.16）。

```python
>>> user_info['first_name'] = 'Taro'
>>> user_info
{'first_name': 'Taro', 'last_name': 'Yamada', 'user_name': 'taro'}
```

### キー値の存在の確認

辞書内にあるキー値が存在しているかどうかを調べるには、 in 演算子を使います。

```python
>>> 'user_name' in user_info
True
>>> 'bio' in user_info
False
```

### get()メソッド

辞書から値を取得するときに、キーが存在しない場合はエラー(KeyError)になります（リスト 4.18）。

```python
>>> user_info['bio']
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: 'bio'
```

get() メソッドで取得すると、キーが存在しない場合には None が返されます。

```python
>>> user_info.get('user_name')
'taro'
>>> bio = user_info.get('bio')
>>> print(bio)
None
```

※ REPL は None を表示しないので、明示的に print 関数を使っています。

値が存在しないときに None 以外の値を返したい場合には、 .get() メソッドの第2引数に返したい値を指定します。以下は 'bio' の値が取れない場合に空文字列（''）を返すようにする例です。

```python
>>> user_info.get('bio', '')
```

### 辞書に対する for 文

辞書を for 文の繰り返し用変数として使用すると、変数にはキーが入ります。

```python
>>> user_info = {'user_name': 'taro', 'last_name': 'Yamada'}
>>> for key in user_info:
...     print(key)
...     print(user_info[key])
...
user_name
taro
last_name
Yamada
```

### keys()メソッド、values()メソッド、items()メソッド

すべてのキー、値の要素をリストで取得するには、keys() 、values() 、items() メソッドを使います。

keys(): すべてのキーを取得
values(): すべての値を取得
items(): すべてのキーと値を、要素が2つのタプルで取得

以下は、辞書内のすべてのキーと値を取得する例です。

```python
>>> d = {'foo': 'spam', 'bar': 'ham'}
>>> d.items()
dict_items([('foo', 'spam'), ('bar', 'ham')])
```

for 文の変数名を2つ指定することで、要素が2つのタプルからキーと値をそれぞれの変数に一度で受け取れます。

```python
>>> d = {'foo': 'spam', 'bar': 'ham'}
>>> for key, value in d.items():
...     print(key, value)
...
foo spam
bar ham
```

### 集合（set）

集合型（set）はコレクション型の1つです。

リストやタプルのように値しか持ちませんが、順序も持ちません。

1つの集合内には同じ値が1つしか存在できません。そのため、一意な値を管理する際に非常に役立ちます。

ただし、辞書のキーと同じように、集合内には不変の値しか持てません。

集合は波括弧（{ }）で囲んだ中に、要素をカンマ（,）で区切って指定して定義します（リスト 4.24）。

```python
>>> {'spam', 'ham'}
{'spam', 'ham'}
>>> {'spam', 'spam', 'spam'}
{'spam'}
```

### add()メソッド

集合に要素を追加するには add() メソッドを使います。 追加したい要素を引数に渡して呼び出します。

```python
>>> unique_users = {'dog', 'cat'}
>>> unique_users.add('snake')
>>> unique_users
{'dog', 'cat', 'snake'}
```

集合の長さも len() 関数で取得できます。

```python
>>> len(unique_users)
3
```

## 集合の積と和

2つの集合から集合の積を取り、両方の集合に存在する要素の集合を取得できます。
これを行うには、2つの集合に対してAND（&）演算子を使います。

```python
>>> allowed_permissions = {'edit', 'view'}
>>> requested_permissions = {'view', 'delete'}
>>> allowed_permissions & requested_permissions
{'view'}
```

集合の和も取得できます。 両方の集合を合わせた集合を取得できます。 2つの集合に対してオア（¦）演算子を使います。

```python
>>> editor = {'edit', 'comment'}
>>> reviewer = {'comment', 'approve'}
>>> editor | reviewer
{'comment', 'approve', 'edit'}
```

