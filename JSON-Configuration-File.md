JSON ファイルを使用した構成

## 最小構成

```json
"Traceyi": {
  "Tracer": [ { "Listeners": [ "console", "file" ] } ],
  "Listener": {
    "Console": [ { "name": "console" } ],
    "File": [ { "name": "file" } ]
  }
}
```

## Tracer の設定

```json
"Tracer": [
  {
    "Name": "",
    "Filters": "All",
    "Listeners": [ "console" ]
  }
]
```

| 名前          | 必須  | 型       | 初期値 | 説明                                        |
| ------------- | ----- | -------- | ------ | ------------------------------------------- |
| Name          | false | string   | _空白_ | Tracer の名前                                |
| Filters       | false | string   | All    | トレース動作のフィルターを指定                         |
| Listeners     | true  | string[] |        | 登録する Listener の名前を指定                  |

### Filters 項目

列挙型 TraceFilters の値を設定することで、トレース動作のフィルターを設定する

| 名前    | 説明                                     |
| ------- | ---------------------------------------- |
| Trace   | トレース                                  |
| Debug   | デバッグ                                  |
| Info    | 通知                                     |
| Warning | 注意                                     |
| Error   | エラー                                      |
| Critical | 重大                                 |
| Start   | 開始                                     |
| Stop    | 停止                                     |
| Actions | Info, Warning, Error, Critical, Start, Stop |
| All     | すべて                                      |

## Listener の設定

```json
"Listener": {
    "Console": [],
    "File": [],
    "<Custom>": [],
}
```

## Console の設定

コンソール出力リスナーの設定

```json
"Console": [
  {
    "Name": "console",
    "UseLock": true,
    "UseAsync": true,
    "CloseTimeout": "00:00:01",
    "NewLine": "\r\n",
    "Encoding": "UTF-8",
    "UseErrorStream": false,
    "Layout": {
      "Format": "{dateTime:yyyy/MM/dd}{tab}{dateTime:HH:mm:ss.ffff}{tab}{action}{tab}{elapsed:d\\.hh\\:mm\\:ss\\.fffffff}{tab}{operationId}{tab}{activityId}{tab}{threadId}{tab}{processId}{tab}{processName}{tab}{machineName}{tab}{message}"
    }
  }
]
```

| 名前           | 必須  | 型     | 初期値              | 説明                                                 |
| -------------- | ----- | ------ | ------------------- | ---------------------------------------------------- |
| Name           | true  | string |                     | リスナー名称                                             |
| UseLock  | false | bool   | true                | トレース情報を出力する際に排他ロックする場合は true、それ以外は false |
| UseAsync  | false | bool   | true                | トレース情報を非同期出力する場合は true、それ以外は false |
| CloseTimeout  | false | bool   | -1 milliseconds   | 終了処理のタイムアウト値を指定 |
| NewLine        | false | string | Environment.NewLine | 改行文字を指定                                        |
| Encoding       | false | string | UTF-8               | エンコーディングを指定                                        |
| UseErrorStream | false | bool   | false               | 標準エラーストルームに出力する場合は true、それ以外は false         |
| Layout         | false | Layout |                     | 出力レイアウトを指定                                       |

## File の設定

ファイル出力リスナーの設定

```json
"File": [
  {
    "Name": "file",
    "UseLock": true,
    "UseAsync": true,
    "UseMutex": false,
    "KeepFilesOpen": true,
    "CloseTimeout": "00:00:01",
    "NewLine": "\r\n",
    "Encoding": "UTF-8",
    "Path": "",
    "MaxLength": 0,
    "MaxArchiveCount": 10,
    "Layout": {
      "Format": "{dateTime:yyyy/MM/dd}{tab}{dateTime:HH:mm:ss.ffff}{tab}{action}{tab}{elapsed:d\\.hh\\:mm\\:ss\\.fffffff}{tab}{operationId}{tab}{activityId}{tab}{threadId}{tab}{processId}{tab}{processName}{tab}{machineName}{tab}{message}"
    }
  }
]
```

| 名前          | 必須  | 型     | 初期値              | 説明                                                                                       |
| ------------- | ----- | ------ | ------------------- | ------------------------------------------------------------------------------------------ |
| Name          | true  | string |                     | リスナー名称                                                                                   |
| UseLock | false | bool   | false                | トレース情報を出力する際に排他ロックする場合は true、それ以外は false                                       |
| UseAsync  | false | bool   | true                | トレース情報を非同期出力する場合は true、それ以外は false |
| UseMutex  | false | bool   | false                | 複数プロセス（またはリスナー）から同じファイルへ書き込み場合に排他制御する場合は true、それ以外は false |
| KeepFilesOpen  | false | bool   | true      | ファイルを開いたままにする場合は true、それ以外は false、複数プロセス（またはリスナー）から同一ファイルへ書き込む場合に開いたままだと MaxLength 処理ができないため MaxLength > 0 かつ UseMutex = true の場合は false に強制設定 |
| CloseTimeout  | false | bool   | -1 milliseconds   | 終了処理のタイムアウト値を指定 |
| NewLine       | false | string | Environment.NewLine | 改行文字を指定                                                                              |
| Encoding      | false | string | UTF-8               | エンコーディングを指定                                                                              |
| Path          | false | string | _空白_              | ファイルパスを指定</br>空白の場合は <実行パス>\<実行アプリケーション名>.log に出力</br>ファイル名にレイアウト書式の指定可 |
| MaxLength     | false | long   | 0                   | ファイルの最大バイトサイズ</br>このサイズを超えるときに新しいファイルが作成され、作成済みのファイルに連番が振られる                  |
| MaxArchiveCount  | false | int   | 10              | 最大アーカイブ数、0 以下の場合はアーカイブしない、アーカイブファイルには連番が振られる |
| LeaveFiles    | false | bool   | false               | ファイルの最大バイト数を超えたファイルを残す場合は true、それ以外は false                                       |
| Layout        | false | Layout |                     | 出力レイアウトを指定                                                                             |

## レイアウト

Layout.Format や File.Path に出力する項目と書式を指定

### 書式設定

型に応じた書式設定が可能

```json
"{dateTime:yyyy/MM/dd HH:mm:ss.ffff}"
"{action:D}"
"{elapsed:d\\.hh\\:mm\\:ss\\.fffffff}"
```

### カスタム書式設定

```json
"{[項目名]|[埋め文字],[最大文字数]:[文字寄せ（L:左寄せ R:右寄せ）]}"

"{message|_, 20:R}"
"{threadId, 4:D4|_, 8:L}"
```

- 項目の最大文字数の指定と文字埋めが可能
- 標準書式設定と組み合わせての設定可能
- [埋め文字]を指定しないときは空白（' '）が入る
- 左右文字寄せが可能

### レイアウト項目

#### Layout.Format

```json
// 初期値
Layout: {
  "Format": "{dateTime:yyyy/MM/dd}{tab}{dateTime:HH:mm:ss.ffff}{tab}{action}{tab}{elapsed:d\\.hh\\:mm\\:ss\\.fffffff}{tab}{operationId}{tab}{activityId}{tab}{threadId}{tab}{processId}{tab}{processName}{tab}{machineName}{tab}{message}"
}
```

|name|型|説明|
|-|-|-|
|tab| タブ | '\t' |
| {newLine}     | 改行 | NewLine 要素で指定された改行文字 |
| {dateTime}    | DateTime     ||
| {action}      | TraceAction ||
| {elapsed}     | TimeSpan     ||
| {message}     | Object ||
| {activityId}  | Object ||
| {operationId} | Object ||
| {threadId}    | int ||
| {processId}   | int ||
| {processName} | string ||
| {machineName} | string ||
| {eventId} | int | ILogger で使用可 |
| {eventName} | string | ILogger で使用可 |
| {scopeNumber} | int| スコープ番号 |
| {scopeId} | string | スコープ識別子 |
| {parentId} | string | 親スコープ識別子 |

#### File.Path

```json
// 例
"File": [
  {
    "Path": "app_{dateTime:yyyyMMdd}_{threadId}_{processId}_{processName}_{machineName}.log",
  }
]
```

| name | 型 | 説明 |
| -| - | - |
| dateTime | DateTime |
| threadId | int |
| processId | int |
| processName | string |
| machineName | string |

## カスタムリスナーの設定

独自リスナーを設定することができる

```json
"Traceyi": {
  "Tracer": [ { "Listeners": [ "custom" ] } ],
  "Listener": {
    "Custom": [ { "name": "custom" } ]
  }
}
```
