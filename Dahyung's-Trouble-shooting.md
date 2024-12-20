**Dahyung's Trouble Shooting**

## 1. 404 페이지 미니게임 구현
구글 크롬에서 인터넷 연결이 끊어졌을 때 나오는 공룡게임을 본따서 404 에러페이지에 프로젝트의 마스코트인 감자 캐릭터를 활용해 게임을 구현해보았습니다. 게임을 구현하는 중 키보드 이벤트 중복 발생으로 게임 동작에 오류가 발생하고, 장애물과 캐릭터가 충돌했을 때 판정이 부정확한 현상이 있었습니다.

문제 배경: 키보드 이벤트 중복 발생으로 게임 동작 오륲, 충돌 판정이 정확하지 않음
해결 방법: useCallback으로 이벤트 핸들러를 최적화, addEventListener 사용 시 cleanup 함수로 컴포넌트 언마운트 시 이벤트 리스너 제거. 충돌 판정 로직을 세분화하여 여유 공간 추가
```js
useEffect(() => {
  window.addEventListener("keydown", handleKeyPress);
  return () => window.removeEventListener("keydown", handleKeyPress);
}, [jump, gameStarted, gameOver]);
```

