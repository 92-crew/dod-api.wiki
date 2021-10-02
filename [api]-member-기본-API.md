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
400 Bad Request
{
  "timestamp": "2021-06-19T16:31:22.058242",
  "status": 400,
  "error": "BAD_REQUEST",
  "message": "로그인에 실패하였습니다. 이메일, 비밀번호를 다시 확인해주세요.",
  "path": "/api/v1/member/login"
}
```


## 중복 email 조회
request
`GET /api/v1/member/check/duplicate?email=sample@sample.com`
response
```json
200 OK
true // or false
```

## 로그인 여부 확인 (메인페이지 리다이렉트시)
request
`GET /api/v1/member/isLogin?memberId=1`

response
```json
200 OK (로그인상태일때)
{
  "id": 1,
  "email": "sample@sample.com",
  "name": "샘플"
}
```
```
401 Unauthorized
{
  "timestamp": "2021-06-19T16:31:22.058242",
  "status": 401,
  "error": "UNAUTHORIZED",
  "message": "로그인이 필요합니다.",
  "path": "/api/v1/member/isLogin"
}
```

## 로그아웃
request
`POST /api/v1/member/logout?memberId=1`

response
```json
200 OK (void) // 캐시던지.. 로컬설정한거 비우고 로그인화면 리다이렉트
{
}
```
```json
400 Bad Request
{
  "timestamp": "2021-06-19T16:31:22.058242",
  "status": 400,
  "error": "BAD_REQUEST",
  "message": "회원정보가 존재하지 않아 로그아웃에 실패했습니다.",
  "path": "/api/v1/member/logout"
}
```

## 탈퇴
request
`DELETE /api/v1/member/withdraw?memberId=1`

response
```json
200 OK
{
  "id": 1,
  "email": "sample@sample.com",
  "status": "WITHDRAWN",
  "name": "샘플"
}
```
```json
404 Not Found (요청 MemberId null일 경우)
{
  "timestamp": "2021-06-19T16:31:22.058242",
  "status": 404,
  "error": "NOT_FOUND",
  "message": "존재하지 않는 회원정보입니다.",
  "path": "/api/v1/member/withdraw"
}
```
```json
500 Internal Server Error (서버 오류로 DB remove 실패했을때)
{
  "timestamp": "2021-06-19T16:31:22.058242",
  "status": 500,
  "error": "INTERNAL_SERVER_ERROR",
  "message": "시스템 오류로 탈퇴가 불가능합니다.",
  "path": "/api/v1/member/withdraw"
}
```