# PUSH通知保存

## 概要

PUSH通知送信時にDBにPUSH通知を保存しておき、後で日レセAPIにより取得できるようにする。

## DB定義

```
create table monpushevent (
  id serial,
  event varchar(256),
  user varchar(256),
  pushed_at timestamp with time_zone,
  data text
);

create index monpushevent_event on monpushevent (event);
create index monpushevent_pushed_at on monpushevent (pushed_at);
```

* id
  * 日レセAPIでは利用しない(デバッグ用)
* event
  * PUSH通知のイベント
* user
  * PUSH通知のイベントを発生させた日レセユーザ
* pushed_at
  * PUSH通知作成(.='送信)時間
* data
  * PUSH通知内容

monpushテーブルはミドルウェアで作成する。

## PUSH通知保存

* monpusheventコマンドまたはPushEvent.soでのPUSH通知保存時にミドルウェアでmonpusheventテーブルに登録する。
* 古いPUSH通知の削除はPUSH通知登録時に自動で行う。