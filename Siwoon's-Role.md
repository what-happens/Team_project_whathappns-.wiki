# Siwoon's Role


**UI/UX 개선 📱**

### 프로젝트 디자인 기획 및 구현
* 프로젝트 전체 UI 디자인 기획 및 제작
  * Font 지정 / 컨셉 color 지정 / 레이아웃 구성 / 콘텐츠 구성 / Figma 제작

* Markup / Styling 작업:
  * 홈페이지 (무한 스크롤 배너 구현)
  * 로그인 페이지 (반응형)
  * 회원가입 페이지 (반응형)
  * 회원가입 완료 페이지
  * 복습노트 페이지 (반응형)
  * 404 페이지
  * 회원탈퇴 페이지

### 공통 컴포넌트 개발
* Header 컴포넌트
* Footer 컴포넌트
* Loading 페이지 컴포넌트

### 애니메이션 구현
* Keyframe을 활용한 페이지 애니메이션 적용:
  * Quiz 페이지 (Quiz Card , Quiz Result , Quiz Landing ) 
  * Loading 페이지
  * MyPage
  * Study 페이지 ( Study Landing , Study course )

## 기능 구현 ⚙️

### 로그인/로그아웃 기능
  * Vaildaion 설정
  * API 연동

### 회원가입 기능
  * Vaildaion 설정
  * API 연동

### 회원탈퇴 기능
  * API 연동
  * 회원탈퇴 시 logout() 액선 후 persistor.purge() 를 통해 상태 초기화 기능 구현


### Firebase 초기 연동
  * 로그인 , 로그아웃 auth 기능

### Redux
  * Redux store 에 로그인 상태 저장
  * Redux Persist 를 사용하여 로그인 상태 Local Storage 에 저장

### 챗봇 기능 구현
  * Markdown Parsing
  * Prompt 설정
  * 응답지연시 Loading 기능 구현
  * 응답 실패시 error 랜더링 , 삭제 기능 구현
  * API 연동

### 복습노트 기능 구현
* 틀린문제 / 북마크 data를 활용, 문제 리스트 불러오기
* 문제 id와 quiz data id를 활용 , 퀴즈 생성 기능
* 틀린 문제 삭제 기능
* 북마크 추가/삭제 기능
* 문제 정답 및 오답 처리 기능

### 마이페이지
* API 연동
* Clear Data를 활용하여 progress / stamp 추가 기능
* user data 를 활용하여 page 동적 랜더링
