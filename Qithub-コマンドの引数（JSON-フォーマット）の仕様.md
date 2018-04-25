本項では、各コマンドが実行時に受け取る引数のフォーマットについて記載しています。

## 基本 JSON フォーマット

Qithub コマンドは、Qithub エンコードされたデータ（URL エンコードされた JSON データ）を第１引数で受け取ります。

以下は、その JSON データの基本フォーマットです。

```
{
    "name_cmd": "＜コマンド名＞",
    "args_cmd": "＜コマンドの引数＞"
}
```

|必須要素（パラメーター）|形式|内容／用途|
|:--:|:---|:---|
|`name_cmd`|文字列|コマンド名|
|`args_cmd`|文字列|コマンドの引数|

各々のコマンドは第１引数で受け取った Qithub エンコード・データをデコードし、`args_cmd` キーの値の内容を元にコマンドの処理を実行します。

処理結果の返り値/戻り値は「[Qithub コマンドの返り値](https://github.com/Qithub-BOT/Qithub-CMD/wiki/Qithub-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E8%BF%94%E3%82%8A%E5%80%A4%EF%BC%88%E5%87%BA%E5%8A%9B%EF%BC%89)」をご覧ください。

## 引数の考え方（主な流れ）

Qithub コマンドを作成／設計するうえで大事なのは、基本的に**トゥートで受け取ることを前提にしてる**ことです。

その際のトゥートによるコマンドのフォーマットは以下の通りです。

    @qithub:<コマンド名>␣<args（トゥートの最後まで）>

### トゥートによるコマンド実行の例

    @qithub:roll-dice 3d6 --emoji=yes
    これはサンプルトゥートです

例えば、上記のようなトゥートを BOT が受け取った場合は、コマンドに渡される引数の値は次のようになります。

#### スクリプトが受け取るデータ

上記トゥートを受け取った BOT が、スクリプトの第１引数に渡す Qithub エンコードされたデータ

> %7B%22name_cmd%22%3A%22dice-roll%22%2C%22args_cmd%22%3A%223d6+--emoji%3Dyes%5Cn%5Cu3053%5Cu308c%5Cu306f%5Cu30b5%5Cu30f3%5Cu30d7%5Cu30eb%5Cu30c8%5Cu30a5%5Cu30fc%5Cu30c8%5Cu3067%5Cu3059%22%7D

#### 受け取ったデータのデコード（JSON データ）

上記 Qithub エンコードデータはデコード（URL デコード）すると以下のような JSON データになります。

```
{
    "name_cmd": "dice-roll",
    "args_cmd": "3d6 --emoji=yes\n\u3053\u308c\u306f\u30b5\u30f3\u30d7\u30eb\u30c8\u30a5\u30fc\u30c8\u3067\u3059"
}
```

PHP の場合のデコードサンプル。

```sample.php
<?php

$data_encode = $argv(1); // 第１引数取得
$data_decode = urldecode($data_encode); // URLデコード
$data_array  = json_decode($data_decode,JSON_OBJECT_AS_ARRAY); // JSON を PHP 配列にデコード

print_r($data_array);
```

`$data_array`の中身は以下のようになります。

```result.php
Array
(
    [name_cmd] => dice-roll
    [args_cmd] => 3d6 --emoji=yes
これはサンプルトゥートです
)
```


## その他のオプション・パラメーター

受け取る JOSN データの `name_cmd` と `args_cmd` は必須要素（パラメーター）ですが、これら以外の要素が渡される場合があります。

1. コマンドが同階層に `info.json` を設置した場合
2. コマンドが `info.json` にてユーザーにリクエストした場合

この `info.json` ファイルを設置することで、より高度なコマンドを作ることができます。

詳しくは『[`info.json` の仕様](https://github.com/Qithub-BOT/Qithub-CMD/wiki/%E3%80%8Cinfo.json%E3%80%8D%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)』をご覧ください。

---

▶︎ 次項『[Qithub コマンドの返り値（出力）](https://github.com/Qithub-BOT/Qithub-CMD/wiki/Qithub-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E8%BF%94%E3%82%8A%E5%80%A4%EF%BC%88%E5%87%BA%E5%8A%9B%EF%BC%89)』