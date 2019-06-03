# コンストラクタ
----
## 定義
    Public Sub New()
    Public Sub New(iLogAccessor As LogAccessor)

## 引数
- iLogAccessor - ログ出力先となるアクセサを指定する

## 説明
１つ目の書式の場合、アクセサとしてNullAccessorを利用する。よってこの場合はなんらログ出力を行わない。
２つ目の書式の場合、指定されたアクセサを利用して、ログの出力を行う。出力先はアクセサの実装による。

## 参照
- [LogAccessor](Logging.Logger.LogAccessor)