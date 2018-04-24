各 Qithub コマンドは、その**処理結果を Qithub エンコード形式で標準出力**します。

Qithub エンコード前の JSON データは以下のフォーマットになります。

```
{
    "status": "ok",
    "result": "Hello World!"
}
```

|Key名|型|内容|
|:--:|:--:|:---|
|`status`|String|`ok`か、それ以外。<br>正常に処理が行われた場合は`ok`を返す。エラーの場合などは任意。|
|`result`|String|処理結果。エラーの場合は、そのエラー内容。|

実際の出力（Qithub エンコードされた結果）は以下のようになります。

> %7B%22status%22%3A%22ok%22%2C%22result%22%3A%22Hello+World%21%22%7D

