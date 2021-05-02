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
## todo 리스트 조회
request
```
GET /api/content/v1/todos 
--header 'x-dod-mid: 2'
```
```json
{
}
```
response
```json
200 OK
{
    "contents": [
        {
            "dueDateString": "2021년 04월 26일", // String
            "todos": [
                {
                    "id": 1,
                    "memberId": 2,
                    "title": "할일1",
                    "status": "UNRESOLVED",
                    "dueDate": "2021-04-26" // Date
                }, {
                    "id": 2,
                    "memberId": 2,
                    "title": "할일2",
                    "status": "RESOLVED",
                    "dueDate": "2021-04-26"
                }
            ]
        }, 
        {
            "dueDateString": "2021년 04월 30일",
            "todos": [
                {
                    "id": 3,
                    "memberId": 2,
                    "title": "할일3",
                    "status": "UNRESOLVED",
                    "dueDate": "2021-04-30"
                }, {
                    "id": 4,
                    "memberId": 2,
                    "title": "할일4",
                    "status": "UNRESOLVED",
                    "dueDate": "2021-04-30"
                }
            ]
        }
    ]
}

```
```json
401 Unauthorized
{
   "status": 401,
   "message": "회원정보를 찾을 수 없습니다."
}
```

## todo 단일 조회
request
`GET /api/content/v1/todo/{id}`
response
```json
200 OK
{
     "id": 1,
     "memberId": 2,
     "title": "할일1",
     "status": "UNRESOLVED",
     "dueDate": "2021년 04월 26일"
}
```

## todo 신규 생성
request
```
POST /api/content/v1/todo
--header 'x-dod-mid: 2'
```
```json
{
     "title": "새 할일",
     "status": "UNRESOLVED",
     "dueDate": "2021-04-26"
}
```
response
```json
200 OK
{
     "id": 3,
     "memberId": 2,
     "title": "새 할일",
     "status": "UNRESOLVED",
     "dueDate": "2021-04-26"
}
```

## todo 수정
request
```
PUT /api/content/v1/todo/{id}
```
```json
{
     "title": "새 할일",
     "status": "RESOLVED",
     "dueDate": "2021-04-26"
}
```
response
```json
200 OK
{
     "id": 3,
     "memberId": 2,
     "title": "새 할일",
     "status": "RESOLVED",
     "dueDate": "2021-04-26"
}
```
```json
500 Internal Server Error
{
   "status": 500,
   "message": "할일 조회에 실패했습니다." // 없는 todoId 일 경우
}
```

## todo 제거
request
```
DELETE /api/content/v1/todo/{id}
```
```json
{
}
```
response
```json
200 OK
{
}
```