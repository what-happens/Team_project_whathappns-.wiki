**Siwoon's Trouble shooting**

## 1. Redux persist

해당 프로젝트는 로그인이 되어야 서비스를 이용할 수 있기 때문에 Redux를 활용하여 로그인 상태를 전역으로 관리하도록 코드를 작성하였습니다. 하지만 리다이렉트되는 경우 로그인 상태가 초기화되는 현상이 발생하였습니다.

이 문제를 해결하기 위해 로그인 상태를 어디에든 저장하고 관리해야겠다고 생각했고, **Redux Persist** 를 활용하여 자동으로 로그인 상태를 localStorage에 저장하도록 수정하였습니다. 이를 통해 로그인 상태를 지속적으로 유지할 수 있게 되었습니다.


🚀 문제 배경 : Redux를 활용하여 로그인 상태를 전역으로 관리하도록 코드를 작성하였으나 리다이렉트되는 경우 로그인 상태가 초기화되는 현상

🚀 해결 방법 : 로그인 상태를 어디에든 저장하고 관리해야겠다고 생각, **Redux Persist** 를 활용하여 자동으로 로그인 상태를 localStorage에 저장하도록 수정

```js
import { configureStore, combineReducers } from "@reduxjs/toolkit";
import {
  persistStore,
  persistReducer,
  FLUSH,
  REHYDRATE,
  PAUSE,
  PERSIST,
  PURGE,
  REGISTER,
} from "redux-persist";
import storage from "redux-persist/lib/storage";
import authReducer from "../authSlice";
import quizReducer from "../quizSlice";
import learnReducer from "../learnSlice";

const rootReducer = combineReducers({
  auth: authReducer,
  quiz: quizReducer,
  learn: learnReducer,
});

const persistConfig = {
  key: "root",
  version: 1,
  storage,
  whitelist: ["auth"],
};

const persistedReducer = persistReducer(persistConfig, rootReducer);

export const store = configureStore({
  reducer: persistedReducer,
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware({
      serializableCheck: {
        ignoredActions: [FLUSH, REHYDRATE, PAUSE, PERSIST, PURGE, REGISTER],
      },
    }),
});

export const persistor = persistStore(store);

```


## 2. Protected Route

기존 라우터 설정의 경우, URL만 알고 있다면 모든 사용자가 서비스를 이용할 수 있었습니다. 그러나 이게되네? 프로젝트는 회원만 사용할 수 있는 서비스이기 때문에, 로그인 여부를 체크하고 비회원의 서비스 이용을 막아야 한다는 필요성을 느꼈고 개발 초기에는 회원 전용 라우터 설정을 따로 만들어야 하나 고민하기도 했습니다.

여러 고민 끝에, 비회원의 서비스 이용을 막기 위한 방법으로 Protected Route를 도입하였습니다. 이를 통해 회원만 접근 가능한 URL에 접속할 경우 로그인 상태를 확인하며, 로그인이 되어 있지 않다면 로그인 페이지로 리다이렉트 되도록 설정했습니다.

🚀 문제 배경: 비회원도 URL만 알고 있다면 모든 서비스에 접근하고 사용할 수 있는 문제 발생.

🚀 해결 방법: Protected Route를 설정하여, 로그인 상태가 아닌 경우 로그인 페이지로 리다이렉트 되도록 구현.


```js
import { useSelector } from "react-redux";
import { Navigate, useLocation } from "react-router-dom";
import PropTypes from "prop-types";

function ProtectedRoute({ children }) {
  const auth = useSelector((state) => state.auth);
  const location = useLocation();

  if (!auth || !auth.isLoggedIn) {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children;
}

ProtectedRoute.propTypes = {
  children: PropTypes.node.isRequired,
};

export default ProtectedRoute;

```
