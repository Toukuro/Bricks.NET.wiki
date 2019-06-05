# LogAccessor クラス (BricksCore)
----
## 定義
    Public MustInherit Class LogAccessor 

----
## 概要
ログメッセージを出力する方法を定義するための、抽象クラス。
必要に応じて、各メソッドをオーバーライドする。

### 階層構造
- <b>LogAccessor</b>
    - [NullAccessor](Logging.NullAccessor)
    - [FileAccessor](Logging.FileAccessor)
    - [FormAccessor](Logging.FormAccessor)

## コンストラクタ
- [New](Logging.LogAccessor.New)

## メソッド
- [Open](Logging.LogAccessor.Open) - 出力先デバイスをオープンする
- [Close](Logging.LogAccessor.Close) - 出力先デバイスをクローズする
- [Write](Logging.LogAccessor.Write) - 出力先デバイスにログメッセージを出力する

## 参照
