# 🔗 URL 파라미터 사용
학습내용 URL 페이지를 사용자가 즐겨찾기에 저장하거나, 새로운 탭으로 붙여넣기를 했을 경우 보고 있는 페이지가 전달되지 않는 문제가 있었습니다.
학습내용을 페이지에 불러오려면, 사용자가 선택한 stage_id와 level_id가 필요합니다.
데이터를 저장을 유지하기 위해 여러 방법을 고민했습니다.

1. REDUX로 데이터 상태관리하기 (X)   
이 방법은 탭 간 이동시에도 데이터가 유지되지만, 새로운 탭을 열게되면 REDUX 상태가 초기화 된다는 단점이 있습니다.

2. 쿠키 사용 (X)  
쿠키는 서버나 클라우드에 저장하기엔 중요한 데이터가 아니기 때문에 맞지 않습니다.

3. 브라우저 저장소 사용 (X)   
sessionStorage는 페이지를 새로 고침해도 남아있다는 점이 좋았지만, 다른 탭에서 정보 유지가 안됩니다.
localStorage는 다른 탭에서 정보가 공유되지만, 브라우저를 껐다 켜도 남는다는 단점이 있습니다.
둘 다 일부분만 요구사항을 충족하기 때문에 맞지 않습니다.

4. URL 파라미터 사용 (선택)   
URL 파라미터는 페이지를 새로고침하거나, 탭 간 이동을 해도 데이터 상태를 유지할 수 있습니다. URL에 데이터를 포함하기 때문에 별도의 리소스를 추가로 사용하지 않아도 됩니다.

**해결방법**   
   
URL 파라미터에 stage_id와 level_id의 정보를 담고, REACT의 useParms을 이용해 URL에서 stage_id와 level_id 정보를 받았습니다.
stage_id와 level_id를 이용해 학습 내용 데이터를 불러와 페이지에 랜딩함으로 새로운 탭을 열어도 같은 URL 주소면 사용자가 원하는 페이지를 공유, 저장할 수 있게 됩니다.
<hr/>

# 💄 styled-components ThemeProvider 사용
모바일과 웹 스타일을 나누는 미디어 쿼리 부분에서 반복되는 작업들이 많습니다.   
가령 화면의 넓이나 높이를 작성하거나, font-size를 작성하는 등의 일들이 그렇습니다.   
반응형 작업을 하면서 초기 설정한 브레이크 포인트 보다 더 다양한 브레이크 포인트를 작성해야 하는 일이 생겼는데, 프로젝트 진행 중 반응형 작업을 고칠 일이 많을 것 같았습니다.   
그래서 ThemeProvider 사용해서 MediaQuery 자체를 모듈화하여 작업했습니다. 이 방법은 media.js 파일에서 미디어 속성을 따로 관리하기 때문에 코드의 분리가 가능해지고, 수정이 필요한 경우 간단하게 수정할 수 있습니다. 또한 추후 다크모드를 적용한다면 쉽게 바꿀 수 있다는 장점이 있습니다.

1. media.js 파일 생성
``` js
import { css } from "styled-components";

const sizes = {
  mobile: 320,
  tablet: 768,
  laptop: 1024,
  tesktop: 2560,
};

export default Object.keys(sizes).reduce((acc, label) => {
  acc[label] = (...args) => css`
    @media screen and (max-width: ${sizes[label]}px) {
      ${css(...args)};
    }
  `;
  return acc;
}, {});
```
2. theme.js
``` js
import styled from "styled-components";

const colors = {
  black: "#000000",
  grey: "#999999",
};

// ... 생략

const theme = {
  fontSizes,
  colors,
  common,
};

export default theme;
```
3. ThemeProvider에 적용하기
- 이 방법은 Theme 속성에 들어갈 파일이 2개가 되므로 2개읭 속성을 ThemeProvider의 props로 넣어줘야한다.
``` jsx
import React from "react";
import styled, { ThemeProvider } from "styled-components";
import theme from "./theme";
import media from "./media";

const Div = styled.div`
  font-size: ${({ theme }) => theme.fontSizes.subtitle};

  ${({ theme }) => theme.tablet` // theme props의 media 객체 사용하기
    flex-direction: column;
    font-size: ${({ theme }) => theme.fontSizes.paragraph}; // theme props의 theme.js 객체 사용하기
  `};

  width: 100vw;
  height: 100vh;
  background: wheat;
  display: flex;
  align-items: center;
  justify-content: center;
`;

const Div2 = styled.div`
  width: 100px;
  height: 100px;
  background: white;
  margin: 5px;
`;

const ThemeProviderPrac = () => {
  return (
    <ThemeProvider theme={{ ...theme, ...media }}>
      <Div>
        <Div2>정말로</Div2>
        <Div2>리액트</Div2>
        <Div2>재밌어요</Div2>
        <Div2>진짜로</Div2>
      </Div>
    </ThemeProvider>
  );
};

export default ThemeProviderPrac;
```

참고 출처: https://wonit.tistory.com/367