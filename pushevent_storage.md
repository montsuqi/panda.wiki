# PUSH通知保存

## 概要

PUSH通知送信時にDBにPUSH通知を保存しておき、後で日レセAPIにより取得できるようにする。

## DB定義

```
create table monpushevent (
  uuid varchar(37) PRIMARY KEY,
  id int,
  event varchar(128),
  user_ varchar(128),
  pushed_at timestamp with time_zone,
  data varchar(2048);
);

create index monpushevent_uuid on monpushevent (uuid);
create index monpushevent_event on monpushevent (event);
create index monpushevent_user on monpushevent (user_);
create index monpushevent_pushed_at on monpushevent (pushed_at);
create sequence seqmonpushevent;
```

* uuid
    * PUSH通知保存UUID
* id
    * PUSH通知保存ID
* event
    * PUSH通知のイベント
* user_
    * PUSH通知のイベントを発生させた日レセユーザ
* pushed_at
    * PUSH通知作成(.='送信)時間
* data
    * PUSH通知内容

monpushテーブルはミドルウェアで作成する。

## PUSH通知保存

* monpusheventコマンドまたはPushEvent.soでのPUSH通知保存時にミドルウェアでmonpusheventテーブルに登録する。
* 古いPUSH通知の削除はPUSH通知登録時に自動で行う。

## PUSH通知取得API案

### 概要

* POSTメソッド
* API名
  * pusheventget

### リクエスト

```
{
  "event":"accept",
  "user":"orca",
  "start_time":"2018-01-01 00:00",
  "end_time":"2018-01-31 23:59"
}
```

* event
    * イベントによる絞り込み(空白の場合は任意)
* user
    * 日レセユーザによる絞り込み(空白の場合は任意)
* start_time
    * 日時分による絞り込み開始時間(空白の場合は全期間)
    * フォーマットはアプリで定義
* end_time
    * 日時分による絞り込み終了時間(空白の場合は全期間)
    * フォーマットはアプリで定義

### レスポンス

```
[
  {
    "uuid": "70074352-120b-11e8-ac19-d3ededc8428c",
    "id": 1,
    "event":"accept",
    "user":"doctor1",
    "time":"2018-01-01 23:30:02",
    "data": {
      ... PUSH通知内容
    }
  },
  {
    ... 上と同様の内容
  }
]
```