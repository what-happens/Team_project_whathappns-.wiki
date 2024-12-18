**Siwoon's Trouble shooting**

## 1. Redux persist

해당 프로젝트는 로그인이 되어야 서비스를 이용 가능하기 때문에 redux를 활용하여 로그인 상태를 전역으로 관리하게끔 코드를 작성하였지만
리다이렉트 되는 경우 로그인 상태가 초기화 되어버리는 현상을 발견하였습니다.

해당 문제를 해결하기 위해 로그인 상태를 어디든 저장하고 관리해야겠다 생각했고 redux persist 를 활용하여
자동으로 로그인 상태를 localStorage에 저장하게 하여 로그인 상태를 지속하게끔 수정하였습니다.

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