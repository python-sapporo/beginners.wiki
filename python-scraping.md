# スクレイピング

本節では、Python を使った簡単なアプリケーションプログラミング例として、スクレイピングを作成してみます。

## スクレイピングとは

ウェブサイトから情報を抽出するコンピュータソフトウェア技術のことをいいます。
機械学習のためのデータ収集用としても使われることがよくあります。

## 利用する主なサードパーティライブラリ

ここでは主に利用するサードパーティライブラリ Reuqests と Beautiful Soup について簡単に説明します。どちらも Anaconda にはあらかじめインストールされています。

### Reuqests

URL: [http://docs.python-requests.org/en/master/](http://docs.python-requests.org/en/master/)

Reqeusts はウェブサイトにアクセスしてHTMLなどのデータを取得するためのライブラリです。 Pythonの標準ライブラリ urllib.request でも同様のことは行なえますが、より便利な Requests をここでは使用します。

### Beautiful Soup

URL: [https://www.crummy.com/software/BeautifulSoup/bs4/doc/](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

Beautiful Soup は HTML や XML の中身を解析して、任意の情報を取得するためのライブラリです。 Pythonの標準ライブラリ html.parser でも同様のことは行なえますが、より便利な Beautiful Soup をここでは使用します。なお、beautifulsoupとbeautifulsoup4が存在しますが、ここでは新しい beautifulsoup4 を使います。

## シンプルなスクレイピングのコード

スクレイピングの例として、[PyCon JP 2016 のスポンサー一覧のページ](https://pycon.jp/2016/ja/sponsors/)からスポンサー名とURLの情報を抜き出します。

下記コードをsimple.pyという名前で保存します。

```python
import requests
from bs4 import BeautifulSoup


def main():
    url = 'https://pycon.jp/2016/ja/sponsors/'
    res = requests.get(url)
    content = res.content
    soup = BeautifulSoup(content, 'html.parser')
    sponsors = soup.find_all('div', class_='sponsor-content')
    for sponsor in sponsors:
        url = sponsor.h3.a['href']
        name = sponsor.h4.text
        print(name, url)


if __name__ == '__main__':
    main()
```

このコードを実行すると、以下のようにスポンサー名とURLの一覧が取得できます(リスト 7.3)。

```
$ python simple.py
株式会社フンザ http://hunza.jp/
MonotaRO https://www.monotaro.com/
Gandi.net https://www.gandi.net/
株式会社JX通信社 http://jxpress.net/
Port https://www.theport.jp/
株式会社HDE https://www.hde.co.jp/
 :
```

### コードの解説

上記のコードがどういった内容なのかを解説します。

以下のコードは requests と beautifulsoup4 を import して利用できるようにしています。

```python
import requests
from bs4 import BeautifulSoup
```

メインとなる処理を main 関数として定義しています。 なお、関数の名前に特に決まりはなく、必ずしも main である必要はありません。

```python
def main():
```

Requestsを使用して、Webページの内容(HTML)を取得します。res.contentにHTMLの中身が文字列データとして入っています。

```python
    url = 'https://pycon.jp/2016/ja/sponsors/'
    res = requests.get(url)
    content = res.content
```

次にHTMLをBeautiful Soupに渡して解析します。HTMLの解析については後でもう少し詳しく説明します。

```python
    soup = BeautifulSoup(content, 'html.parser')
    sponsors = soup.find_all('div', class_='sponsor-content')
    for sponsor in sponsors:
        url = sponsor.h3.a['href']
        name = sponsor.h4.text
        print(name, url)
```

最後に、このスクリプトが実行された時に、main()関数を実行するように指定します。

```python
if __name__ == '__main__':
    main()
```

__name__ は実行しているモジュールの名前を格納している変数です。

python コマンドから直接実行される python スクリプトファイル(この場合はで simple.py)はモジュール名として '__main__' という名前を持ちます。したがって、main() の呼び出しは、python コマンドから直接実行されたときにだけ行われます。

これはスクリプトをライブラリとしても利用できるようにするための定番となっている書き方となっています。

### HTMLの解析の解説

Beautiful Soup で HTML を解析して値が取り出せましたが、どのように指定しているのでしょうか? スポンサー一覧のHTMLを見てみると、以下のような形式になっています。

```html
<div class="span12">
  <h2>Diamond</h2>
  <div class="row">
    <div class="span4">
      <div class="sponsor" id="sponsor-10">
        <div class="sponsor-content">
          <h3>
            <a href="http://hunza.jp/">
              <img src="/2016/site_media/media/sponsor_files/Hunza_logo.png.150x80_q85.png" alt="株式会社フンザ" />
            </a>
          </h3>
          <h4>株式会社フンザ</h4>
          <p><a href="http://hunza.jp/">http://hunza.jp/</a></p>
          <p><p>フンザは「世の中の文化となるウェブサービスを創る」をビジョンに、国内No.1のC2Cチケット売買サイト「チケットキャンプ」を開発/運営しています。</p></p>
        </div>
      </div>
    </div>
  </div>
</div>
<div class="span12">
  <h2>Platinum</h2>
    <div class="row">
      <div class="span4">
        <div class="sponsor" id="sponsor-4">
          <div class="sponsor-content">
            <h3>
              <a href="https://www.monotaro.com/">
                <img src="/2016/site_media/media/sponsor_files/logo-PyCon.png.150x80_q85.jpg" alt="MonotaRO" />
              </a>
            </h3>
            <h4>MonotaRO</h4>
            <p><a href="https://www.monotaro.com/">https://www.monotaro.com/</a></p>
            <p><p>「ITで、間接資材調達を変革する」<br />モノタロウは、働く現場で必要となる様々な間接資材(最終製品となる原材料を除く全ての資材)約900万点をインターネットで販売しています。<br />様々な現場のニーズにお応えすべく、自社開発の高度な検索システムと精緻なデータベースマーケティングが実現する「お客様ごとの最適化したレコメンドサービス」で、従来の非効率的な間接資材調達を変革し、社会に新しい価値を提供しています。</p></p>
  :
```

このHTMLを見ると、スポンサーの名前とURLは以下のようにして取得できそうです。

一つのスポンサーの情報は &lt;div class="sponsor-content"&gt; の中に入っている
スポンサーのURLは &lt;h3&gt; タグの中の &lt;a&gt; タグの href アトリビュートに入っている
スポンサー名は &lt;h4&gt; タグで囲まれた中に入っている
HTMLの構造がわかったところで、もう一度HTMLを解析しているコードを見てみます。

```python
    soup = BeautifulSoup(content, 'html.parser')
    sponsors = soup.find_all('div', class_='sponsor-content')
    for sponsor in sponsors:
        url = sponsor.h3.a['href']
        name = sponsor.h4.text
        print(name, url)
```

まず、 soup.find_all() メソッドで、全スポンサーの情報が含まれている div 要素を取得しています。 次に、各スポンサー情報(sponsor変数に入っている)から値を取り出しています。 最初にURLを取得して、次にスポンサー名を取得しています。

## 作り変えてみよう

Reqeusts や Beautiful Soup の動作を変えて、さまざまなWebページから色んな要素を取得できます。

以下にそれぞれのライブラリの簡単な使い方を紹介します。それ以外にもいろいろな使用方法があるので、ドキュメントを参考にしていろいろ作り変えてみてください。

### Requests の主な使い方

ここでは Requests の主な使い方の例をいくつか載せます。 詳細については以下の公式ドキュメントを参照してください。

公式ドキュメント:	Requests: [HTTP for Humans](http://docs.python-requests.org/en/master/)

以下は認証つきのURLにアクセスして、結果を取得する例です。

```python
>>> import requests
>>> r = requests.get('https://api.github.com/user', auth=('user', 'pass'))
>>> r.status_code
200
```

POST を行う場合は以下のように、POSTのパラメーターを辞書で定義します。

```python
>>> payload = {'key1': 'value1', 'key2': 'value2'} # POST するパラメーター
>>> r = requests.post('http://httpbin.org/post', data=payload)
>>> print(r.text)
```

GET に ?key1=value1&key2=value2 のようなパラメーター付きでアクセスする場合も同様に、辞書で定義します。

```
>>> payload = {'key1': 'value1', 'key2': 'value2'}
>>> r = requests.get('http://httpbin.org/get', params=payload)
>>> print(r.url)
http://httpbin.org/get?key2=value2&key1=value1
>>> payload = {'key1': 'value1', 'key2': ['value2', 'value3']}
>>> r = requests.get('http://httpbin.org/get', params=payload)
>>> print(r.url)
http://httpbin.org/get?key1=value1&key2=value2&key2=value3
```

### Beautiful Soup の主な使い方

ここでは Beautiful Soup の主な使い方の例をいくつか載せます。 詳細については以下の公式ドキュメントを参照してください。

公式ドキュメント: [Beautiful Soup Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

```python
>>> import requests
>>> from bs4 import BeautifulSoup
>>> r = requests.get('https://www.python.org/blogs/')
>>> soup = BeautifulSoup(r.content, 'html.parser') # 取得したHTMLを解析
>>> soup.title # titleタグの情報を取得
<title>Our Blogs | Python.org</title>
>>> soup.title.name
'title'
>>> soup.title.string # titleタグの文字列を取得
'Our Blogs | Python.org'
>>> soup.a
<a href="#content" title="Skip to content">Skip to content</a>
>>> len(soup.find_all('a')) # 全ての a タグを取得しt len() で件数を取得
164

     url = 'https://www.python.org/news/'
     res = requests.get(url)
     soup = BeautifulSoup(res.content, 'html.parser')
```
     
また、 find() find_all() などでタグを探す場合には、タグの属性などを条件として指定できます。

```
>>> len(soup.find_all('h1')) # 指定したタグを検索
3
>>> len(soup.find_all(['h1', 'h2', 'h3'])) # 複数のタグのいずれかにマッチ
24
>>> len(soup.find_all('h3', {'class': 'event-title'})) # <h3 class="event-title"> にマッチ
5
```

## 注意

短時間にWebサイトに大量にアクセスをすると迷惑となりますし、場合によっては攻撃ととられる場合もありますので、そういうことがないようにプログラムを実行するときには注意してください。

## 参考書籍

Pythonでのスクレイピングについてもいくつか書籍が出ています。

* [PythonによるWebスクレイピング](https://www.oreilly.co.jp/books/9784873117614/)
* [Pythonクローリング＆スクレイピング ―データ収集・解析のための実践開発ガイド](http://gihyo.jp/book/2017/978-4-7741-8367-1)
* [Pythonによるスクレイピング＆機械学習 開発テクニックBeautifulSoup、scikit-learn、TensorFlowを使ってみよう](http://www.socym.co.jp/book/1079)

## 余談：Pythonのコーディングスタイルガイド「pep8」

Pythonには [pep8](https://pep8-ja.readthedocs.io/ja/latest/)（ペップエイト） というコーディングスタイルガイドがあります。 チームで開発をする際、人によってプログラムコードの書き方がバラバラだと読みにくいコードになってしまいます。 そのため、pep8のルールに従う習慣を身につけておくとよいでしょう。

コードがpep8のルールに従っているかは、 pycodestyle というツールで検証できます(以前はツールの名前もpep8でした)。Anaconda では pycodestyle も標準で使えます。simple.py を検証するには、以下のようにします。

```
$ pycodestyle simple.py
```
