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

---
## 회원등록
request
`/api/v1/member/join`
```json
{
  "email": "sample@sample.com",
  "name": "샘플",
  "password": "sample"
}
```

## 중복 email 조회
## 로그인
