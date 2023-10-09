**무한스크롤 원리**

1. 처음에 보여질 아이템들만 화면에 렌더링
2. 사용자가 스크롤을 하면서 더 많은 아이템을 불러오기. 이때 **스크롤 위치를 감지**하여 새로운 아이템을 배열에 추가
3. 더 많은 아이템을 배열에 추가하면서 동시에 렌더링하여 무한 스크롤 기능을 구현.

**react-infinite-scroll-component 라이브러리 사용**

- `dataLength` : 데이터 길이를 설정
- `next` : 바닥에 도달한 후 호출해야 하는 함수
- `hasMore` : 바닥에 도달하면 함수를 `InfiniteScroll`호출할지 여부 (true / false)
- `loader` : 다음 데이터 로드를 기다리는 동안 표시할 로더 구성 요소

```tsx
<InfiniteScroll 
	dataLength={items.length} 
	next={fetchMoreData} 
	hasMore={moreItems} 
	loader={}>
</InfiniteScroll>
```

**pagination 및 무한 스크롤 기능 구현**

반환 data값을 가공하는 select옵션을 이용하여 아래와 같이 수정해줌

- `pages` : 이전 페이지들까지 저장 flatMap()함수 이용
- `pageParams`

그러나 해당 방법을 사용한 결과, `명소` / `맛집` / `숙소`로 분류한 카테고리별로 데이터를 불러 올 수 없었음.

이전 페이지들까지 저장하면서 선택했었던 카테고리 데이터들도 나오게 됨 즉, 필터링이 되지 않는 문제가 발생함

추가로 Map의 center 좌표를 지정해주기 위해 불러오는 데이터들의 평균을 계산하여 
해당 호출되는 데이터들의 좌표값이 모두 보이도록 center값도 따로 가공하여 내보내줌

level은

```JavaScript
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

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/513722ab-5072-4916-b003-8fe047850395">



무한스크롤로 기능구현을 하려고 했으나 유저의 편의상 불편할 것으로 예상되어 ***페이지네이션***으로 변경!

(장소 정보 리스트는 계속 내려가지만 지도는 고정되어 있어 유저들이 정보를 습득하기 어려울 것으로 예상하였다.)

추가로 서버에서 이미 페이지네이션을 진행하였기에 나는 pageNum만 보내주면 호출하게끔 진행시켰다.(1페이지 당 10개의 데이터 호출)

```jsx
export const usePlaces = (
  type: string,
  location: string,
  pageParam: number
) => {
  const {
    data: places,
    isLoading: placeLoading,
    isError: placeError,
  } = useQuery(['places'], () => getPlaceFn(type, location, pageParam), {
    keepPreviousData: true,
		refetchOnWindowFocus: true,
  });
  const center = calculateCenter(places);
  return {
    places,
    placeLoading,
    placeError,
    center,
  };
};
```

📌 **keepPreviousData** : 새 데이터가 요청되는 동안 마지막으로 성공한 fetch Data로 유지해 사용자 경험을 향상시킬 수 있다.

그리고 현재 페이지 및 카테고리가 변경될 시에마다 패치되도록 **useEffect()** 함수를 사용

```JavaScript
useEffect(() => {
    queryClient.fetchQuery(['places'], () =>
      getPlaceFn(placeType, placeLocation, currentPage - 1)
    );
  }, [placeType, currentPage, queryClient]);
```