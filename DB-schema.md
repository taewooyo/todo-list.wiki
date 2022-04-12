## 테이블 스키마

```sql
create table card (
    id bigint not null auto_increment,
    title varchar(500) not null,
    contents varchar(500),
    card_status varchar(20) not null,
    author varchar(10) not null,
    update_datetime timestamp not null default current_timestamp,
    primary key (id)
);

create table activity_log (
    id bigint not null auto_increment,
    activity_log_action varchar(10) not null,
    title varchar(500) not null,
    now_status varchar(20) not null,
    before_status varchar(20),
    create_datetime timestamp not null default current_timestamp,
    primary key (id)
);
```

## 샘플 데이터
```sql
insert into activity_log
    (activity_log_action, title, now_status, before_status) values
    ("ADD", "title1", "TODO", null),
    ("ADD", "title2", "TODO", null),
    ("REMOVE", "title3", "IN_PROGRESS", null),
    ("REMOVE", "title4", "IN_PROGRESS", null),
    ("UPDATE", "title5", "DONE", null),
    ("UPDATE", "title6", "DONE", null),
    ("MOVE", "title7", "TODO", "IN_PROGRESS"),
    ("MOVE", "title8", "IN_PROGRESS", "DONE");

insert into card
    (title, contents, card_status, author) values
    ("title1", "contents1", "TODO", "ANDROID"),
    ("title2", "contents2", "TODO", "ANDROID"),
    ("title3", "contents3", "IN_PROGRESS", "ANDROID"),
    ("title4", "contents4", "IN_PROGRESS", "ANDROID"),
    ("title5", "contents5", "DONE", "ANDROID"),
    ("title6", "contents6", "DONE", "ANDROID");
```