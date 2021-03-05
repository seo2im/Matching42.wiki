### 기초 방식

Data fetch -> HTML 구성 -> Client로 보냄

### _app.js / -document.js
- 최초의 실행파일
- sever단 이므로 eventlistner나 window, dom등을 사용하면 안됨

**_app.js**
```javascript
const App = ({ Component, pageProps }) => (
    <Component {...pageProps} />
)
```

**getInitialProps()**
최초에 받아와야하는 data를 

Component는 요청 페이지이고 pageProps은 getInitialProps에서 받은 props이다.

**_document.js**
HTML body를 실제 구조화 하는 부분
