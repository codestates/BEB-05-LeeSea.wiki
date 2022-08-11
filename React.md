
## [📌](https://emojipedia.org/pushpin/) 새로고침해도 지갑 연결이 끊어지지 않도록 하는 방법

> redux-persist를 연결한다.

react의 상태 관리 라이브러리 redux에 redux-persist를 연결하여, 새로고침을 해도 state가 유지될 수 있도록 한다.

1. `redux-persist`를 설치한다.
  ```bash
  npm install redux-persist
  ```
2. `index.js`를 수정한다.
  ```javascript
  ...
  import persistedReducer from './_reducers';	// 추가
  import { persistStore } from 'redux-persist';	// 추가
  import { PersistGate } from 'redux-persist/integration/react';	// 추가

  import store from './redux/store';  // redux

  const persistor = persistStore(store)	// 추가

  root.render(
    <Provider store={store}>
      <PersistGate persistor={persistor}>	// 추가
        <BrowserRouter>
          <App />
        </BrowserRouter>
      </PersistGate>
    </Provider>,
  );
  ```
3. redux 폴더에 정의된 `store.js`를 수정한다.
  ```javascript
  // redux/store.js
  ...
  import persistedReducer from '.';   // redux-persist

  ...
  const store = createStore(persistedReducer, composeEnhancers(applyMiddleware(thunk)));  // rootReducer를 persistedReducer로 변경
  ...
  ```
4. redux 폴더에서 rootReducer가 정의된 `index.js`를 수정한다.
  ```javascript
  // redux/index.js
  ...
  import { persistReducer } from 'redux-persist';	// redux-persist
  import storage from 'redux-persist/lib/storage';	// redux-persist

  const persistConfig = {
    key: 'root',
    storage,
  }	// redux-persist

  const rootReducer = combineReducers({
    accountReducer
  });

  const persistedReducer = persistReducer(persistConfig, rootReducer);	// redux-persist

  export default persistedReducer;  // redux-persist
  ```

  여기서, 저장하고 싶은 위치에 따라 다르게 import 해주어야 한다.
  ```javascript
  import storage from 'redux-persist/lib/storage' // localstorage에 저장하고 싶은 경우
  import storageSession from 'redux-persist/lib/storage/session // sessionstorage에 저장하고 싶은 경우
  ```



## [📌](https://emojipedia.org/pushpin/) NFT 데이터 받는 방법

nft 데이터 정보를 받으면 URI가 다음과 같이 수신된다.

```
ipfs://bafyreiavuj4d7lhf2lrgmd2uozk7kvccfft5orsl7wh5qa6ruqwuyegrge/metadata.json
```

위 URI는 유효하지 않은 URI로, 앞의 `ipfs://`를 제거하고 대신에 `https://ipfs.io/ipfs/`를 붙여주어야 한다. URI를 가공하면 다음과 같이 된다.

```
https://ipfs.io/ipfs/bafyreiavuj4d7lhf2lrgmd2uozk7kvccfft5orsl7wh5qa6ruqwuyegrge/metadata.json
```

URI를 가공하기 위해서는 다음과 같은 로직을 사용한다.

```javascript
// let tokenURI = ipfs://bafyreibhe3rzzgcl2q5lvucloqm7we2gw4gh5kvapfrhiohsik3eigsf3a/metadata.json
let url = tokenURI.slice(7)
console.log(url)
let tokenURI = `https://ipfs.io/ipfs/${url}`
```

위에서 얻은 `tokenURI`를 axios요청하여 데이터를 얻는다.
```javascript
axios.get(tokenURI)
  .then((res) => {
    console.log(res
  })
```

데이터는 다음과 같이 구성되어 있다.

```json
{"name":"lip pepe","description":"0.1","properties":{"price":"0.1"},"image":"ipfs://bafybeifx6qrytg2gdj3vmvzn2b3ymf6vrxry6agkbi3j3l4rog2j7kmzse/1.jpg"}
```
