# Siwoon's Role




**UI/UX 📱**
### 프로젝트 디자인 기획 및 구현
* 프로젝트 전체 UI 디자인 기획 및 제작
  * Font 지정 / 컨셉 color 지정 / 레이아웃 구성 / 콘텐츠 구성 / Figma 제작 / 이미지 소스 수집 및 적용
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


### 홈 (무한 스크롤 기능)
  * 사용자가 스크롤을 내리면 loaderRef가 참조하는 요소가 화면에 보이기 시작
  * 이 요소가 viewport에 10% 이상 보이면 loadNextComponent 함수가 실행
  * 새로운 Point banner가 배열에 추가되고 화면에 렌더링


### 로그인/로그아웃 기능
  * Vaildaion 설정 ( 메일 주소의 형식이 유효하지 않거나 입력창이 비어있는 경우에는, 각 입력창 하단에 경고)
  * API 연동

### 회원가입 기능 
  * Vaildaion 설정 ( 메일 주소의 형식이 유효하지 않는경우 , 이미 가입된 이메일일 경우, 비밀번호가 8자 미만일 경우, 입력창이 비어있는 경우 경고 메세지)
  * API 연동


### Firebase 초기 연동
  * 로그인 , 로그아웃 auth 기능

### Redux
  * 로그인 상태를 true / false 값으로 상태 저장 하여 로그인 시 true , 로그아웃시 false로 변경하고 Local Storage 를 삭제
  * Redux Persist 를 사용하여 로그인 상태 Local Storage 에 저장

### 챗봇 기능 구현
  * Markedowon 형식 응답 데이터를 Marked pakage를 사용하여 Parsing
  * 출처 삭제 , 질문자의 기본 상태를 고려한 Prompt를 구성하여 Query String 을 통해 전송
  * 응답 지연 시 로딩 상태를 확인하여 '답변중' 메세지 , 응답 후 메세지 변경
  * 응답 실패 시 error 메세지 , 에러메세지 삭제 버튼 구현
  * API 연동

### 복습노트 기능 구현
* 유저의 review 데이터를 불러와 Bookmark의 상태를 확인하여 틀린문제와 북마크탭에 각각 문제리스트를 랜더링
* 문제를 클릭하면 클릭한 문제의 id와 quiz data 를 매칭시켜 우측에 , 퀴즈를 생성
* 생성된 퀴즈를 풀었을때 quiz data를 확인하여 정답인지 오답인지 확인하고 화면에 정답여부를 보여주는 기능
* 틀린문제 tab에서 퀴즈를 풀었을때 정답인 경우 해당 문제삭제 여부를 묻는 모달창을 띄워주며 "예" 버튼 클릭시 해당 문제가 삭제되는 기능
* 문제의 Bookmark 상태를 확인하여 true인경우 핑크색 , false 인경우 회색으로 보여주는 기능
* 회색인 Bookmark 클릭시 북마크가 추가되고 화면 새로고침 , 핑크색인 Bookmark 클릭시 북마크 삭제여부를 묻는 모달창을 띄워주며 "예" 버튼 클릭시 북마크가 삭제되는 기능 

### 마이페이지
* API 연동
* 유저의 lear Data를 활용하여 User의 현황을 동적으로 랜더링
* 유저의 Clear Data와 전체 level 활용하여 원형 progress bar 통해 진척도 확인가능한 기능 
* 유저의 Clear Data와 전체 전체 Stage와 총 level 갯수를 비교하여 한 스테이지의 모든 레벨을 클리어했을때 스탬프 추가 기능
* 회원탈퇴 버튼 클릭시 회원탈퇴 여부를 묻는 모달창을 띄워주며 "예" 버튼 클릭시 회원탈퇴가 진행되는 기능

** 그 외 **

### 배포
* GCP VM 활용한 FRONT SERVER 제작 및 배포 작업 

### Protected Route
* Redux Store에서 로그인 상태와 현재 URL을 확인하여 로그인이 되지 않은경우 Login page로 리다이렉트 하는 기능
* Redux Store에서 로그인 상태와 현재 URL을 확인하여 로그인 상태인 경우 mainpage로 리다이렉트 하는 기능

