# 📄 담당 페이지

* study : 학습 라우팅 페이지
* StudyLanding : 학습 랜딩 페이지
* StudyStage : 학습 스테이지 상세 페이지(스테이지 별 레벨 소개)
* StudyContents : 학습 내용 페이지
* StudyFinish : 학습 완료 페이지

# ✨ 담당 페이지 개발 요약

## 1. Study 페이지 라우팅

* react-router 에서 URL 매핑을 부모자식(트리구조)구조로 구현
* React useParams로 세부 페이지 라우팅 구현, 학습 내용을 쉽게 공유하거나 북마크할 수 있게 URL 파라미터를 활용해 라우팅 처리.

## 2. StudyLanding 페이지
* 학습 랜딩 페이지 스타일링 및 마크업

## 3. StudyStage 페이지

* StudyStage 페이지 스타일링 및 마크업

구현 기능

1. React Router의 useParams 사용
2. URL 파라미터에서 stage_id를 받아 사용자가 선택한 스테이지 데이터를 동적으로 렌더링.
3. 서버에서 학습단계 별 완료 여부(clear 상태)를 API 통신으로 받아 학습단계 완료 상태를 표시.
4. Dynamic Import
    * Dynamic Import 기능을 사용하여 스테이지별 학습 데이터를 프론트엔드 서버에서 동적으로 불러옴.
    * 사용자가 특정 스테이지에 진입할 때, 해당 스테이지에 필요한 데이터를 로드하여 메모리 사용을 최적화하고 초기 로딩 시간을 줄임. 데이터 로딩 중 오류가 발생할 경우 예외 처리를 통해 사용자에게 피드백을 제공.

## 4. StudyContents 페이지

* StudyContents 페이지 스타일링 및 마크업
* URL 파라미터에서 stage_id와 levelId를 받아 사용자가 선택한 level 데이터를 동적으로 렌더링.
* Dynamic Import 기능을 사용하여 선택한 레벨의 학습 JSON 데이터를 프론트엔드 서버에서 동적으로 불러옴.
* 조건부 렌더링으로 학습 콘텐츠 구성
* 학습 콘텐츠의 이미지, 코드, 외부 링크 등 다양한 요소를 조건부로 렌더링.
* 불필요한 렌더링을 방지하여 성능 최적화.
* 가독성과 유지보수성을 고려하여 조건부 렌더링을 활용함.

## 5. StudyFinish 페이지

* StudyFinish 페이지 스타일링 및 마크업

## 6. 담당 페이지 반응형 구현

* Styled-Components의 ThemeProvider를 사용해 반응형 UI 구현
* 화면 크기에 따라 동적으로 스타일을 변경, 미디어 쿼리와 글로벌 테마 설정으로 코드의 재사용성을 높이고 스타일 관리 효율성을 개선.

