# FormattedLoggerクラス（BricksCore）
## 定義 
     Public Class FormattedLogger
          Inherits Logger

## 説明 
このLoggerは、所定の書式（フォーマット）により成形したメッセージを出力する。

## クラス階層 
- [Logger](Logging.Logger)
     - <b>FormattedLogger</b> Logging

## クラスメソッド 
- [New](Logger#New) - コンストラクタ

## プロパティ 
- [OutputLevel](Logger#OutputLevel) - 出力レベルの参照と設定
- [Accessor](Logger#Accessor) - アクセサの参照と設定
- [DefaultFormat](#DefaultFormat) - デフォルトの出力書式
- [LogFormat](#LogFormat) - 現在のインスタンスの出力書式

## メソッド 
- [AddIgnoreClass](#AddIgnoreClass) - ログ出力先の呼び出し元として、無視するクラスを指定する
- [AddIgnoreClassAndParent](#AddIgnoreClassAndParent) - 無視するクラスを指定する

- [Info](Logger#Info) - 「情報」レベルでの出力
- [Detail](Logger#Detail) - 「詳細」レベルでの出力
- [Debug](Logger#Debug) - 「デバッグ」レベルでの出力
- [Warning](Logger#Warning) - 「警告」レベルでの出力
- [Error](Logger#Error) - 「エラー」レベルでの出力
- [Fatal](Logger#Fatal) - 「致命的エラー」レベルでの出力
- [Write](Logger#Write) - レベル指定での出力

## 参照 
- [LogAccessor](Logging.LogAccessor)
