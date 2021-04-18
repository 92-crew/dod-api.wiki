todo table SQL

```sql
create table dod_content.dod_todos
(
	id bigint auto_increment,
	memberId bigint not null,
	title varchar(200) default '' not null,
	status varchar(50) default 'UNRESOLVED' not null,
	dueDate datetime null,
	createdAt datetime default CURRENT_TIMESTAMP not null,
	createdBy varchar(100) not null,
	updatedAt datetime default CURRENT_TIMESTAMP not null,
	updatedBy varchar(100) not null,
	constraint dod_todos_pk
		primary key (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 comment 'doordie 투두리스트';

create index dod_todos_createdAt_index
	on dod_todos (createdAt);

create index dod_todos_memberId_dueDate_index
	on dod_todos (memberId, dueDate);

create index dod_todos_updatedAt_index
	on dod_todos (updatedAt);

```

----
todos 조회
todo 등록
todo 수정
todo 삭제