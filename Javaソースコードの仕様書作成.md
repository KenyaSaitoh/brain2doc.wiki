- Javaの仕様書を生成する
- モデルはgpt-3.5-turboを使用する
- トークンリミットを超えた場合は、ファイルを自動分割してAPIを呼び出す

### 投入したコマンド

```
java -jar brain2doc.jar \
--src /Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base \
--resource java \
--gen spec \
--dest C:/tmp/output
--model gpt-3.5-turbo
--auto-split
```

### コンソール表示
##############################
#                            #
#    Welcome to Brain2doc    #
#                            #
##############################

### PROMPT CONTENT (without source)
[命令書]
 あなたは『プロのエンジニア』です。
以下の制約条件と入力ソースをもとに最高のクラス仕様書を、Markdown形式で出力してください。
タイトルは「クラス仕様書」でお願いします。
各メンバの仕様はMarkdownのテーブル形式で出力してください。

[制約条件]
回答は日本語でお願いします。
Markdownの見出しはレベル3以上にしてください。

### PROGRESS
processing [GeneratorBase.java] ==========================> done!
processing [package-info.java] =============================> done!
processing [ParserBase.java] ==============================> done!
processing [ParserMinimalBase.java] ===========================> done!

### REPORT
GeneratorBase.java,SUCCESS,94
GeneratorBase.java,SUCCESS,74
package-info.java,SUCCESS,56
ParserBase.java,SUCCESS,95
ParserBase.java,SUCCESS,74
ParserBase.java,SUCCESS,37
ParserBase.java,SUCCESS,39
ParserMinimalBase.java,SUCCESS,86
ParserMinimalBase.java,SUCCESS,77

### 生成されたマークダウン
## com.fasterxml.jackson.core.base.**GeneratorBase**

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/GeneratorBase.java

## クラス仕様書

### クラスの概要

- クラス名: GeneratorBase
- 継承元: JsonGenerator
- パッケージ名: com.fasterxml.jackson.core.base
- 説明: JSONジェネレータがアプリケーションに公開するAPIの一部を実装し、サブクラスが使用できる共有の内部メソッドを追加し、サブクラスが実装する必要があるいくつかの抽象メソッドを追加したベースクラスです。

### 制約条件

- 回答は日本語でお願いします。
- Markdownの見出しはレベル3以上にしてください。

### メンバの仕様

|メンバ名|説明|
|---|---|
|public final static int SURR1_FIRST|サロゲートペアの上位サロゲートの最初の値を表す定数です。|
|public final static int SURR1_LAST|サロゲートペアの上位サロゲートの最後の値を表す定数です。|
|public final static int SURR2_FIRST|サロゲートペアの下位サロゲートの最初の値を表す定数です。|
|public final static int SURR2_LAST|サロゲートペアの下位サロゲートの最後の値を表す定数です。|
|protected final static int DERIVED_FEATURES_MASK|他のローカル設定や状態の更新が必要な機能に関連する特徴のマスクのセットです。|
|protected final static String WRITE_BINARY|バイナリ値を書き込むときの検証メッセージです。|
|protected final static String WRITE_BOOLEAN|ブール値を書き込むときの検証メッセージです。|
|protected final static String WRITE_NULL|nullを書き込むときの検証メッセージです。|
|protected final static String WRITE_NUMBER|数値を書き込むときの検証メッセージです。|
|protected final static String WRITE_RAW|生の（エンコードされていない）値を書き込むときの検証メッセージです。|
|protected final static String WRITE_STRING|文字列を書き込むときの検証メッセージです。|
|protected final static int MAX_BIG_DECIMAL_SCALE|「プレーン」（非工学表記）の形式で{@link BigDecimal}をシリアライズするために許可されるスケールの制限です。|
|protected ObjectCodec _objectCodec|オブジェクトのコーデックです。|
|protected int _features|有効になっている{@link com.fasterxml.jackson.core.JsonGenerator.Feature}を示すビットフラグです。|
|protected final IOContext _ioContext|IOコンテキストです。|
|protected boolean _cfgNumbersAsStrings|数値をJSON文字列に変換する必要があるかどうかを示すフラグです。|
|protected JsonWriteContext _writeContext|ジェネレータの現在のコンテキストの状態を追跡するオブジェクトです。|
|protected boolean _closed|ジェネレータがクローズされているかどうかを示すフラグです。|
|protected GeneratorBase(int features, ObjectCodec codec)|コンストラクタです。|
|public Version version()|ジェネレータのバージョンを返します。|
|public Object getCurrentValue()|現在の値を返します。|
|public void setCurrentValue(Object v)|現在の値を設定します。|
|public final boolean isEnabled(Feature f)|指定された機能が有効化されているかどうかを返します。|
|public int getFeatureMask()|有効化されている機能のマスクを返します。|
|public JsonGenerator enable(Feature f)|指定された機能を有効化します。|
|public JsonGenerator disable(Feature f)|指定された機能を無効化します。|
|public JsonGenerator setFeatureMask(int newMask)|新しいマスクを設定します。|
|public JsonGenerator overrideStdFeatures(int values, int mask)|標準機能を上書きします。|
|public JsonGenerator useDefaultPrettyPrinter()|デフォルトのプリティプリンタを使用します。|
|public JsonGenerator setCodec(ObjectCodec oc)|オブジェクトのコーデックを設定します。|
|public ObjectCodec getCodec()|オブジェクトのコーデックを返します。|
|public JsonStreamContext getOutputContext()|ジェネレータの出力コンテキストを返します。|

---
## com.fasterxml.jackson.core.base.**GeneratorBase** [2]

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/GeneratorBase.java

# クラス仕様書

## メソッド: writeStartArray

- 概要: 配列の開始を書き込む
- 例外: IOException

## メソッド: writeEndArray

- 概要: 配列の終了を書き込む
- 例外: IOException

## メソッド: writeStartObject

- 概要: オブジェクトの開始を書き込む
- 引数: Object forValue
- 例外: IOException

## メソッド: writeEndObject

- 概要: オブジェクトの終了を書き込む
- 例外: IOException

## メソッド: writeFieldName

- 概要: フィールド名を書き込む
- 引数: SerializableString name
- 例外: IOException

## メソッド: writeString

- 概要: 文字列を書き込む
- 引数: SerializableString text
- 例外: IOException

## メソッド: writeRawValue

- 概要: 生の値を書き込む
- 引数: String text, int offset, int len
- 例外: IOException

## メソッド: writeBinary

- 概要: バイナリデータを書き込む
- 引数: Base64Variant b64variant, InputStream data, int dataLength
- 戻り値: int
- 例外: IOException

## メソッド: writeObject

- 概要: オブジェクトを書き込む
- 引数: Object value
- 例外: IOException

## メソッド: writeTree

- 概要: ツリーを書き込む
- 引数: TreeNode rootNode
- 例外: IOException

## メソッド: flush

- 概要: バッファをフラッシュする
- 例外: IOException

## メソッド: close

- 概要: クローズする
- 例外: IOException

## メソッド: isClosed

- 概要: クローズされているかどうかを返す
- 戻り値: boolean

## メソッド: _releaseBuffers

- 概要: 保持しているバッファを解放する

## メソッド: _verifyValueWrite

- 概要: 値の書き込みが可能かどうかを検証する
- 引数: String typeMsg
- 例外: IOException

## メソッド: _constructDefaultPrettyPrinter

- 概要: デフォルトのPrettyPrinterを生成する
- 戻り値: PrettyPrinter

## メソッド: _asString

- 概要: BigDecimalをStringに変換する
- 引数: BigDecimal value
- 戻り値: String
- 例外: IOException

## メソッド: _decodeSurrogate

- 概要: サロゲートペアをデコードする
- 引数: int surr1, int surr2
- 戻り値: int
- 例外: IOException

## メソッド: _checkRangeBoundsForByteArray

- 概要: byteArrayの範囲をチェックする
- 引数: byte[] data, int offset, int len
- 例外: IOException

## メソッド: _checkRangeBoundsForCharArray

- 概要: charArrayの範囲をチェックする
- 引数: char[] data, int offset, int len
- 例外: IOException

## メソッド: _checkRangeBoundsForString

- 概要: Stringの範囲をチェックする
- 引数: String data, int offset, int len
- 例外: IOException

---
## com.fasterxml.jackson.core.base.**package-info**

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/package-info.java

### クラス仕様書

#### com.fasterxml.jackson.core.base パッケージ

このパッケージには、具体的なパーサーとジェネレーターの実装で使用される基本クラスが含まれています。これらのクラスには、JSONや入力の抽象化（バイト対文字など）に特化しない機能が含まれています。ほとんどのフォーマットはこれらのクラスを拡張しますが、直接 com.fasterxml.jackson.core.JsonParser または com.fasterxml.jackson.core.JsonGenerator を拡張することも可能です。

#### クラス一覧

| クラス名 | 説明 |
| --- | --- |
| com.fasterxml.jackson.core.base.ParserBase | パーサーの基本クラス。具体的なパーサーの実装で使用されます。 |
| com.fasterxml.jackson.core.base.GeneratorBase | ジェネレーターの基本クラス。具体的なジェネレーターの実装で使用されます。 |

#### com.fasterxml.jackson.core.base.ParserBase クラス

パーサーの基本クラス。具体的なパーサーの実装で使用されます。

| メンバ名 | 説明 |
| --- | --- |
| parseBooleanValue() | 与えられたトークンをブール値として解析し、その値を返します。 |
| parseNumberValue() | 与えられたトークンを数値として解析し、その値を返します。 |
| parseString() | 与えられたトークンを文字列として解析し、その値を返します。 |
| parseBinary() | 与えられたトークンをバイナリデータとして解析し、その値を返します。 |
| parseArray() | 与えられたトークンを配列として解析し、その値を返します。 |
| parseObject() | 与えられたトークンをオブジェクトとして解析し、その値を返します。 |

#### com.fasterxml.jackson.core.base.GeneratorBase クラス

ジェネレーターの基本クラス。具体的なジェネレーターの実装で使用されます。

| メンバ名 | 説明 |
| --- | --- |
| writeBoolean() | ブール値を書き込みます。 |
| writeNumber() | 数値を書き込みます。 |
| writeString() | 文字列を書き込みます。 |
| writeBinary() | バイナリデータを書き込みます。 |
| writeArray() | 配列を書き込みます。 |
| writeObject() | オブジェクトを書き込みます。 |

---
## com.fasterxml.jackson.core.base.**ParserBase**

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/ParserBase.java

# クラス仕様書

## ParserBaseクラス

### 概要
ParserBaseクラスは、すべてのJackson JsonParserの実装クラスで使用される中間基底クラスです。実際の入力ソースに依存しない、最も一般的な機能を含んでいます。

### 制約条件
なし

### メンバ変数

| メンバ変数 | 型 | 概要 |
| --- | --- | --- |
| _ioContext | IOContext | このリーダーのI/Oコンテキスト。リーダーのバッファ割り当てを処理します。 |
| _streamReadConstraints | StreamReadConstraints | ストリームの読み取り制約。 |
| _closed | boolean | パーサーがクローズされたかどうかを示すフラグ。パーサーが明示的にクローズされたとき、または入力の終わりに達したときに設定されます。 |
| _inputPtr | int | バッファ内の次の利用可能な文字のポインター |
| _inputEnd | int | バッファ内の最後の利用可能な文字の後の文字のインデックス |
| _currInputProcessed | long | 現在のバッファの前に含まれていた文字/バイトの数 |
| _currInputRow | int | 入力バッファ内の現在のポイントの現在の行の場所。1から開始します。 |
| _currInputRowStart | int | 入力バッファ内の現在の行の最初の文字のインデックス。列の位置を計算するために必要です。 |
| _tokenInputTotal | long | 現在のトークンの開始前に読み込まれたバイト/文字の合計数。 |
| _tokenInputRow | int | 現在のトークンの開始行。1から始まります。 |
| _tokenInputCol | int | 現在のトークンの開始列。0から始まります。 |
| _parsingContext | JsonReadContext | 次のトークンが解析されるコンテキストの情報（ルート、配列、オブジェクト） |
| _nextToken | JsonToken | 現在のトークンの次のトークンに関連するセカンダリトークン。そのタイプが既知の場合に使用されます。 |
| _textBuffer | TextBuffer | String値の内容を含むバッファ。必要に応じてフィールド名を含みます。 |
| _nameCopyBuffer | char[] | フィールド名が{@link #getTextCharacters}メソッドを使用してアクセスされる場合に必要な一時バッファ |
| _nameCopied | boolean | フィールド名が名前コピーバッファから利用可能かどうかを示すフラグ |
| _byteArrayBuilder | ByteArrayBuilder | 'getBinaryValue'が呼び出された場合に必要なByteArrayBuilder。その場合、以降のコンテンツで再利用することができます。 |
| _binaryValue | byte[] | 現在のイベントの期間中にデコードされたバイナリーデータを保持します。 |
| _numTypesValid | int | 現在のタイプのために計算された数値表現を示すビットフィールド |
| _numberInt | int | 最初のプリミティブ |
| _numberLong | long | 最初のプリミティブ |
| _numberFloat | float | 最初のプリミティブ |
| _numberDouble | double | 最初のプリミティブ |
| _numberBigInt | BigInteger | オブジェクトタイプ |
| _numberBigDecimal | BigDecimal | オブジェクトタイプ |
| _numberString | String | 怠惰なパーシングの場合に入力からキャプチャされたテキストの数値表現 |
| _numberNegative | boolean | 数値値が負の値を持つかどうかを示すフラグ。すなわち、そのテキスト表現がマイナス文字で始まるかどうか。 |
| _intLength | int | 数値の整数部分の長さ（文字数） |
| _fractLength | int | 小数部分の長さ（小数点や指数を含まない） |
| _expLength | int | 数値の指数部分の長さ（'e'マーカーや符号を含まず、単に数字） |


---
## com.fasterxml.jackson.core.base.**ParserBase** [2]

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/ParserBase.java

# クラス仕様書

## getParsingContext
- メソッドの説明: 現在のトークンのパースコンテキストを取得します。
- メソッドの戻り値の型: JsonReadContext
- メソッドのアクセス修飾子: public
- メソッドのオーバーライド: あり
- メソッドの実装内容:
```java
public JsonReadContext getParsingContext() {
    return _parsingContext;
}
```

## getTokenLocation
- メソッドの説明: 現在のトークンの開始位置を返します。
- メソッドの戻り値の型: JsonLocation
- メソッドのアクセス修飾子: public
- メソッドのオーバーライド: あり
- メソッドの実装内容:
```java
public JsonLocation getTokenLocation() {
    return new JsonLocation(_contentReference(),
            -1L, getTokenCharacterOffset(), // bytes, chars
            getTokenLineNr(),
            getTokenColumnNr());
}
```

## getCurrentLocation
- メソッドの説明: 最後に処理された文字の位置を返します。
- メソッドの戻り値の型: JsonLocation
- メソッドのアクセス修飾子: public
- メソッドのオーバーライド: あり
- メソッドの実装内容:
```java
public JsonLocation getCurrentLocation() {
    int col = _inputPtr - _currInputRowStart + 1; // 1-based
    return new JsonLocation(_contentReference(),
            -1L, _currInputProcessed + _inputPtr, // bytes, chars
            _currInputRow, col);
}
```

## hasTextCharacters
- メソッドの説明: テキスト文字列を持っているかどうかを返します。
- メソッドの戻り値の型: boolean
- メソッドのアクセス修飾子: public
- メソッドのオーバーライド: あり
- メソッドの実装内容:
```java
public boolean hasTextCharacters() {
    if (_currToken == JsonToken.VALUE_STRING) { return true; } // usually true
    if (_currToken == JsonToken.FIELD_NAME) { return _nameCopied; }
    return false;
}
```

## getBinaryValue
- メソッドの説明: バイナリ値をBase64Variantでエンコードして返します。
- メソッドの戻り値の型: byte[]
- メソッドのアクセス修飾子: public
- メソッドのオーバーライド: あり
- メソッドの実装内容:
```java
public byte[] getBinaryValue(Base64Variant variant) throws IOException {
    if (_binaryValue == null) {
        if (_currToken != JsonToken.VALUE_STRING) {
            _reportError("Current token ("+_currToken+") not VALUE_STRING, can not access as binary");
        }
        ByteArrayBuilder builder = _getByteArrayBuilder();
        _decodeBase64(getText(), builder, variant);
        _binaryValue = builder.toByteArray();
    }
    return _binaryValue;
}
```

## getTokenCharacterOffset
- メソッドの説明: 現在のトークンのオフセット位置を返します。
- メソッドの戻り値の型: long
- メソッドのアクセス修飾子: public
- メソッドの実装内容:
```java
public long getTokenCharacterOffset() {
    return _tokenInputTotal;
}
```

## getTokenLineNr
- メソッドの説明: 現在のトークンの行番号を返します。
- メソッドの戻り値の型: int
- メソッドのアクセス修飾子: public
- メソッドの実装

---
## com.fasterxml.jackson.core.base.**ParserBase** [3]

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/ParserBase.java

# クラス仕様書

## メソッド: getFloatValue
- 概要: パーサーから浮動小数点数の値を取得するメソッド
- 入力: なし
- 出力: float型の値
- 例外: IOException
- メソッド呼び出し:
```java
public float getFloatValue() throws IOException
```
- 処理の流れ:
  1. `_numTypesValid` の値によって処理を分岐する
  2. `_numTypesValid` が `NR_FLOAT` でない場合、`_numTypesValid` の値を `_parseNumericValue` メソッドに渡して数値をパースする
  3. `_numTypesValid` が `NR_FLOAT` でない場合、`convertNumberToFloat` メソッドを呼び出して数値を変換する
  4. `_getNumberFloat` メソッドを呼び出して変換後の数値を取得する

## メソッド: getDoubleValue
- 概要: パーサーから倍精度浮動小数点数の値を取得するメソッド
- 入力: なし
- 出力: double型の値
- 例外: IOException
- メソッド呼び出し:
```java
public double getDoubleValue() throws IOException
```
- 処理の流れ:
  1. `_numTypesValid` の値によって処理を分岐する
  2. `_numTypesValid` が `NR_DOUBLE` でない場合、`_numTypesValid` の値を `_parseNumericValue` メソッドに渡して数値をパースする

---
## com.fasterxml.jackson.core.base.**ParserBase** [4]

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/ParserBase.java

# クラス仕様書

## メンバ

| メソッド名 | 仕様 |
| --- | --- |
| `_convertBigDecimalToBigInteger(BigDecimal bigDec)` | `BigDecimal`を`BigInteger`に変換するメソッド。`bigDec`には変換元の`BigDecimal`を指定する。変換された`BigInteger`を返す。 |
| `_getBigInteger()` | 現在のトークンの値を`BigInteger`として取得するメソッド。変換された`BigInteger`を返す。 |
| `_getBigDecimal()` | 現在のトークンの値を`BigDecimal`として取得するメソッド。変換された`BigDecimal`を返す。 |
| `_getNumberDouble()` | 現在のトークンの値を`double`として取得するメソッド。変換された`double`を返す。 |
| `_getNumberFloat()` | 現在のトークンの値を`float`として取得するメソッド。変換された`float`を返す。 |
| `createChildArrayContext(final int lineNr, final int colNr)` | 配列コンテキストを作成するメソッド。`lineNr`と`colNr`には行番号と列番号を指定する。 |
| `createChildObjectContext(final int lineNr, final int colNr)` | オブジェクトコンテキストを作成するメソッド。`lineNr`と`colNr`には行番号と列番号を指定する。 |
| `_reportMismatchedEndMarker(int actCh, char expCh)` | 不正な終了マーカーが見つかった場合にエラーを報告するメソッド。`actCh`には実際の文字コード、`expCh`には期待される文字を指定する。 |
| `_handleUnrecognizedCharacterEscape(char ch)` | 認

---
## com.fasterxml.jackson.core.base.**ParserMinimalBase**

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/ParserMinimalBase.java

# クラス仕様書

## ParserMinimalBase クラス

`com.fasterxml.jackson.core.base.ParserMinimalBase` クラスは、すべての Jackson JsonParser 実装の基本クラスです。このクラスは、入力の取得方法に依存する特定のフィールドを追加しません。

### フィールド

| フィールド | 型 | 説明 |
| --- | --- | --- |
| INT_TAB | int | タブ文字の Unicode 値 |
| INT_LF | int | 改行文字の Unicode 値 |
| INT_CR | int | 復帰文字の Unicode 値 |
| INT_SPACE | int | スペース文字の Unicode 値 |
| INT_LBRACKET | int | 左角括弧の Unicode 値 |
| INT_RBRACKET | int | 右角括弧の Unicode 値 |
| INT_LCURLY | int | 左波括弧の Unicode 値 |
| INT_RCURLY | int | 右波括弧の Unicode 値 |
| INT_QUOTE | int | 引用符の Unicode 値 |
| INT_APOS | int | アポストロフィの Unicode 値 |
| INT_BACKSLASH | int | バックスラッシュの Unicode 値 |
| INT_SLASH | int | スラッシュの Unicode 値 |
| INT_ASTERISK | int | アスタリスクの Unicode 値 |
| INT_COLON | int | コロンの Unicode 値 |
| INT_COMMA | int | カンマの Unicode 値 |
| INT_HASH | int | ハッシュの Unicode 値 |
| INT_0 | int | 数字 0 の Unicode 値 |
| INT_9 | int | 数字 9 の Unicode 値 |
| INT_MINUS | int | マイナス記号の Unicode 値 |
| INT_PLUS | int | プラス記号の Unicode 値 |
| INT_PERIOD | int | ピリオドの Unicode 値 |
| INT_e | int | 小文字の e の Unicode 値 |
| INT_E | int | 大文字の E の Unicode 値 |
| CHAR_NULL | char | 空文字 |

### メソッド

| メソッド | 戻り値の型 | 説明 |
| --- | --- | --- |
| nextToken() | JsonToken | 次のトークンを読み取ります。 |
| currentToken() | JsonToken | 現在のトークンを返します。 |
| currentTokenId() | int | 現在のトークンの ID を返します。 |
| getCurrentToken() | JsonToken | 現在のトークンを返します。 |
| hasCurrentToken() | boolean | 現在のトークンが存在するかどうかを返します。 |
| hasTokenId(int id) | boolean | 指定したトークン ID のトークンが存在するかどうかを返します。 |
| hasToken(JsonToken t) | boolean | 指定したトークンが存在するかどうかを返します。 |
| isExpectedStartArrayToken() | boolean | 現在のトークンが配列の開始トークンかどうかを返します。 |
| isExpectedStartObjectToken() | boolean | 現在のトークンがオブジェクトの開始トークンかどうかを返します。 |
| isExpectedNumberIntToken() | boolean | 現在のトークンが整数のトークンかどうかを返します。 |
| nextValue() | JsonToken | 次の値トークンを読み取ります。 |
| skipChildren() | JsonParser | 現在のオブジェクトまたは配列の中の子要素をスキップします。 |
| _handleEOF() | void | 現在の入力位置で終了コンテンツが許容可能かどうかを検証するために、サブクラスが実装する必要があるメソッドです。 |
| clearCurrentToken() | void | 現在のトークンをクリアします。 |
| getLastClearedToken() | JsonToken | 最後にクリアされたトークンを返します。 |
| overrideCurrentName(String name) | void | 現在のフィールド名を上書きします。 |
| getText() | String | 現在のトークンのテキストを返します。 |
| getTextCharacters() | char[] | 現在のトークンのテキスト文字列を返します。 |
| hasTextCharacters() | boolean | 現

---
## com.fasterxml.jackson.core.base.**ParserMinimalBase** [2]

ファイルリンク: file:///D:/Java/brain2doc-src/jackson-core-2.16/src/main/java/com/fasterxml/jackson/core/base/ParserMinimalBase.java

# クラス仕様書

## メソッド `getValueAsLong()`

現在のトークンが`VALUE_NUMBER_INT`または`VALUE_NUMBER_FLOAT`である場合は、現在の値を`long`として返します。それ以外の場合はデフォルト値`0L`を返します。

| メソッド名 | `getValueAsLong` |
|---|---|
| 機能概要 | 現在のトークンの値を`long`として取得します。 |
| 引数 | なし |
| 戻り値 | `long`型の値 |
| 例外 | `IOException` |

## メソッド `getValueAsLong(long defaultValue)`

現在のトークンが`VALUE_NUMBER_INT`または`VALUE_NUMBER_FLOAT`である場合は、現在の値を`long`として返します。それ以外の場合はデフォルト値`defaultValue`を返します。

| メソッド名 | `getValueAsLong` |
|---|---|
| 機能概要 | 現在のトークンの値を`long`として取得します。 |
| 引数 | `long defaultValue` - デフォルト値 |
| 戻り値 | `long`型の値 |
| 例外 | `IOException` |

## メソッド `getValueAsDouble(double defaultValue)`

現在のトークンが`VALUE_STRING`、`VALUE_NUMBER_INT`、`VALUE_NUMBER_FLOAT`、`VALUE_TRUE`、`VALUE_FALSE`、`VALUE_NULL`、または`VALUE_EMBEDDED_OBJECT`の場合は、現在の値を`double`として返します。それ以外の場合はデフォルト値`defaultValue`を返します。

| メソッド名 | `getValueAsDouble` |
|---|---|
| 機能概要 | 現在のトークンの値を`double`として取得します。 |
| 引数 | `double defaultValue` - デフォルト値 |
| 戻り値 | `double`型の値 |
| 例外 | `IOException` |

## メソッド `getValueAsString()`

現在のトークンが`VALUE_STRING`の場合は、現在の値を文字列として返します。現在のトークンが`FIELD_NAME`の場合はフィールド名を、`null`またはスカラー値でない場合はデフォルト値`null`を返します。

| メソッド名 | `getValueAsString` |
|---|---|
| 機能概要 | 現在のトークンの値を文字列として取得します。 |
| 引数 | なし |
| 戻り値 | 文字列 |
| 例外 | `IOException` |

## メソッド `getValueAsString(String defaultValue)`

現在のトークンが`VALUE_STRING`の場合は、現在の値を文字列として返します。現在のトークンが`FIELD_NAME`の場合はフィールド名を、`null`またはスカラー値でない場合はデフォルト値`defaultValue`を返します。

| メソッド名 | `getValueAsString` |
|---|---|
| 機能概要 | 現在のトークンの値を文字列として取得します。 |
| 引数 | `String defaultValue` - デフォルト値 |
| 戻り値 | 文字列 |
| 例外 | `IOException` |

## メソッド `_decodeBase64(String str, ByteArrayBuilder builder, Base64Variant b64variant)`

エンコードされたコンテンツがすでに文字列として読み込まれている場合に使用できる、Base64デコードのためのヘルパーメソッドです。

| メソッド名 | `_decodeBase64` |
|---|---|
| 機能概要 | Base64デコードを

---
