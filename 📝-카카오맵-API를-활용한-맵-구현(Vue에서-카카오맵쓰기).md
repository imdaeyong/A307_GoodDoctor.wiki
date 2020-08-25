### 완성된 맵 구현 화면
![image](https://user-images.githubusercontent.com/45128072/91041466-148de280-e64b-11ea-9452-e8907cebb488.png)

---
## 1. 카카오맵 API 생성 및 도메인 추가
구글링해서 대충 카카오 API를 생성후 도메인을 추가해준다
![image](https://user-images.githubusercontent.com/45128072/91041357-db557280-e64a-11ea-9921-9b4c18afcaf7.png)
---

## 2. index.html에 script 추가
![image](https://user-images.githubusercontent.com/45128072/91041663-63d41300-e64b-11ea-9cd1-436bf5ff5a3c.png)
---

## 3. 구현할 vue 페이지에 맵 넣을곳 생성
![image](https://user-images.githubusercontent.com/45128072/91041745-836b3b80-e64b-11ea-8464-8c7c8a0f218e.png)
### 위에 fixed는 맵을 고정시키기위해서 넣었음(스크롤해도 맵위치는 그대로)
---

## 4. script부분 선언
![image](https://user-images.githubusercontent.com/45128072/91041903-d34a0280-e64b-11ea-9ff9-909367f8bde3.png)

### data
map => 맵을 전역변수로 쓰기위해 선언(리스트나 페이징 등 다른 곳과 연동)
hospitalLoc => 병원 데이터를 10개씩(페이징 단위) 저장할 배열 생성
pageLimit => 페이징 단위
markers => 현재 맵에 띄울 마커 10개를 전역변수로 사용하기 위해 선언(map과 같은 이유)
infowindows => 맵에 마커에 마우스를 올렸을시 뜨는 인포윈도우 10개 전역변수로 사용 (map과 같은 이유)

### watch
현재 페이지의 주소가 변화가 생길때마다 axios문과 맵 새로 호출 (페이지의 주소가 바뀐다? => 페이징에서 페이지를 바꿔줬을경우)

## 5. mounted부분
![image](https://user-images.githubusercontent.com/45128072/91042448-b95cef80-e64c-11ea-9ce5-831e5b05f9ea.png)

### 28~ 38L
카카오맵을 쓸때 일반적으로 쓰는 방식, 맵이 안 열려있는 페이지에서 맵이 있는 페이지로 이동시 새로 생성 or 맵이 열려있는 페이지간에 이동하거나 페이지만 변경될때는 열려있는 맵만 호출

### 39L - subscribe
말그대로 구독, store에 있는 mutation이 변경될때마다 함수 호출!

### 40L - mutation중에서도 addHospitalHover가 호출되었을시(이 mutation은 맵 왼쪽에 있는 리스트에 마우스를 댈시 호출됨)

### 41~ 43L -



