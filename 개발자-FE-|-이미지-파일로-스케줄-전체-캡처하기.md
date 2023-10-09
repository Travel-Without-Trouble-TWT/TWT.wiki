📷 **화면(DOM) 캡쳐 및 저장 기능**

해당 스케쥴 페이지 화면을 캡쳐하여 한눈에 보고 또 공유도 가능하도록 구현하려고 한다.

- 스크린샷 기능 라이브러리
    - html2canvas
    - dom-to-image
    - html-to-image

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/89de1d4b-67c2-40c8-83b9-3ed164e966d0" width="1000" height="600">


dom-to-image가 더 작은 번들 크기를 가지고 있고 안정적이지만 지도와 이미지들이 포함되어 있어 더 다양한요소를 처리해주는 html2canvas를 이용하고자 한다. 실제로 많이 사용중임!

사용자의 브라우저에서 직접 웹 페이지나 일부 스크린샷을 찍을 수 있도록 도와주는 라이브러이다.

**작동원리**


💡 script는 로드된 페이지의 DOM을 통과하는데 모든 요소에 대한 정보를 수집한 후, 이를 사용하여 페이지 표현을 작성합니다. 즉, 실제 스크린샷이 아니라 DOM에서 읽은 정보들을 기반으로 작성하는 것

**✓ 지원하지 않는 CSS**

- background-blend-mode
- border-image
- box-decoration-break
- box-shadow
- filter
- font-variant-ligatures
- mix-blend-mode
- object-fit
- repeating-linear-gradient()
- writing-mode
- zoom

**호환 브라우저**

- 파이어폭스 3.5+
- 구글 크롬
- 오페라 12+
- IE9+
- 가장자리
- 사파리 6+

**설치 방법**
- Install NPM
   - `npm install --save html2canvas`
- Install Yarn
   - `yarn add html2canvas`

react 환경에서는 DOM요소를 `useRef`를 통해 다루기 때문에 캡쳐 영역 또한 `useRef`를 이용해서 지정해주도록 한다.

그 외에도 한 번만 DOM을 찾아서 계속 참조하기 때문에 리렌더링에 안전하고 성능에 더 이점을 준다.

**문제발생**

> 지도와 이미지 저장 안됨
> 

해당 스케쥴의 꽃(?)인 카카오 지도 부분도 캡쳐하여 저장하려고 하였으나, 모두 나오지 않은 상태가 발생

알아보니 해당 html2canvas 관련해서 외부이미지는 CORS 정책 상 이유로 캡쳐가 안된다고 한다.

즉, 클라이언트 서버의 origin과 이미지 요청에 대한 응답 서버 origin이 맞지 않아 브라우저에서 막음

**해결방법**

proxy를 사용하여 우회하는 방법이 존재한다. (html2canvas에서 지원)


<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/22f1c6b8-a1a5-4703-bac1-3689003a3c34" width="800" height="400">

참고자료

https://yong-nyong.tistory.com/53

