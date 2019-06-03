# Loggerクラス (BricksCore)
----
## 概要
このLoggerは、シンプルに指定したメッセージのみを出力する。
OutputLogLevelプロパティにより、ログ出力レベルを指定することができ、指定したレベル以上のメッセージを出力する。

#### クラス階層
- <b>Logger</b>  
    - [FormattedLogger](Logging.Logger.FormattedLogger)

## コンストラクタ
- [New](Logging.Logger.New)

## プロパティ
- [OutputLogLevel](Logging.Logger.OutputLogLevel) - ログ出力レベルの参照と設定
- [Accessor](Logging.Logger.Accessor) - ログ出力オブジェクトの参照と設定

## メソッド
- [Info](Logging.Logger.Info) - 「情報」レベルでの出力
- [Detail](Logging.Logger.Detail) - 「詳細」レベルでの出力
- [Debug](Logging.Logger.Debug) - 「デバッグ」レベルでの出力
- [Warning](Logging.Logger.Warning) - 「警告」レベルでの出力
- [Error](Logging.Logger.Error) - 「エラー」レベルでの出力
- [Fatal](Logging.Logger.Fatal) - 「致命的エラー」レベルでの出力
- [Write](Logging.Logger.Write) - 出力レベル指定による出力

## 参照