# FormattedLoggerクラス（BricksCore）
## 定義 
     Public Class FormattedLogger
          Inherits Logger

## 説明 
このLoggerは、所定の書式（フォーマット）により成形したメッセージを出力する。

## クラス階層 
- [Logger](Logging.Logger)
     - <b>FormattedLogger</b>

## クラスメソッド 
- [New](Logging.Logger#New) - コンストラクタ

## プロパティ 
- [Accessor](Logging.Logger#Accessor) - アクセサの参照と設定
- [DefaultFormat](#DefaultFormat) - デフォルトの出力書式
- [LogFormat](#LogFormat) - 現在のインスタンスの出力書式
- [OutputLevel](Logging.Logger#OutputLevel) - 出力レベルの参照と設定

## メソッド 
- [AddIgnoreClass](#AddIgnoreClass) - ログ出力先の呼び出し元として、無視するクラスを指定する
- [AddIgnoreClassAndParent](#AddIgnoreClassAndParent) - 無視するクラスを指定する

- [Info](Logging.Logger#Info) - 「情報」レベルでの出力
- [Detail](Logging.Logger#Detail) - 「詳細」レベルでの出力
- [Debug](Logging.Logger#Debug) - 「デバッグ」レベルでの出力
- [Warning](Logging.Logger#Warning) - 「警告」レベルでの出力
- [Error](Logging.Logger#Error) - 「エラー」レベルでの出力
- [Fatal](Logging.Logger#Fatal) - 「致命的エラー」レベルでの出力
- [Write](Logging.Logger#Write) - レベル指定での出力

## 参照 
- [LogAccessor](Logging.LogAccessor)

----
コンストラクタ
# New
## 定義 
     Public Sub New()
     Public Sub New(iLogAccessor As LogAccessor)

## パラメータ 
- iLogAccessor - ログ出力先となるアクセサを指定する

## 説明 
１つ目の書式の場合、アクセサとしてNullAccessorを利用する。よってこの場合はなんらログ出力を行わない。
２つ目の書式の場合、指定されたアクセサを利用して、ログの出力を行う。出力先はアクセサの実装による。

----
プロパティ
# DefaultFormat
## 定義 
     Public Shared Property DefaultFormat As String

## 説明 
デフォルトの出力書式の参照と設定を行う。
以降生成されるインスタンスはこの書式が初期値として設定される。

書式は、特定の情報を出力する中カッコで囲んだキーワードの組み合わせで構成される。
書式には以下のキーワードが指定できる。

- TIMESTAMP - タイムスタンプを出力する
- LOGLEVEL - ログレベルを名称で出力する
- THREADNO - スレッド番号を出力する
- CALLER - ログ出力メソッドの呼び出し元を「クラス名.メソッド名」の形式で出力する
- MESSAGE - メッセージ本文を出力する
- TAB - TAB文字を出力する
- CRLF - 改行文字を出力する

本プロパティでは、以下の書式が初期値として設定されている。

     "{TIMESTAMP} [{LOGLEVEL}] {CALLER} {MESSAGE}"

----
プロパティ
# LogFormat
## 定義 
     Public Property LogFormat As String = _DefaultFormat

## 説明 
インスタンスの出力書式の参照と設定を行う。
書式の設定については、 [DefaultFormat](#DefaultFormat) を参照。

----
メソッド
# AddIgnoreClass
## 定義 
     Public Shared Sub AddIgnoreClass(iType As Type)

## パラメータ 
- iType - 無視する型

## 説明 
CALLERキーワードで呼び出し元を表示する際に、StackTraceの情報をたどって呼び出し元のメソッドを特定する。
その際に、このメソッドで指定したクラスのメソッドは呼び出し元としないようすることができる。

例えば、ログ出力の共通クラスとして本クラスを使用する場合、ラッピングしたクラス名が呼び出し元とならないようすることができる。

----
メソッド
# AddIgnoreClassAndParent
## 定義 
     Public Shared Sub AddIgnoreClassAndParent(iType As Type)

## パラメータ 
- iType - 無視する型

## 説明 
機能的には [AddIgnoreClass](#AddIgnoreClass) と同じだが、指定したクラスからObjectクラス直下の親クラスまでを無視する対象として追加する。

----
*convert at 2019-08-17 11:57:17 by MarkdownConverter* 
