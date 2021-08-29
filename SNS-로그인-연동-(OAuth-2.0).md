
## OAuth2.0 이란?
OpenID Authentication의 줄임말로서, 말 그대로 인터넷 사용자들이 비밀번호를 제공하지 않고 다른 웹사이트 상의 자신들의 정보로 웹 사이트나 애플리케이션의 접근 권한을 부여할 수 있는 공통적인 수단으로 사용되는, 접근 위임을 위한 개방형 표준입니다.

![oauth 플로우](https://media.vlpt.us/images/devsh/post/7c0829a4-c244-4bd5-b2e2-f9f1ecbba92c/image.png)

- Client: DOD
- Resource Owner: User
- Resource Server: apple, kakao, google, ...

(A) Client 가 Resource Owner 에게 승인을 요청합니다.
>sns 로그인 버튼 클릭 & 접근 동의버튼 or 아이디/비번 입력

(B) Client 는 Resource Owner 의 권한을 나타내는 authorization grant 을 받습니다. 인증 권한 타입은 Client 가 인증을 요청할 때 사용하는 메소드나 Authorization Server 가 지원하는 타입에 의존합니다.
>버튼 누를때 날리는 URL의 grant_type? scope? 파라미터 값

(C) Client 가 권한 부여 서버로 인증하고 갖고 있는 권한 부여를 표시하여 Access token 을 요청합니다.

(D) Authorization Server 가 Client 와 유효한 인증 권한인지 확인하고,
>authorization code + client id/secret

유효한 경우 Access token 을 발급합니다. (Refresh token 을 같이 주기도 함)

(E) Client 가 Resource Server 에서 보호된 리소스를 요청하고
>이름, 이메일 등등 개인정보 주세요.

Resource Server 에 Access token 을 제시하여 인증합니다.
>토큰이라는 방문증을 받았습니다.

(F) Resource Server 가 Access token 의 유효성을 검사하고 유효한 경우 API 요청을 처리합니다.

**생활코딩 OAuth 수업 : https://opentutorials.org/course/3405**


## OAuth 1.0? OAuth 2.0?

OAuth 1.0은 웹 애플리케이션이 아닌 애플리케이션에서는 사용하기 곤란하다는 단점이 있다. 또한 절차가 복잡하여 OAuth 구현 라이브러리를 제작하기 어렵고, 이런저런 복잡한 절차 때문에 Service Provider에게도 연산 부담이 발생한다.

OAuth 2.0은 이러한 단점을 개선한 것이다. OAuth 1.0과 호환성이 없고, 아직 최종안이 발표된 것은 아니지만 여러 인터넷 서비스 기업에서 OAuth 2.0을 사용하고 있다.

OAuth 2.0의 특징은 다음과 같다.

- 웹 애플리케이션이 아닌 애플리케이션 지원 강화
- 암호화가 필요 없음 HTTPS를 사용하고 HMAC을 사용하지 않는다.
- Siganature 단순화 정렬과 URL 인코딩이 필요 없다.
- Access Token 갱신 OAuth 1.0에서 Access Token을 받으면 Access Token을 계속 사용할 수 있었다. 트위터의 경우에는 Access Token을 만료시키지 않는다. OAuth 2.0에서는 보안 강화를 위해 Access Token의 Life-time을 지정할 수 있도록 했다.


출처
- [OAuth 와 춤을 (Naver Developer)](https://d2.naver.com/helloworld/24942)
- [OAuth 2.0 에 대하여](https://velog.io/@devsh/OAuth-2.0-%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC)
- https://deeplify.dev/back-end/spring/oauth2-social-login#%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8

***

## Apple
1. [overview](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_rest_api/authenticating_users_with_sign_in_with_apple)
2. [ios 가이드](https://developer.apple.com/documentation/authenticationservices/implementing_user_authentication_with_sign_in_with_apple)
3. [ios 버튼 가이드](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_js/displaying_sign_in_with_apple_buttons)
4. [버튼 가이드라인](https://appleid.apple.com/signinwithapple/button)
5. [js 가이드](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_js/configuring_your_webpage_for_sign_in_with_apple)



***

dod_members_sns table 추가
- mid
- venderType : APPLE, KAKAO
- venderUserId
- memberStatus : LINKED, CI_MATCHED, UNLINKED

dod_members ci 컬럼 추가

dod_members_login table 추가
- mid
- loginStatus
- loginIp
- lastLoginAt

***

1. token 발급 api
- redirectUrl
- loginType
- appType

2. userInfo 조회 api
- email, phone_number, ci, birthday, birthYear 등 필요정보 추리기

2.1 이용약관 동의 여부 조회
3. vender email 로 탈퇴회원인지 확인 (to-do)

4. 로그인 처리

4.1 회원정보 없다면 가입 처리
- mid + vender UserInfo 테이블에 저장
-- 이름이 없는 경우 default 세팅 or members 에서 이름 사용
- 이메일 중복 체크
- 

4.2 회원정보 있다면 login status update


