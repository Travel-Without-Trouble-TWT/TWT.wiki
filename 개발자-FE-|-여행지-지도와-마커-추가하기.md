1. **react-kakao-maps-sdk** **설치**
- `<Map>`만 불러와주면 컴포넌트를 이용해서 간단하게 구현 가능
- KakaoMap과 React-Life-Cycle을 연결하여 제공
- 타입추론 가능
- 좀 더 편한 라이브러리 사용함


2. **Kakao API 불러오기 (Javascript API)**

```tsx
<script
  type="text/javascript"
  src="//dapi.kakao.com/v2/maps/sdk.js?appkey=%발급받은 APP KEY%&libraries=services,clusterer"
></script>
```

*해당 Key는 .env로 저장해둠*


3. **`kakao.maps.d.ts` 패키지 추가**

**<Map> - 지도를 표시할 컨테이너**

- center : 지도의 중심 좌표
- style - width / height : 지도의 크기
- level : 지도의 확대 레벨
- isPanto : 지도 위치 변경 시, panto를 이용할지 말지 (true / false)
- draggable : 지도 드래그 기능
- zoomable : 지도 확대 기능
- onTileLoaded : 마커의 위치를 지도중심으로 설정

**<MapMarker> - 마커 생성**

- position : 마커 표시할 위치
- draggable : 마커 드래그 기능
- image
    - src : 마커이미지 주소
    - size : 마커 이미지의 크기
    - options
        - offset : 마커 좌표와 일치시킬 이미지 안에서의 좌표

**<MapInfoWindow> - 인포윈도우 생성**

- position : 인포윈도우 표시될 위치
- removable : 인포윈도우 닫을 수 있는 x버튼
- clickable : 마커에 클릭 이벤트 등록 *마커를 클릭했을 때 지도의 클릭 이벤트가 발생하지 않도록 설정*
- [onClick](https://react-kakao-maps-sdk.jaeseokim.dev/docs/sample/overlay/addMarkerClickEvent)
- onMouseOver
- onMouseOut
- [마커 여러개 표시하기](https://react-kakao-maps-sdk.jaeseokim.dev/docs/sample/overlay/multipleMarkerImage)
- [선의 거리 계산하기](https://react-kakao-maps-sdk.jaeseokim.dev/docs/sample/overlay/calculatePolylineDistance)

**Hook을 이용하여 Kakao 지도 API 불러오기**

동기적으로 Kakao Map API를 불러오고 싶거나, Script 태그를 삽입 하기 힘든 경우 `useInjectKakaoMapApi` hook를 이용하여 사용할 수 있다.

해당 Hook를 사용시 `react-kakao-maps-sdk` 라이브러리 내부에서 `Loader` 를 통한 loading 상태를 관찰하고 있기 때문에 렌더링 이후 hook를 통한 Kakao 지도 API를 불러오더라도 자동으로 리렌더링이 가능합니다.

해당 hook를 사용이후 전역에 설치가 되고 이후 재호출(동일한 옵션)이 일어나더라도 재설치 되거나, 제거되지 않습니다.

```tsx
const { loading, error } = useInjectKakaoMapApi({
    appkey: "...", // 발급 받은 APPKEY
    ...options // 추가 옵션
  })
```

**세부사항**

pagination으로 10개씩 데이터들을 불러올 예정

따라서, 지역별 center 좌표가 아닌 유저가 한번에 장소 위치를 볼 수 있도록 10개의 데이터들의 위/경도 값을 토대로 평균값을 내도록 함

⇒ 자세한 내용은 [선택 여행지 리스트 페이지네이션과 위치 정보](https://github.com/Travel-Without-Trouble-TWT/TWT/wiki/%EA%B0%9C%EB%B0%9C%EC%9E%90-FE-%7C-%EC%84%A0%ED%83%9D-%EC%97%AC%ED%96%89%EC%A7%80-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%ED%8E%98%EC%9D%B4%EC%A7%80%EB%84%A4%EC%9D%B4%EC%85%98%EA%B3%BC-%EC%9C%84%EC%B9%98-%EC%A0%95%EB%B3%B4) 에 !

카테고리별로 아이콘 모양과 색을 구분지어 이 또한 유저들이 알아보기 쉽도록 구현


- 핑크 ⇒ 숙소
- 파랑 ⇒ 맛집
- 노랑 ⇒ 명소

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/54e510f6-942e-47dc-b116-ca2f5179500c" width="800" height="600">