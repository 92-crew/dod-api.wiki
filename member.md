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
`POST /api/v1/member/join`
```json
{
  "email": "sample@sample.com",
  "name": "샘플",
  "password": "sample"
}
```
response
```json
200 OK
{
  "email": "sample@sample.com",
  "name": "샘플"
}
```
```json
400 Bad Request
{
  "timestamp": "2021-06-19T16:31:22.058242",
  "status": 400,
  "error": "BAD_REQUEST",
  "message": "이메일의 형태가 아닙니다.",
  "path": "/api/v1/member/join",
  "errors": [
    {
      "codes": [
        "Email.memberLoginCondition.email",
        "Email.email",
        "Email.java.lang.String",
        "Email"
      ],
      "arguments": [
        {
          "codes": [
            "memberLoginCondition.email",
            "email"
          ],
      ...
```

## 중복 email 조회
request
`GET /api/v1/member/check/duplicate?email=sample@sample.com`
response
```json
200 OK
true // or false
```

## 로그인
request
`POST /api/v1/member/login`
```json
{
  "email": "sample@sample.com",
  "password": "sample"
}
```
response
```json
200 OK
{
  "id": 1,
  "email": "sample@sample.com",
  "name": "샘플"
}
```
```json
500 Internal Server Error
{
  "timestamp": "2021-06-19T16:31:22.058242",
  "status": 500,
  "error": "INTERNAL_SERVER_ERROR",
  "message": "로그인에 실패하였습니다. 이메일, 비밀번호를 다시 확인해주세요.",
  "path": "/api/v1/member/login"
}
```
