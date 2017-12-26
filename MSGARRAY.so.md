# JSON,XML入出力ライブラリ MSGARRAY.so

## 概要

MSGARRAY.soはpandaのDBレイヤーのXMLまたはJSONの入出力ライブラリである。

1. BLOBオブジェクトを読み込み、XML、JSONとして解釈してValueStructへ展開する。
2. ValueStructからXML、JSONを作成しBLOBオブジェクトとして出力する。

MSGARRAY.soは配列からの複数レコードの入出力を想定している。
MSGREAD関数、MSGWRITE関数を繰り返すことで複数レコードの読み書きが可能である。

* 読み込み手順
    1. MSGOPEN  
    2. MSGREAD  1レコード目の読み込み
    3. MSGREAD  2レコード目の読み込み
    4. MSGREAD  3レコード目の読み込み
    5. MSGCLOSE

* 書き込み
    1. MSGOPEN
    2. MSGWRITE 1レコード目書き込み
    3. MSGWRITE 2レコード目書き込み
    4. MSGWRITE 3レコード目書き込み
    5. MSGCLOSE

## 関数

### MSGOPEN

レコード定義体のmode領域で読み込みモードか書き込みモードかを指定する。
読み込みモードの場合、BLOBオブジェクトからの読み込みを行い、XML、JSONのパースを行う。
書き込みモードの場合、空のコンテキストを作成する。

### MSGREAD

XML、JSONコンテキストからの1レコード読み込みを行う。配列のインデックスは自動でインクリメントされる。
配列の終端になった場合、MCP_EOFを返却する。

### MSGWRITE

XML、JSONコンテキストに1レコードの書き込みを行う。

### MSGUNESCAPE

コンテキスト中のstring要素中のエスケープされたXML、JSON文字列をXML、JSONの子要素として展開する。
JSONコンテキストのみ実装。XMLコンテキストの場合は展開されずそのままとなる。


以下のようにエスケープされたJSON文字列("data"部分)を展開する。

```
{
  "event":"test",
  "data":"{\"foo\":\"bar\"}" ... エスケープされたJSON文字列
}
```


```
{
  "event":"test",
  "data": {
    "foo":"bar"
  }
} 
```

### MSGCLOSE

読み込みモードの場合はXML、JSONコンテキストの破棄を行う。
書き込みモードの場合はBLOBオブジェクトへの書き込みを行う。

## DB定義体仕様

* 予約領域(名前:型)
  * object:object
    * 読み書きに使用するBLOB
  * content_type:varchar()
    * XMLかJSONかをmimeで指定する
      * application/xml or application/json
  * data:record
    * このレコード以下に任意領域を定義する

* 任意領域で使える型
  * int
  * char
  * varchar
  * float
  * number
  * bool
  * record
  * array

定義体の例を以下に示す。

```
msg {
    object          object;            # 予約
    context         int;               # 予約
    content_type    varchar(64);       # 予約

    data {                             # 予約
        c1      char(128);             # 以下、任意領域
        a1      int[3];
        a2 {
            a2c1       char(128);
        }[3];
    };
};
```

### 出力形式仕様

#### XML

```
<msg type= "array">
  <msg_child type="record">
    <c1 type="string">c1</c1>
    <a1 type="array">
      <a1_child type="int">0</a1_child>
      <a1_child type="int">0</a1_child>
      <a1_child type="int">0</a1_child>
    </a1>
    <a2 type="array">
      <a2_child type="record">
        <a2c1 type="string">a2c1</a2c1>
      </a2_child>
      <a2_child type="record">
        <a2c1 type="string">a2c1</a2c1>
      </a2_child>
      <a2_child type="record">
        <a2c1 type="string">a2c1</a2c1>
      </a2_child>
    </a2>
  </msg_child>
</msg>
```

#### JSON

```
[
  {
    "c1":"c1",
    "a1":[0,0,0],
    "a2":[
      {"a2c1":"a2c1"},
      {"a2c1":"a2c1"},
      {"a2c1":"a2c1"}
    ]
  }
]
```