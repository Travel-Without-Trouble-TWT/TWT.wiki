최신 여행 스케줄 페이지는 제작하지 않을 예정이라 무한 스크롤로 대체할 예정

과도한 요청 및 처리를 해야하는 경우, 성능 저하가 발생하게 됨 이러한 문제를 해결하기 위해서는 Throttle을 적용하여 함수가 호출된 후 지정한 시간 동안은 다시 호출되지 않도록 해주도록 해야한다!

무한 스크롤 구현 시에도 Throttle을 설정해주어야 매 스크롤 시마다 api 요청이 일어나지 않도록 방지해준다.

(이번 프로젝트에선 해당 페이지 끝에 닿기 전에 추가로 데이터를 불러와서 무한한 스크롤을 만들도록 함)

**무한 스크롤 방식**

한 페이지의 스크롤 바닥에 도달하면 api를 요청하는 방식으로, 어떻게 스크롤 바닥에 도달했는지는 다음과 같은 방법으로 알 수 있다.

Observer API vs **React-Infinite-Scroller**

- useInfinityQuery 와의 호환성이 좋음
- 역방향 지원

**useInfiniteQuery**

api를 호출을 통해 데이터를 한 페이지 씩 받도록 한다.

무한 스크롤을 편하게 구현하도록 도와주는 react-query에서 제공하는 훅으로 옵션들은 다음과 같다.

```TypeScript
const {
  data,
  fetchNextPage,
  hasNextPage,
} = useInfiniteQuery(
  queryKey,
  queryFn: ({ pageParam = 1 }) => fetchPage(pageParam),
  {
    select: data => ({
      pages: data.pages,
      pageParams: data.pageParams,
    }),
    getNextPageParam: (lastPage, pages) => lastPage.nextCursor,
  }
 )
```

- `data` : 받아온 데이터
- `fetchNextPage` : 다음 페이지
- `hasNextPage` : 가져올 다음 페이지가 있는지 여부 (boolean), getNextPageParam 옵션을 통해 알 수 있음

- `queryKey` : 쿼리를 구별하여 캐시를 관리하기 위한 이름
- `queryFn` : api 요청 함수
- `select` : 받아온 데이터를 원하는 형태로 가공할 수 있음! useInfiniteQuery 사용 시 페이지가 쌓이는 형태이기 때문에 가공해서 사용하는 편이 깔끔하다!
- `getNextPageParam` : 새 데이터를 받아올 때 마지마 페이지와 전체 페이지 배열을 함께 받아온다. 더 불러올 데이터가 있는 지 확인할 때 쓰인다.

참고자료

[hReact-Query로-무한스크롤-구현하기](https://hong-jh.tistory.com/entry/React-Query%EB%A1%9C-%EB%AC%B4%ED%95%9C%EC%8A%A4%ED%81%AC%EB%A1%A4-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)