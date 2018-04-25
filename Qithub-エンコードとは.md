## Qithub エンコードについて

Qithub エンコードは **URL エンコードされた JSON データの文字列**（UTF-8）です。

Qithub では、このエンコード方式でコマンド間のデータの送受を行います。

### Qithub エンコードの例

例えば、JSON データを Qithub エンコードすると以下のようになります。

#### コマンドの引数に渡したい JSON データ

```sample.json
{
    "name_app": "Hello World",
    "authors": [
        "KEINOS",
        "hidao80"
    ],
    "default": {
        "lang_program": "php"
    }
}
```

#### Qithub エンコードされたデータ

以下の文字列が、コマンドの第１引数に渡されます。

> %7B%22name_app%22%3A%22Hello+World%22%2C%22authors%22%3A%5B%22KEINOS%22%2C%22hidao80%22%5D%2C%22default%22%3A%7B%22lang_program%22%3A%22php%22%7D%7D

### サンプル・プログラム

Qithub エンコードとデコードを行うサンプル・プログラムは以下をご覧ください。

- [PHP](https://paiza.io/projects/osETb9DnQmv14h6XHFoHLQ) @ Paiza.IO

## このエンコード方式を使う理由

いささか独特ですが、以下の理由から I/O におけるデータの（受信と結果出力の）仕様をシンプルにするために、この方法を採用しています。

- 文字化けなどを心配しなくて良い
- １つの文字列で受け取れる
- 受け取る時点で文字列のエスケープなどを考えなくて良い
- テスト時にテストデータや結果を文字列単位で動作テストできる

## Qithub エンコードする JSON の内容

このエンコード方法自体は JSON データ、UTF-8 であること以外は制定しておらず、**内容に関しては関知しません**。

エンコードする JSON データの構成や内容に関しては各コマンドや呼び出し元の仕様に準拠してください。

そのため、[Qithub(bot)](https://qiitadon.com/@qithub) のコマンドとして利用する場合は、[Qithub コマンドのデータ仕様](Qithub-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E5%BC%95%E6%95%B0%EF%BC%88JSON-%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88%EF%BC%89%E3%81%AE%E4%BB%95%E6%A7%98)に準拠する必要があります。
