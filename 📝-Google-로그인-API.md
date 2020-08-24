# Google Login API 등록

## [Google API Console 바로가기](https://console.cloud.google.com/home/dashboard?folder=&organizationId=&project=brave-drive-283908)

## ![image](https://lab.ssafy.com/s03-webmobile2-sub2/s03p12a307/wikis/uploads/5d5c7c45f142b2baf49ceaa2eb999b47/image.png)

## 프로젝트 생성후 -> API 및 서비스 -> 사용자 인증정보

## ![image](https://lab.ssafy.com/s03-webmobile2-sub2/s03p12a307/wikis/uploads/8da9f828de09bdb85509006812321e7a/image.png)

## 사용자 인증정보 생성-> OAuth 클라이언트 ID

## ![image](https://lab.ssafy.com/s03-webmobile2-sub2/s03p12a307/wikis/uploads/fe56b70d2330530771492f44545f35c4/image.png)
![image](https://lab.ssafy.com/s03-webmobile2-sub2/s03p12a307/wikis/uploads/83050de4b866a2026b1339dde55619cd/image.png)

# 웹 애플리케이션 선택 후
이름, uri, 리디렉션 uri생성 후 저장!

# Vue에서 Google Login 설치

```
on VSCode
npm install vue-google-oauth2
```

-----

## Vue에서 Google Login 사용

```
// 구글로그인 등록
import GAuth from 'vue-google-oauth2'
Vue.use(GAuth, {clientId: '368553140660-aod20dbfaf14omsnvvpbcr8mugkao6uf.apps.googleusercontent.com',
 scope: 'profile email https://www.googleapis.com/auth/plus.login'})
```

-----

##리턴 파라미터값
![image](https://lab.ssafy.com/s03-webmobile2-sub2/s03p12a307/wikis/uploads/fc2f83fa3e5f4d858269c436cfe08864/image.png)
[Google Sign-in에서 자세히 알아보기](https://developers.google.com/identity/sign-in/web/reference#users)