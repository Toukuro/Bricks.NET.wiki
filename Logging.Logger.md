# Logging 名前空間

----
クラス（BricksCore）
## Logger
### 定義 
     Public Class Logger

### 説明 
このLoggerは、シンプルに指定したメッセージのみを出力する。
[OutputLogLevel](#OutputLogLevel) プロパティにより、ログ出力レベルを指定することができ、指定したレベル以上のメッセージを出力する。

設定可能な出力レベルは、列挙型 [OutputLevelEnum](#OutputLevelEnum) で定義している。

### クラス階層 
- <b>Logger</b>
     - [FormattedLogger](Logging.FormattedLogger)

### クラスメソッド 
- [New](#New) - コンストラクタ

### プロパティ 
- [OutputLevel](#OutputLevel) - 出力レベルの参照と設定
- [Accessor](#Accessor) - アクセサの参照と設定

### メソッド 
- [Debug](#Debug) - 「デバッグ」レベルでの出力
- [Detail](#Detail) - 「詳細」レベルでの出力
- [Error](#Error) - 「エラー」レベルでの出力
- [Fatal](#Fatal) - 「致命的エラー」レベルでの出力
- [Info](#Info) - 「情報」レベルでの出力
- [Warning](#Warning) - 「警告」レベルでの出力
- [Write](#Write) - レベル指定での出力

### 参照 
- [LogAccessor](Logging.LogAccessor)

----
列挙体
## OutputLevelEnum
### 定義 
     Public Enum OutputLevelEnum

### 説明 
以下のログ出力レベルを定義する。（括弧内は割り当て値）

- All (0) - すべて出力
- Debug (1) - デバッグ
- Detail (2) - 詳細
- Info (3) - 情報
- Warning (4) - 警告
- Error (5) - エラー
- Fatal (6) - 致命的エラー
- None (9) - 出力なし

Writeメソッド以外はこの定数を伴ってログメッセージの出力が行われる。
[OutputLevel](#OutputLevel) プロパティ指定した値未満のレベルは出力されない。

----
コンストラクタ
## New
### 定義 
     Public Sub New()
     Public Sub New(iLogAccessor As LogAccessor)

### パラメータ 
- iLogAccessor - ログ出力先となるアクセサを指定する

### 説明 
１つ目の書式の場合、アクセサとしてNullAccessorを利用する。よってこの場合はなんらログ出力を行わない。
２つ目の書式の場合、指定されたアクセサを利用して、ログの出力を行う。出力先はアクセサの実装による。

----
プロパティ
## OutputLevel
### 定義 
     Public Property OutputLevel As OutputLevelEnum = OutputLevelEnum.All

### 説明 
ログ出力レベルの取得および設定を行う

----
プロパティ
## Accessor
### 定義 
     Public Property Accessor As LogAccessor

### 説明 
ログ出力アクセサの取得および設定を行う

----
メソッド
## Info
### 定義 
     Public Overridable Sub Info(iMsgFormat As String, ParamArray iData() As Object)
     Public Overridable Sub Info(iMessage As String, iException As Exception)

### パラメータ 
- iMsgFormat - ログメッセージ（データ埋め込み可能）
- iMessage - ログメッセージ
- iData - 埋め込みデータ
- iException - 例外オブジェクト

### 説明 
「情報」レベルでの出力を行う

----
メソッド
## Detail
### 定義 
     Public Overridable Sub Detail(iMsgFormat As String, ParamArray iData() As Object)
     Public Overridable Sub Detail(iMessage As String, iException As Exception)

### パラメータ 
- iMsgFormat - ログメッセージ（データ埋め込み可能）
- iMessage - ログメッセージ
- iData - 埋め込みデータ
- iException - 例外オブジェクト

### 説明 
「詳細」レベルでの出力を行う

----
メソッド
## Debug
### 定義 
     Public Overridable Sub Debug(iMsgFormat As String, ParamArray iData() As Object)
     Public Overridable Sub Debug(iMessage As String, iException As Exception)

### パラメータ 
- iMsgFormat - ログメッセージ（データ埋め込み可能）
- iMessage - ログメッセージ
- iData - 埋め込みデータ
- iException - 例外オブジェクト

### 説明 
「デバッグ」レベルでの出力を行う

----
メソッド
## Warning
### 定義 
     Public Overridable Sub Warning(iMsgFormat As String, ParamArray iData() As Object)
     Public Overridable Sub Warning(iMessage As String, iException As Exception)

### パラメータ 
- iMsgFormat - ログメッセージ（データ埋め込み可能）
- iMessage - ログメッセージ
- iData - 埋め込みデータ
- iException - 例外オブジェクト

### 説明 
「警告」レベルでの出力を行う

----
メソッド
## Error
### 定義 
     Public Overridable Sub [Error](iMsgFormat As String, ParamArray iData() As Object)
     Public Overridable Sub [Error](iMessage As String, iException As Exception)

### パラメータ 
- iMsgFormat - ログメッセージ（データ埋め込み可能）
- iMessage - ログメッセージ
- iData - 埋め込みデータ
- iException - 例外オブジェクト

### 説明 
「エラー」レベルでの出力を行う

----
メソッド
## Fatal
### 定義 
     Public Overridable Sub Fatal(iMsgFormat As String, ParamArray iData() As Object)
     Public Overridable Sub Fatal(iMessage As String, iException As Exception)

### パラメータ 
- iMsgFormat - ログメッセージ（データ埋め込み可能）
- iMessage - ログメッセージ
- iData - 埋め込みデータ
- iException - 例外オブジェクト

### 説明 
「致命的エラー」レベルでの出力を行う

----
メソッド
## Write
### 定義 
     Public Overridable Sub Write(iLevel As OutputLevelEnum, iMsgFormat As String, ParamArray iData() As Object
     Public Overridable Sub Write(iLevel As OutputLevelEnum, iMessage As String, iException As Exception)

### パラメータ 
- iLevel - ログ出力レベル
- iMsgFormat - ログメッセージ（データ埋め込み可能）
- iMessage - ログメッセージ
- iData - 埋め込みデータ
- iException - 例外オブジェクト

### 説明 
iLevelで指定したレベルでの出力を行う

----
*convert at 2019-08-17 11:57:17 by MarkdownConverter*
