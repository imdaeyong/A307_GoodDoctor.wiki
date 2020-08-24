# AccountController

| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `DELETE` | /account | /:uid | 회원탈퇴 |
| `POST` | /account | X | 굿닥터 회원가입 |
| `POST` | /account/gooddoc | /:email&:password | 굿닥터 로그인 |
| `POST` | /account/kakao | X | 카카오 회원가입 |
| `POST` | /account/google | X | 구글 회원가입 |
| `POST` | /email | X | 이메일 인증 |
| `POST` | /pwd | /:email | 비밀번호 찾기 |
| `PUT` | /profile | X | 프로필사진 변경 |
| `PUT` | /pwd | /:email&:password | 비밀번호 변경 |


# FeedController

| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /feeds | /:userId&:limit&:word | 메인+검색 피드 Infinite Loading |
| `GET` | /feeds/hospital | /:userId&:id | 병원아이디로 관련된 피드들 가져오기 |
| `GET` | /feeds/write | /:userId&:limit | 리뷰쓰기 화면에서 userId의 피드를 Infinite Loading |
| `PUT` | /feeds | X | 피드 작성하기 |
| `PUT` | /feeds/like | /:userId&:feedId | 좋아요 값 업데이트 |

# CommentController

| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /comments | /:comment | 댓글 등록하기 |
| `GET` | /comments | /:feedId | 댓글 가져오기 |


# HospitalController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /hospitals | /:limit&:offset&:subject&:sido&:gu&:word | 검색된 병원에 해당하는 offset, limit 병원정보 |
| `GET` | /hospitals | /:id | 병원 상세정보 보기 |
| `GET` | /hospitals/count | /:subejct&:sido&:gu&:word | 검색된 병원의 전체수를 반환 |


# QRController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /qr | /:hospitalId | QR코드 입력 시 페이지 리다이렉트 -> 로그인여부 확인 |
| `POST` | /qr | X | 로그인이 필요할 경우, 로그인 동작해주고 피드 추가 |

## Swagger
https://i3a307.p.ssafy.io:8080/swagger-ui.html