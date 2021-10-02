db SQL

```sql
create table dod_members
(
	memberId bigint auto_increment,
	email varchar(200) not null,
	password varchar(200) not null,
	name varchar(50) null,
	createdAt datetime default CURRENT_TIMESTAMP not null,
	updatedAt datetime default CURRENT_TIMESTAMP not null,
	constraint dod_members_pk
		primary key (memberId)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 comment 'doordie 회원테이블';

create index dod_members_createdAt_index
	on dod_members (createdAt);

create unique index dod_members_email_uindex
	on dod_members (email);

create index dod_members_updatedAt_index
	on dod_members (updatedAt);

```

컬럼 추가 (21.10.02)
```sql
alter table dod_members
	add joinType varchar(50) null;

alter table dod_members
	add status varchar(50) null;

alter table dod_members
	add isLoggedIn tinyint(1) null;

alter table dod_members
	add lastLoggedInAt datetime null;
```
