## auth 토큰 등록
request
`POST /api/v1/member/login/sns/token/{venderType:KAKAO|APPLE}`

header `Authorization Bearer 1ab3dsfx...`
```json
{
   true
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

## 로그인 여부 확인
request
`GET /api/v1/member/isLogin?memberId=1`

response
```json
200 OK
{
   true
}
```

## 로그아웃
request
`POST /api/v1/member/logout?memberId=1`

response
```json
200 OK (void)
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