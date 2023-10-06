**1. React-Query**
리액트 쿼리에서 제공하는 옵션과 적절한 메서드를 활용하여 불필요한 API 호출을 없애 네트워크 비용을 줄이고 사용자 경험을 개선시키고자 함

https://heycoding.tistory.com/128

**pagination 및 무한 스크롤 기능 구현**

반환 data값을 가공하는 select옵션을 이용하여 아래와 같이 수정해줌

- `pages` : 이전 페이지들까지 저장 flatMap()함수 이용
- `pageParams`

그러나 해당 방법을 사용한 결과, 명소 / 맛집 / 숙소로 분류한 카테고리별로 데이터를 불러 올 수 없었음.

이전 페이지들까지 저장하면서 선택했었던 카테고리 데이터들도 나오게 됨 즉, 필터링이 되지 않는 문제가 발생함

추가로 Map의 center 좌표를 지정해주기 위해 불러오는 데이터들의 평균을 계산하여 
해당 호출되는 데이터들의 좌표값이 모두 보이도록 center값도 따로 가공하여 내보내줌

level은 10정도로 함.

```javaScript
const allCoordinates = places
    ? places.pages.map((content) => ({
        latitude: content.latitude,
        longitude: content.longitude,
      }))
    : [];

  const avgLatitude =
    allCoordinates.reduce((sum, coord) => sum + coord.latitude, 0) /
    allCoordinates.length;
  const avgLongitude =
    allCoordinates.reduce((sum, coord) => sum + coord.longitude, 0) /
    allCoordinates.length;

  const center = { lat: avgLatitude, lng: avgLongitude };
```

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/3c250f20-b216-4d70-8cd6-7d611eedd207" width="800" height="600">

**2. 📷 화면(DOM) 캡쳐 및 저장 기능**
해당 스케쥴 페이지 화면을 캡쳐하여 한눈에 보고 또 공유도 가능하도록 구현하려고 한다.

- 스크린샷 기능 라이브러리
    - html2canvas
    - dom-to-image
    - html-to-image

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/27a49a84-129b-437e-bea0-13f7ac77fb82" width="800" height="400">

dom-to-image가 더 작은 번들 크기를 가지고 있고 안정적이지만 지도와 이미지들이 포함되어 있어 더 다양한요소를 처리해주는 html2canvas를 이용하고자 한다. 실제로 많이 사용중임!

사용자의 브라우저에서 직접 웹 페이지나 일부 스크린샷을 찍을 수 있도록 도와주는 라이브러이다.

**작동원리**
> 💡 script는 로드된 페이지의 DOM을 통과하는데 모든 요소에 대한 정보를 수집한 후, 이를 사용하여 페이지 표현을 작성합니다. 즉, 실제 스크린샷이 아니라 DOM에서 읽은 정보들을 기반으로 작성하는 것

**지원하지 않는 CSS**

- [background-blend-mode](https://github.com/niklasvh/html2canvas/issues/966)
- [border-image](https://github.com/niklasvh/html2canvas/issues/1287)
- [box-decoration-break](https://github.com/niklasvh/html2canvas/issues/552)
- [box-shadow](https://github.com/niklasvh/html2canvas/pull/1086)
- [filter](https://github.com/niklasvh/html2canvas/issues/493)
- [font-variant-ligatures](https://github.com/niklasvh/html2canvas/pull/1085)
- [mix-blend-mode](https://github.com/niklasvh/html2canvas/issues/580)
- [object-fit](https://github.com/niklasvh/html2canvas/issues/1064)
- [repeating-linear-gradient()](https://github.com/niklasvh/html2canvas/issues/1162)
- [writing-mode](https://github.com/niklasvh/html2canvas/issues/1258)
- [zoom](https://github.com/niklasvh/html2canvas/issues/732)

**호환 브라우저**

- 파이어폭스 3.5+
- 구글 크롬
- 오페라 12+
- IE9+
- 가장자리
- 사파리 6+

**설치방법**

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/fbb75b2a-d21f-4755-89db-232d92addbd7" width="500" height="400">

react 환경에서는 DOM요소를 `useRef`를 통해 다루기 때문에 캡쳐 영역 또한 `useRef`를 이용해서 지정해주도록 한다.

그 외에도 한 번만 DOM을 찾아서 계속 참조하기 때문에 리렌더링에 안전하고 성능에 더 이점을 준다.