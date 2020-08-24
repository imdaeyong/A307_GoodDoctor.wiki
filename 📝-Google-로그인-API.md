# Google Login API 등록

## [Google API Console 바로가기](https://console.cloud.google.com/home/dashboard?folder=&organizationId=&project=brave-drive-283908)

## ![image](https://user-images.githubusercontent.com/45128072/91005742-944b8b00-e612-11ea-8d80-70d5eb15515d.png)

## 프로젝트 생성후 -> API 및 서비스 -> 사용자 인증정보
![image](https://user-images.githubusercontent.com/45128072/91005747-97467b80-e612-11ea-8e94-9a68755cbf2b.png)


## 사용자 인증정보 생성-> OAuth 클라이언트 ID

![image](https://user-images.githubusercontent.com/45128072/91005748-9a416c00-e612-11ea-83a7-718d2683a408.png)
![image](https://user-images.githubusercontent.com/45128072/91005754-9ca3c600-e612-11ea-801a-96721f1e55cd.png)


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
![image](https://user-images.githubusercontent.com/45128072/91005761-a0374d00-e612-11ea-98ab-5c4eec29838c.png)

[Google Sign-in에서 자세히 알아보기](https://developers.google.com/identity/sign-in/web/reference#users)