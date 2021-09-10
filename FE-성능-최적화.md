<!--
## 1. 성능 예산 세우기
저희 서비스의 경우 다른 팀들과 달리 다소 폐쇄적인 성격을 가진 서비스입니다. 

또한 이미지와 같은 정적 리소스의 양이 / 거의 없기 때문에 / 이미지와 같은 파일 보다는 / 

실제 프로그램 실행에 필요한 / js 번들 사이즈를 지표로 삼았습니다. 

추가로 light house 툴을 활용하여 / 전반적인 성능 측정을 진행하였습니다.

이미지와 같은 정적 리소스가 거의 없다. 정적 리소스는 JS파일 뿐이다. -> JS 번들 사이즈를 줄인다
-->

## 1. 성능 분석

### 시작 페이지 `/member/login`  

<details>
<summary>  webpagetest.org </summary>

![www webpagetest org_result_210906_BiDcQ2_afdfa4ea4f7ef56e5f084038aeba3477_1_details_](https://user-images.githubusercontent.com/31029000/132163553-aa080b1b-a85f-4e57-881f-a9e51f0d153e.png)

</details>

- LCP 3.x로 길다: why?
- fonts.googleapi.com - css2 접속이 끝나야 document completed 가 된다 : fonts.googleapi.com 이 render-blocking resource 인 것 같다
- NotoSans Font 도입의 목적이 다르다. 디자인의 일관성을 위해서가 아니라, 브라우저에서 한국어가 지원되지 않은 경우에 대비해서 보내주는 것. 
- Waterfall View 의 단어의 의미를 명확하게 이해(Start Render, Document Complete 등)

<details>
<summary> lighthouse</summary>

![_home_bigsaigon333_Downloads_dev gpuismine com-20210906T140358 html](https://user-images.githubusercontent.com/31029000/132164903-71af4ffb-958b-4bef-8274-e07174bbb4aa.png)

</details>

**개선방안** 
- cloudfront `origin sheild` 설정 => `TTFB`의 시간 줄이기
- non-blocking render 리소스 형태로 폰트 다운 변환
- `main.bundle.js`의 번들 크기 줄이기 
- `main.bundle.js`의 `cahce-control` 헤더 추가를 통한 캐싱 활용

## 2. 개선

### 1. cloudfront `origin sheild` 설정 => `TTFB`의 시간 줄이기
![Screenshot_2021-09-06_16-10-01](https://user-images.githubusercontent.com/31029000/132175108-27620dd7-b755-4d25-a92b-2fe6ea7a7b2c.png)

[Origin Shield](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html?icmpid=docs_cf_help_panel)란 additional cache layer입니다.
| Without Origin Shield | With Origin Shield |
|---|---|
|<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/49891a35-9ef8-455a-84e3-1f96a3939b25/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210906%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210906T071806Z&X-Amz-Expires=86400&X-Amz-Signature=dc1ea5a2ac62b5681548a6606747210caea060ab0bdd50bca26d9e752c8694d0&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" width="100%" alt="Without Origin Shield" />|<img src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/a4771920-a9bf-4eec-b43f-ff33e9c0e006/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210906%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210906T071830Z&X-Amz-Expires=86400&X-Amz-Signature=f98cb6af654d11272b4079626e70a24c46a9df21cf389499d6ead5c0cc9a86f1&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" width="100%" alt="With Origin Shield" />|

=> 눈에 띌만큼 LCP가 줄어들지는 아니함
<div>
<img alt="affected Origin Shield" width="70%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/61754ea0-9b50-4aad-993d-fee68bfb73a4/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210906%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210906T074846Z&X-Amz-Expires=86400&X-Amz-Signature=97fb7e2689bf83e2ba6a422ed3b62cbefcedd483f01e0bd1c3bf54760089e6d5&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" />
</div>

[Origin Shiled 적용 후 WebPageTest Detail](https://www.webpagetest.org/result/210906_BiDcBZ_02a51d0581e955b04e00f68d72ac6d91/1/details/)

### 2. Response Header에 `cache-control` 추가

1. `main.bundle.js`의 `cache-control` 헤더 추가를 통한 캐싱 활용
- main.bundle.js: `cache-control: public, max-age=31536000, immutable`
![image](https://user-images.githubusercontent.com/46412689/132283524-3697b5d2-dcf0-42df-b1b6-b0a0d18ad928.png)

`main.bundle.js`의 내용이 변경될 경우, html에서 최신의 main.bundle.js 를 불러오게 하기 위하여, 
빌드시에 main.bundle.js 파일명에 `[fullhash]`를 추가하였습니다. 
![main.\[fullhash\].js](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/625a5637-b0f8-4649-82c5-d03da8275c65/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210907%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210907T070326Z&X-Amz-Expires=86400&X-Amz-Signature=81b6422537d6c79b8719812e7fe478a634678c9e8fede923529eee907d8cb534&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

2. `index.html`에 `cache-control` 헤더 추가를 통한 캐싱 활용
- index.html: `cache-control: public, s-maxage=31536000, max-age=0`
- https://toss.tech/article/smart-web-service-cache

3. Cache-control 헤더 추가 한 뒤의 webpagetest.org 결과
- LCP의 큰 차이가 없다: cache-control 설정을 하나도 안해두어도, 브라우져가 자체적으로 캐싱을 하기 때문에, 속도면에서는 큰 차이가 없는 것으로 생각된다. 
 다만, lighthouse로 검사시에는 정적 자산에 대한 max-age 설정을 보기 때문에 의미가 있다고 생각됨
- Repeat View 의 LCP 가 증가하였다: index.html 은 브라우져에서 캐시를 하지 않고 항상 캐시 서버(CloudFront)에서 검증을 하게 하였기 때문이다.

https://www.webpagetest.org/result/210907_AiDc2V_eca9d8e32ec8d8f5125558f3ba40dc01/

![after-cache-control](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2b9e3cea-1474-45e7-b27e-892d4263ece2/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210907%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210907T075425Z&X-Amz-Expires=86400&X-Amz-Signature=cec3796650226f1b9f01ce76d8b32b3366d79e1cba107ba402b76c449f3c7274&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

### 3. font 를 non-render-blocking resource로 변경
1. 기본적으로 CSS는 render blocking resource이다.
By default, CSS is treated as a render blocking resource.
- https://developers.google.com/web/fundamentals/performance/critical-rendering-path/render-blocking-css

2. head 태그 내의 inline style 태그도 당연히 render-blocking resource이다.
- https://web.dev/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools#how-to-eliminate-render-blocking-stylesheets

3. inline style 태그내에 @import 가 있다면 파일 다운로드는 비동기적으로 수행되지만, 이를 다 다운받을 때까지 render는 blocking 된다.

Q1. Link 태그라서 render blocking 인가? stylesheet 라서 render blocking 인가? -> stylesheet인거 같은데..? 근거 필요함
근거:
- https://web.dev/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools#which-urls-get-flagged-as-render-blocking-resources
Q2. DOM, CSSOM 이 다 완성되고 나서 Render Tree가 완성되어야지만 Layout, Paint, Composite 을 수행하는건가?
네트워크를 통해 DOM, CSSOM이 변경되는 경우에는 언제 render가 되는것인가?
브라우져는 render를 점진적으로 한다?
- https://d2.naver.com/helloworld/59361

Q3. `link rel="preload" as="style" href="...css"` 는 왜 non render blocking 이 되는것인가?
preload는 그냥 link 보다 더 우선순위가 높아서 반드시 가져와야 한다. 그런데 비동기로 가져오는 것인가???? 

- lighthouse 돌려보면 에러 하나 줄어드는 것이 확실히 보인다
- https://web.dev/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools#which-urls-get-flagged-as-render-blocking-resources
- https://web.dev/defer-non-critical-css/
- https://web.dev/preload-critical-assets/
- https://developer.mozilla.org/en-US/docs/Web/HTML/Link_types/preload
- https://beomy.github.io/tech/browser/preload-preconnect-prefetch/
- https://beomy.github.io/tech/browser/critical-rendering-path/

4. webpageTest 결과 LCP 0.8s 감소

https://www.webpagetest.org/result/210907_BiDc7Y_91406eb153b07e7b75a97c6bc809e488/
![preload-link](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/1d548832-d981-47b5-bdea-c9b4202452fe/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210907%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210907T092410Z&X-Amz-Expires=86400&X-Amz-Signature=82f3e15869a9f0e48d2b095d5dd5198ad344e9c0d118ce93378975c3643acf78&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

### 3. Code Splitting을 통한 JS 번들 사이즈 최적화

1. chart.js 가 차지하는 번들 사이즈가 크다 -> chart.js 를 별도의 청크로 분리하고, 이를 동적으로 import 한다.
<img width="100%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/5376cf2d-1d2e-4840-8b1f-46590773c339/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210908%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210908T023223Z&X-Amz-Expires=86400&X-Amz-Signature=dcc64afd4f2772aca69850eebe9d9f3469f2383de274d805ad1d8eff838cf890&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" />

- tsconfig.json 설정 (https://thesoftwaresimpleton.com/blog/2019/03/15/ts-code-splitting)
- package.json 에서 sideEffects: true 설정
  https://webpack.js.org/guides/tree-shaking/#mark-the-file-as-side-effect-free
- JobDetailGraphChart Component 에서 Chart 를 lazy loading (https://reactjs.org/docs/code-splitting.html)
(/* webpackPrefetch */ 관련 reference: https://medium.com/webpack/link-rel-prefetch-preload-in-webpack-51a52358f84c)

=> Chart 컴포넌트를 별도의 청크로 분리한 후 React.lazy, React.Suspense 를 이용하여 동적으로 import 한다

<img width="100%" src="
https://s3.us-west-2.amazonaws.com/secure.notion-static.com/2f4b9813-2468-45e6-9d50-371fc5836c1b/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210908%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210908T033211Z&X-Amz-Expires=86400&X-Amz-Signature=48daf015c7bcd08c1ba2c4f98d499d2261bc65431ad54f1d6121e30159128a1d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" alt="after-suspense" />

2. `History.js` 가 차지하는 번들 사이즈가 크다. (28.05Kb)

- 현재 History.js 는 테스트 파일에서만 사용하고 있는데, 번들에도 포함되고 있다.
react-router-dom 에서 사용하기 때문에 번들에 포함되는지 확인이 필요하다.

-> History.js 를 삭제한 후 번들링을 해본 결과, Type 때문에 제대로 되지 않는다.
react-router-dom@5.2.0 내부에서 history.js 에 대한 의존성을 가지고 있어서, history.js 를 devDependencies 에 넣는 것과 무관하게 번들에 포함되게 되어있다.
https://bundlephobia.com/package/react-router-dom@5.2.0

react-router-dom@6.0.0-beta.0 에서는 history.js 에 대한 의존성이 없어 번들 사이즈가 줄어들 수 있다. 
https://bundlephobia.com/package/react-router-dom@6.0.0-beta.0

https://reacttraining.com/blog/react-router-v6-pre/

하지만 history.js가 전체 번들에서 차지하는 사이즈가 28.05Kb로 유의미하게 크지 않으므로  일단 PASS)

3. 외부 패키지를 별도 청크로 분리한다.
react, react-dom, styled-components 등의 외부 패키지를 별도 청크로 분리한다.
webpack의 optimization.splitChunks로 대응한다.
default 옵션을 사용하되, chunk대상만 all로 수정한다
https://webpack.js.org/plugins/split-chunks-plugin/#optimizationsplitchunks

<img width="100%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8ce40550-d373-40cf-8d62-5376c1cad61d/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210908%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210908T070039Z&X-Amz-Expires=86400&X-Amz-Signature=2ca255976c4c82e6e5e7073e0d03a8ae0d5dd14a9d941b5f7a9a12cbe44ca356&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" />

=> 최종 결과 LCP 1.78s 로 감소

<img width="100%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b2f85f10-0c20-4c67-9009-6d7e1b06c395/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210908%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210908T075604Z&X-Amz-Expires=86400&X-Amz-Signature=a79a2732607614762b5436d49e586e6123bb5e5bb795b07cccf898c298c88cd6&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" />

<img width="100%" src="https://s3.us-west-2.amazonaws.com/secure.notion-static.com/0f685c6b-b931-4e93-9770-429a7a56ca8a/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210908%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210908T075651Z&X-Amz-Expires=86400&X-Amz-Signature=fc80dd9434d8f61f9a26aae01970c371ac53213aa5ff0eceaa12dda88ceaa640&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22" />


https://www.webpagetest.org/result/210908_BiDc9E_4950f7342431ea5450af9e02e9854b48/1/details/


## 4. BUGFIX: font preload 후 onload 때 rel 을 stylesheet로 바꾸어야 한다.
preload 는 단순히 network 요청을 빨리 하는 것이고, load되었을 때 할 작업을 명시해줘야 한다.
따라서 stylesheet 로 속성을 변경해주지 않으면 css로서의 파싱, 실행이 되지 않는다. 

## 우리가 고민했던 문제들
### HTTP request 캐싱 관련 의문점
+ `main.bundle.js` 요청 헤더에 `no-cache` 옵션이 존재하는데, http 요청없이 브라우저 캐시(memory/disk)로 부터 데이터를 가져옴(TTFB = 0)
+ 크롬 개발자 도구에 `Disable cache` 옵션을 줄 경우 모든 요청 헤더에 `no-cache`가 포함됨.
+ http 요청 타겟을 `js`가 아닌 `index.html`에 주목을 했어야함.
  (in chrome)
  1. Disable cache: `ON` => 캐싱 X
     + 요청 헤더 `cache-control: no-cache`
     + 최초 요청에 대한 html 응답 200 / js 응답 200
     + 재요청에 대한 응답 200 / js 응답 200
  2. Disable cache: `OFF` => 캐싱 O
     + 요청 헤더 `cache-control: max-age=0`
     + 최초 요청에 대한 html 응답 200 / js 응답 200
     + 재요청에 대한 html 응답 304(network) / js 응답 200 (in memory)
+ `브라우저 캐시`로 부터 받은 응답은 실제 요청에 대한 실제 응답인가?`chrome` vs `firefox`
   1. `chrome + Disable cache X`: `js`의 응답 date값은 항상 동일 => 기존 응답
   2. `firefox + Disable cache X`: `js`의 응답 date가 항상 다른 값 => 실제 응답
+ 참고자료
  - chrome에서는 html 이 바뀌지 않았다면, 안에 포함된 css, js 는 바뀌지 않은 것으로 간주하여 캐시된 것을 사용한다
  - firefox에서는 response header에 cache-control: immutable이 포함되어 있어야만 chrome과 동일하게 행동한다. 
  - https://stackoverflow.com/questions/45829055/why-doesnt-chrome-re-validate-in-memory-cache-when-doing-a-normal-reload?noredirect=1&lq=1

### react-is
- react-is 가 왜 dependencies 에 포함되어 있는가? yarn berry 설치시 이슈가 있었다.
- react-is 는 styled-components의 peerDependencies 이고, peerDependencies는 설치시에 부모(사용하는 측)에서 dependencies를 주입해줘야 한다.(설치해야한다)
yarn classic을 쓸 때는 별다른 일 없이 잘 사용하고 있었다. (아마도 유령 hoisiting 에 의하여 사용가능했던 것이 아닐까...)
그러나 yarn berry의 엄격한 의존성 정책으로 인해 명시적으로 dependencies에 추가해주어야 했다.
- https://github.com/yarnpkg/berry/issues/966

## 용어 정리
### WebPageTest
<img src="https://user-images.githubusercontent.com/46412689/132168214-270da7eb-0bd9-4ad1-bd1d-711b4aab264c.png" width=70% height=70%></img>
1. `Start Render`: 화면에 그려진 픽셀을 실제로 볼 수 있는 시점 
2. `Document Complete`: `onload` 이벤트 + 정적 이미지 로딩 완료 

## 해결되지 않은 궁금증
1. 크롬 개발자 도구 `Disable cache` ON -> OFF : `main.bundle.js`파일에 항상 request 헤더에 no-cache 옵션이 남아있음.

## 요약 정리
https://rattle-king-c48.notion.site/GPU-IS-MINE-089cf77a60764695972a6644f1fb1194

## 참고
https://nooshu.com/blog/2019/10/02/how-to-read-a-wpt-waterfall-chart/