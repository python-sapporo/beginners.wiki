# オブジェクト指向プログラミング

オブジェクト指向プログラミングは、物理的または概念的な「もの」をオブジェクトとして扱うプログラミングパラダイムです。

データとデータに関連した処理をクラスとしてまどめ、そのクラス間の関係を定義していくことにより、大きなプログラミングの構造の見通しをよくしようという試みです。

多少強引に簡略化して説明すると新しい型を作り出すことです。たとえば整数型は整数値をオブジェクトとした型です。我々は整数値の内部表現を知らなくても整数値を python から扱えますし、それがどのように計算されたり、どのように浮動小数点数に変換されるのかも知らなくとも扱えます。オブジェクト指向とはこのように、データの利用者からはデータの表現の詳細を知らなくともデータ用に用意された処理を使えば大方用事が済むようにします。

このような型を新規に作り出す場合「クラス」という構文で定義します。クラスは属性とメソッドを持ちます。独自の整数型を用意する例をあげると、クラスの定義と利用のイメージは以下のようになります。

```python
class MyInteger:

   # メソッド：コンストラクタ：オブジェクト作成時に自動で呼ばれる
   def __init__(self):
       '''初期化処理'''
       self.ivalue = bytearray(10)  # 属性：整数を10バイトの配列で内部に持つ
       pass

  # メソッド：代入
  def assign(self, value):
     '''代入処理'''
     pass

  # メソッド：足し算
  def plus(self, value):
      ```加算```
      pass

  # メソッド：表示
  def print(self):
      ```表示処理```
      pass


ivalue = MyInteger()  # オブジェクト作成
ivalue.assign(100)  # オブジェクトのメソッド呼び出し：代入
ivalue.plus(200)  # オブジェクトのメソッド呼び出し：加算
ivalue.print() # オブジェクトのメソッド呼び出し：表示
```

ここで、各メソッドの定義には第１引数に self があります。この self 引数を呼び出し時に指定することはありませんが、この引数にはオブジェクト自身が渡ってきます。

コンストラクタ __init__() はオブジェクト作成時に自動で呼ばれるメソッドであり、オブジェクトの属性はこの中で初期化を行っておきます。

クラス定義の例として肥満度を示す BMI を計算するためのクラスを以下に示します。

```python
# BMIを計算するクラス
class BMI:
    def __init__(self, weight, height):
        '''初期化'''
        self.weight = weight
        self.height = height
        self.calc_bmi()

    def calc_bmi(self):
        ''' BMI を計算'''
        self.bmi = self.weight / ((self.height / 100) ** 2)

    def print(self):
        '''結果を表示'''
        print("BMI=", self.bmi)
        if self.bmi < 18.5:
            print("痩せ型です")
        elif self.bmi < 25:	
            print("標準です")
        elif self.bmi < 30:
            print("軽度の肥満です")
        else:
            print("重度の肥満です")

mybmi = BMI(69, 163)
mybmi.print()
```

この程度だと、オブジェクト指向のありがたみがまだ分からないでしょうが、多くのデータが関連するプログラムでは、このように「もの」を抽象化して定義しておくと、利用やメンテナンスが（それまで主流であった構造化プログラミングよりも）容易になるというのがオブジェクト指向の考えです。

オブジェクト指向は元々シュミレーションのためのプログラミングから発展したもので、C++, Java, C#, Perl5, Ruby などに取り入れられたことで現在でも主流のプログラミングパラダイムです。(はてさて、この後に関数型プログラミングが主流となってくるかは、まだ未知数だと思ってます）


## 練習問題：

学生のクラスを定義しましょう。属性として名前(name)と成績(score: 0-100 の範囲)を持ちます。さらに、学生の集まりを表すクラスを定義して成績の平均を求められるようにしてみましょう。

解答例：

```python
# 学生クラス
class Student:
    def __init__(self, name, score = 0):
        self.name = name
        self.score = score
    
    def set_score(self, score):
        self.score = score
    
    def get_name(self):
        return self.name
    
    def get_score(self):
        return self.score

# 学生の集まりのクラス
class StudentSet:
    def __init__(self):
        self.students = []

    def add_student(self, student):
        self.students.append(student)
        
    def avg_score(self):
        total = 0
        for st in self.students:
            total += st.get_score()
        return total / len(self.students)

s1 = Student('中村', 90)
s2 = Student('鈴木', 85)
s3 = Student('山内', 80)
s4 = Student('稲地', 70)

students = StudentSet()
students.add_student(s1)
students.add_student(s2)
students.add_student(s3)
students.add_student(s4)
avg = students.avg_score()
print(avg)
```