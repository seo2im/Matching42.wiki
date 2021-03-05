# Next
React에서 SSR을 쉽게 구현하게끔 하는 모듈
[공식 튜토리얼](https://nextjs.org/docs/getting-started)

## Pre-rendering
모든 페이지를 미리 HTML로 생성해두고 퍼포먼스적 효율을 추구한다.

### Static Generation
HTML을 빌드 타임에 생성하여 request에서 재사용
-> 더 추천된다.

**최초의 빌드에서 데이터 fetch 가능**
 - `async getStaticProps(context)` -> build time에서 동작함
 - `async getStaticPaths()`로 dynamic path에 대한 값 정의도 가능함[참고](https://nextjs.org/docs/basic-features/pages#scenario-2-your-page-paths-depend-on-external-data)


### Server-side Rendering
HTML을 각 request에서 생성
- `async getServerSideProps(context)` 로 정적 생성이 가능하다.

## fetching Data

위의 두함수가 기본으로 자세히 살펴보자.

### getStaticProps(context)

`context`
- params : route url params
- locale : contain active locale
- etc : [ref](https://nextjs.org/docs/basic-features/data-fetching#getstaticprops-static-generation)

return 
- props : props of component
- redirect : navigation to other page(when no data... etc)
- etc : [ref](https://nextjs.org/docs/basic-features/data-fetching#getstaticprops-static-generation)

if  use typescript, like [this](https://nextjs.org/docs/basic-features/data-fetching#typescript-use-getstaticprops)

### getStaticPaths()

return
- paths : path update ({ params })
- fallback : 404 set

### getServerSideProps(conext)

same of getStaticProps

In [typescript](https://nextjs.org/docs/basic-features/data-fetching#typescript-use-getserversideprops)

### fecthing data on client side

Use `swr`, 
```javascript
const { data, error } = useSWR('url', fetch)
```

### Image Loader

`next/image` and using Loader (`next.config.js`)
Image resizing with loader.

### Fast refresh

[Not yet translate...](https://nextjs.org/docs/basic-features/fast-refresh)

## typescript

Typescript update format
