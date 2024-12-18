**Siwoon's Trouble shooting**

## 1. Redux persist

해당 프로젝트는 로그인이 되어야 서비스를 이용할 수 있기 때문에 Redux를 활용하여 로그인 상태를 전역으로 관리하도록 코드를 작성하였습니다. 하지만 리다이렉트되는 경우 로그인 상태가 초기화되는 현상이 발생하였습니다.

이 문제를 해결하기 위해 로그인 상태를 어디에든 저장하고 관리해야겠다고 생각했고, **Redux Persist** 를 활용하여 자동으로 로그인 상태를 localStorage에 저장하도록 수정하였습니다. 이를 통해 로그인 상태를 지속적으로 유지할 수 있게 되었습니다.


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