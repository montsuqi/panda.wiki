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