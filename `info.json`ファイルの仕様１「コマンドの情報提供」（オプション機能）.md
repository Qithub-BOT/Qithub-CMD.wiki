## コマンドの情報を提供する

[「`info.json`」ファイル](Qithub-CMD/wiki/%E3%80%8Cinfo.json%E3%80%8D%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)の簡単な利用例として、バージョン情報やヘルプといった「オプション」の提供があります。

ここで言う「オプション」とは「`@qithub:YourCommand --version`」の「`--version`」オプションなどを指します。

これは「`info.json`」の第１レベル（JSON 配列の第１階層）のキー名がオプション名と同等になります。（「`--<キー名>`」）

主に、ノン・コーディングでクライアントに**コマンドに関する情報を提供する**ために利用します。


例えば、以下の内容の「`info.json`」を「`YourCommand`」ディレクトリ直下に設置すると「`@qithub:YourCommand --version`」トゥートでバージョン情報を返すことができます。

```info.json
{
    "version": "v0.1.0-beta"
}
```

下記記述の場合 `@qithub:YourCommand --help`トゥートをすると「This is my first command.」が返信トゥートされます。

```info.json
{
    "help": "This is my first command."
}
```

`--version` や `--help` に限らず、オリジナルのオプションも指定できます。

下記記述の場合 `@qithub:YourCommand --foo`トゥートをすると「Bar.」が返信トゥートされます。

```info.json
{
    "foo": "Bar."
}
```

これらのオプションの表示方法（レイアウトなど）は、BOT などのコマンドの呼び出し側に依存するため、任意の表示方法（フォーマット）で表示したい場合は、「`info.json`」に含めずにコマンド側（プログラム自身）で実装する必要があります。

### オプションの注意点

注意点として、「`info.json`」内の**オプションが使われた場合は BOT はコマンド自体を実行しません**。