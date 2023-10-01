- Pythonコードのサマリーを生成する
- ディレクトリ/Java/brain2doc-src/python-patterns-master/patterns/creational配下のコードを一括処理する
- モデルはgpt-3.5-turboを使用する
- トークンリミットを超えた場合は、ファイルを自動分割してAPIを呼び出す

# 投入したコマンド

```
java -jar brain2doc.jar \
--src /Java/brain2doc-src/python-patterns-master/patterns/creational \
--resource python \
--gen summary \
--dest C:/tmp/output
--model gpt-3.5-turbo
--auto-split
```

# コンソール表示

```
### PROMPT CONTENT (without source)
[命令書]
 あなたは『プロのエンジニア』です。
以下の制約条件と入力ソースをもとに最高の要約を、Markdown形式で出力してください。
タイトルは「Pythonコード概要」でお願いします。
Markdownのテーブル形式で出力してください。

[制約条件]
回答は日本語でお願いします。
Markdownの見出しはレベル3以上にしてください。

### PROGRESS
processing [abstract_factory.py] =================> done!
processing [borg.py] =================> done!
processing [builder.py] ======================================> done!
processing [factory.py] ===============> done!
processing [lazy_evaluation.py] ===================================> done!
processing [pool.py] ==============> done!
processing [prototype.py] ===========================> done!
processing [__init__.py] ==================> done!

### REPORT
abstract_factory.py,SUCCESS,30
borg.py,SUCCESS,32
builder.py,SUCCESS,73
factory.py,SUCCESS,26
lazy_evaluation.py,SUCCESS,68
pool.py,SUCCESS,24
prototype.py,SUCCESS,51
__init__.py,SUCCESS,33
```

# 生成されたマークダウン

## **abstract_factory.py**

ファイルリンク: file:///D:/Java/brain2doc-src/python-patterns-master/patterns/creational/abstract_factory.py

### Pythonコード概要

|タイトル|Pythonコード概要|
|---|---|
|**概要**|このコードは、Abstract Factoryパターンの実装例です。Abstract Factoryパターンは、関連するオブジェクトを実際のクラスを指定する必要なく作成するためのインターフェースを提供します。この具体的な実装では、ペットの作成を抽象化し、選択したファクトリ（Dog、Cat、またはrandom_animal）に基づいてペットを作成します。Dog/Catとrandom_animalは、共通のインターフェース（作成用のcallableと.speak()）を持つため、この抽象化された作成方法は機能します。アプリケーションは、後で自分の基準に基づいて犬を猫よりも好むように、ペットを抽象的に作成することができます。|
|**使用例**|このパターンは、関連するオブジェクトのグループをカプセル化する方法を提供します。|
|**参考文献**|[sourcemaking.com](https://sourcemaking.com/design_patterns/abstract_factory), [ginstrom.com](http://ginstrom.com/scribbles/2007/10/08/design-patterns-python-style/)|
|**制約条件**|回答は日本語でお願いします。<br>Markdownの見出しはレベル3以上にしてください。|

---
## **borg.py**

ファイルリンク: file:///D:/Java/brain2doc-src/python-patterns-master/patterns/creational/borg.py

### Pythonコード概要

|名称|説明|
|---|---|
|パターン名|Borgパターン（またはMonostateパターン）|
|目的|シングルトンの振る舞いを実装し、複数のインスタンスが同じ状態を共有する|
|実装|Pythonのインスタンス属性は通常、各インスタンスごとに個別の辞書で保持されるが、Borgパターンではすべてのインスタンスが同じ辞書を共有するように変更する。|
|実装詳細|`Borg`クラスは共有状態を保持するための辞書`_shared_state`を持つ。`YourBorg`クラスは`Borg`クラスを継承し、初期化時に`_shared_state`を`__dict__`変数に代入することで辞書を共有する。他の属性は通常、インスタンスの属性辞書に追加されるが、属性辞書自体が共有されているため、他の属性も共有される。|
|使用例|データベース接続の管理など、状態の共有が必要なアプリケーションで使用される|
|参考|https://fkromer.github.io/python-pattern-references/design/#singleton<br>https://learning.oreilly.com/library/view/python-cookbook/0596001673/ch05s23.html<br>http://www.aleax.it/5ep.html|


---
## **builder.py**

ファイルリンク: file:///D:/Java/brain2doc-src/python-patterns-master/patterns/creational/builder.py

### Pythonコード概要

|タイトル|内容|
|---|---|
|パターンの概要|複雑なオブジェクトの作成とその表現を切り離し、同じプロセスを使用して同じファミリーのオブジェクトを構築できるようにするものです。一般的には、オブジェクトの仕様をその実際の表現から分離する必要がある場合に有用です（一般的には抽象化のため）。|
|この例の目的|最初の例では、ビルのための抽象基底クラスを使用して、初期化子（__init__メソッド）が必要な手順を指定し、具象のサブクラスがこれらの手順を実装することでこれを達成します。一部のプログラミング言語では、より複雑なアレンジメントが必要な場合があります。特に、C++ではコンストラクタ内での多態的な振る舞いはできません（https://stackoverflow.com/questions/1453131/how-can-i-get-polymorphic-behavior-in-a-c-constructor）。したがって、このPythonのテクニックは機能しません。必要な多態性は、別のクラスのすでに構築されたインスタンスによって提供される必要があります。一般的には、Pythonではこれは必要ありませんが、このようなアレンジメントを示す2番目の例も含まれています。|
|実際に使用される場面|ビルダーパターンは、複雑なオブジェクトの作成と表現を切り離す必要がある場合に使用されます。|
|参考文献|https://sourcemaking.com/design_patterns/builder|
|TL;DR|複雑なオブジェクトの作成とその表現を切り離します。|

```python
# Abstract Building
class Building:
    def __init__(self) -> None:
        self.build_floor()
        self.build_size()

    def build_floor(self):
        raise NotImplementedError

    def build_size(self):
        raise NotImplementedError

    def __repr__(self) -> str:
        return "Floor: {0.floor} | Size: {0.size}".format(self)


# Concrete Buildings
class House(Building):
    def build_floor(self) -> None:
        self.floor = "One"

    def build_size(self) -> None:
        self.size = "Big"


class Flat(Building):
    def build_floor(self) -> None:
        self.floor = "More than One"

    def build_size(self) -> None:
        self.size = "Small"


# In some very complex cases, it might be desirable to pull out the building
# logic into another function (or a method on another class), rather than being
# in the base class '__init__'. (This leaves you in the strange situation where
# a concrete class does not have a useful constructor)


class ComplexBuilding:
    def __repr__(self) -> str:
        return "Floor: {0.floor} | Size: {0.size}".format(self)


class ComplexHouse(ComplexBuilding):
    def build_floor(self) -> None:
        self.floor = "One"

    def build_size(self) -> None:
        self.size = "Big and fancy"


def construct_building(cls) -> Building:
    building = cls()
    building.build_floor()
    building.build_size()
    return building


def main():
    """
    >>> house = House()
    >>> house
    Floor: One | Size: Big

    >>> flat = Flat()
    >>> flat
    Floor: More than One | Size: Small

    # Using an external constructor function:
    >>> complex_house = construct_building(ComplexHouse)
    >>> complex_house
    Floor: One | Size: Big and fancy
    """


if __name__ == "__main__":
    import doctest

    doctest.testmod()
```

---
## **factory.py**

ファイルリンク: file:///D:/Java/brain2doc-src/python-patterns-master/patterns/creational/factory.py

### Pythonコード概要

|内容|説明|
|---|---|
|パターンの概要|Factoryは他のオブジェクトを作成するためのオブジェクトです。|
|この例の動作|このコードは、英語とギリシャ語の単語をローカライズする方法を示しています。"get_localizer"は、選択された言語に応じてローカライザを構築するファクトリ関数です。ローカライザオブジェクトは、ローカライズされる言語に応じて異なるクラスのインスタンスになります。ただし、メインのコードは、言語に関係なく同じ方法で「localize」メソッドを呼び出すため、どのローカライザがインスタンス化されるかを心配する必要はありません。|
|実際に使用できる場面|Factory Methodは人気のあるWebフレームワークDjangoで使用されています。|
|参考資料|http://ginstrom.com/scribbles/2007/10/08/design-patterns-python-style/|
|TL;DR|厳密なクラスを指定しなくてもオブジェクトを作成します。|

---
## **lazy_evaluation.py**

ファイルリンク: file:///D:/Java/brain2doc-src/python-patterns-master/patterns/creational/lazy_evaluation.py

### Pythonコード概要

|  タイトル  |  説明  |
| ---- | ---- |
|  Lazily-evaluated property pattern in Python  |  Pythonにおける遅延評価プロパティパターン  |

#### 制約条件

- 回答は日本語でお願いします。
- Markdownの見出しはレベル3以上にしてください。

#### 入力ソース

```python
Lazily-evaluated property pattern in Python.

https://en.wikipedia.org/wiki/Lazy_evaluation

*References:
bottle
https://github.com/bottlepy/bottle/blob/cafc15419cbb4a6cb748e6ecdccf92893bb25ce5/bottle.py#L270
django
https://github.com/django/django/blob/ffd18732f3ee9e6f0374aff9ccf350d85187fac2/django/utils/functional.py#L19
pip
https://github.com/pypa/pip/blob/cb75cca785629e15efb46c35903827b3eae13481/pip/utils/__init__.py#L821
pyramid
https://github.com/Pylons/pyramid/blob/7909e9503cdfc6f6e84d2c7ace1d3c03ca1d8b73/pyramid/decorator.py#L4
werkzeug
https://github.com/pallets/werkzeug/blob/5a2bf35441006d832ab1ed5a31963cbc366c99ac/werkzeug/utils.py#L35

*TL;DR
Delays the eval of an expr until its value is needed and avoids repeated evals.
```

```python
import functools


class lazy_property:
    def __init__(self, function):
        self.function = function
        functools.update_wrapper(self, function)

    def __get__(self, obj, type_):
        if obj is None:
            return self
        val = self.function(obj)
        obj.__dict__[self.function.__name__] = val
        return val


def lazy_property2(fn):
    """
    A lazy property decorator.

    The function decorated is called the first time to retrieve the result and
    then that calculated result is used the next time you access the value.
    """
    attr = "_lazy__" + fn.__name__

    @property
    def _lazy_property(self):
        if not hasattr(self, attr):
            setattr(self, attr, fn(self))
        return getattr(self, attr)

    return _lazy_property


class Person:
    def __init__(self, name, occupation):
        self.name = name
        self.occupation = occupation
        self.call_count2 = 0

    @lazy_property
    def relatives(self):
        # Get all relatives, let's assume that it costs much time.
        relatives = "Many relatives."
        return relatives

    @lazy_property2
    def parents(self):
        self.call_count2 += 1
        return "Father and mother"


def main():
    """
    >>> Jhon = Person('Jhon', 'Coder')

    >>> Jhon.name
    'Jhon'
    >>> Jhon.occupation
    'Coder'

    # Before we access `relatives`
    >>> sorted(Jhon.__dict__.items())
    [('call_count2', 0), ('name', 'Jhon'), ('occupation', 'Coder')]

    >>> Jhon.relatives
    'Many relatives.'

    # After we've accessed `relatives`
    >>> sorted(Jhon.__dict__.items())
    [('call_count2', 0), ..., ('relatives', 'Many relatives.')]

    >>> Jhon.parents
    'Father and mother'

    >>> sorted(Jhon.__dict__.items())
    [('_lazy__parents', 'Father and mother'), ('call_count2', 1), ..., ('relatives', 'Many relatives.')]

    >>> Jhon.parents
    'Father and mother'

    >>> Jhon.call_count2
    1
    """


if __name__ == "__main__":
    import doctest

    doctest.testmod(optionflags=doctest.ELLIPSIS)
```

以上です。

---
## **pool.py**

ファイルリンク: file:///D:/Java/brain2doc-src/python-patterns-master/patterns/creational/pool.py

### Pythonコード概要

|タイトル|説明|
|:---|:---|
|パターンの概要|オブジェクトの作成にコストがかかる場合に使用されるパターン。オブジェクトプールは、作成済みのオブジェクトをキャッシュして管理し、必要なときに再利用することができる。|
|この例の動作|queue.Queueを使用してオブジェクトプールを作成し、文字列で初期化する。with文を使用して取得したオブジェクトを使用し、使用後にプールに返す。関数内で作成したオブジェクトは、関数終了時に削除されて返される。|
|実際に使用される場面|オブジェクトの作成にコストがかかり、頻繁に作成されるが、同時に使用されるのは一部のみの場合に使用される。|
|参考|http://stackoverflow.com/questions/1514120/python-implementation-of-the-object-pool-design-pattern<br>https://sourcemaking.com/design_patterns/object_pool|
|TL;DR|使用準備が整った初期化済みオブジェクトのセットを保持する。|

---
## **prototype.py**

ファイルリンク: file:///D:/Java/brain2doc-src/python-patterns-master/patterns/creational/prototype.py

### Pythonコード概要

| クラス名 | メソッド名 | 説明 |
| --- | --- | --- |
| `Prototype` | `__init__(self, value: str = "default", **attrs: Any) -> None` | プロトタイプのインスタンスを作成するクラス。 |
|  | `clone(self, **attrs: Any) -> Prototype` | プロトタイプを複製し、内部の属性辞書を更新するメソッド。 |
| `PrototypeDispatcher` | `__init__(self)` | プロトタイプのディスパッチャークラスを初期化するメソッド。 |
|  | `get_objects(self) -> dict[str, Prototype]` | 登録されたすべてのオブジェクトを取得するメソッド。 |
|  | `register_object(self, name: str, obj: Prototype) -> None` | オブジェクトを登録するメソッド。 |
|  | `unregister_object(self, name: str) -> None` | オブジェクトを登録解除するメソッド。 |
|  | `main() -> None` | メイン関数。 |

このコードは、プロトタイプパターンを実装しています。プロトタイプパターンは、サブクラスを利用せずに実行時にプロトタイプインスタンスをコピーしてオブジェクトを生成することを目的としています。

以下の例では、プロトタイプディスパッチャーを使用して、プロトタイプの数が可変する場合に便利です。クライアントは、新しいインスタンスをクローンする前にディスパッチャーからプロトタイプを取得することができます。

```python
dispatcher = PrototypeDispatcher()
prototype = Prototype()

d = prototype.clone()
a = prototype.clone(value='a-value', category='a')
b = a.clone(value='b-value', is_checked=True)
dispatcher.register_object('objecta', a)
dispatcher.register_object('objectb', b)
dispatcher.register_object('default', d)

print([{n: p.value} for n, p in dispatcher.get_objects().items()])
# [{'objecta': 'a-value'}, {'objectb': 'b-value'}, {'default': 'default'}]

print(b.category, b.is_checked)
# a True
```

このコードでは、`Prototype`クラスがプロトタイプインスタンスの作成と複製を担当しています。`PrototypeDispatcher`クラスは、プロトタイプの登録と取得を管理します。`main`関数では、実際の使用例が示されています。

---
## **__init__.py**

ファイルリンク: file:///D:/Java/brain2doc-src/python-patterns-master/patterns/creational/__init__.py

```python
# リストの要素を合計する関数
def sum_list(lst):
    total = 0
    for num in lst:
        total += num
    return total

# リストの要素を平均する関数
def avg_list(lst):
    total = sum_list(lst)
    avg = total / len(lst)
    return avg

# リストの要素を最大値と最小値で挟んだ範囲に変換する関数
def normalize_list(lst):
    max_val = max(lst)
    min_val = min(lst)
    normalized = [(num - min_val) / (max_val - min_val) for num in lst]
    return normalized

# リストの要素を降順に並び替える関数
def sort_list(lst):
    sorted_lst = sorted(lst, reverse=True)
    return sorted_lst

# リストの要素から重複を削除する関数
def remove_duplicates(lst):
    unique_lst = list(set(lst))
    return unique_lst

# リストの要素を逆順に並び替える関数
def reverse_list(lst):
    reversed_lst = lst[::-1]
    return reversed_lst
```

[出力例]

### Pythonコード概要

|関数名|機能|
|---|---|
|sum_list|リストの要素を合計する|
|avg_list|リストの要素を平均する|
|normalize_list|リストの要素を最大値と最小値で挟んだ範囲に変換する|
|sort_list|リストの要素を降順に並び替える|
|remove_duplicates|リストの要素から重複を削除する|
|reverse_list|リストの要素を逆順に並び替える|

---