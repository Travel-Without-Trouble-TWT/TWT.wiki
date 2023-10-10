게시판 내 글이나 자료들을 나열할 때 List 값으로 단순히 나열할 수도 있지만, 시각적으로나 실용적으로 편리한 게시글 목록 Paging 하기 

Paging 하는 2가지 방법 중에서 하나를 채택하는 것으로 했다.

1. OffSet
    - 페이지의 위치를 찾기 위해 값을 추가로 더해주어서 각 페이지가 몇번째 페이지인지 
    주소 값을 추가로 보유하고 있다.

2. No-OffSet
    - OffSet 방식과 반대로 페이지마다 위치 값을 갖고 있지 않다.


OffSet 방식은 페이지 크기가 커지면 커질 수록 호출하는 데이터가 많아진다. ( 성능 저하 ) 

데이터 양이 많지 않거나, 게시글의 페이지를 반드시 기억해야하는 서비스가 아니라면
No-OffSet 을 채택하는 방식이 좀 더 성능 면에서 높은 효율을 보인다.

**No-OffSet DB Query**

```sql
SELECT *
FROM items
WHERE [조건문] 
AND id < [마지막 조회 ID] # 직전 조회 결과의 마지막 id
ORDER BY id DESC
LIMIT [페이지 사이즈]
```

이전에 조회된 결과를 한번에 건너뛸 수 있게 **마지막 조회 결과의 ID를 조건문에 사용하는 것**으로 매번 이전 페이지 전체를 건너 뛴다.

즉, 아무리 페이지가 뒤로 가더라도 처음 페이지를 읽은 것과 동일한 성능을 가지게 된다.

기존 구현 목표가 **무한 스크롤** 에 사용하는 것이기 때문에 No-OffSet 을 구현하도록 한다.

기존 no off-set 페이징 처리 코드

```SQL
    @Query("SELECT p FROM Place p WHERE p.placeType = :placeType AND p.placeLocation LIKE %:placeLocation%")
    Page<Place> findAllByPlaceTypeAndPlaceLocationContaining(@Param("placeType") PlaceType placeType, 
                                                             @Param("placeLocation") String placeLocation,
                                                                                      Pageable pageable);
```

```java
   // ... 좋아요 수 (Sort.By) 기준으로 내림차순 정렬
   Pageable pageable = PageRequest.of(pageNum, 10, Sort.by(Sort.Direction.DESC, "placeHeart"));
```

위와 같이 쿼리 이외에 정렬 하는 로직을 추가했었다.

하지만 이 코드는 같은 장소를 여러번 출력하는 오류가 있었고, 이유는 위의 좋아요 수는 고유의 값이 아니기 때문에 중복되어 출력할 우려가 있다고 한다.
placeId 로 정렬하는 방법은 DB 에 저장하는 과정에서 숙소 , 식당 , 명소 순으로 저장되었기 때문에 우리가 원하는 세 타입의 여행지의 순서가 섞이길 바라는 서비스 방향과는 거리가 있다고 생각해서 필터 대상에서는 제외했다.

차선으로 택한 방법은 placeName 의 가나다 순으로 정렬하는 방식을 택했고, 좋아요 수를 우선적으로 정렬한 뒤에 같은 값이 있을 경우 여행지 이름으로 한번 더 정렬하려고 한다. 그리고 로직 또한 쿼리에 직접적으로 요청하도록 변경했다.

개선된 페이징 처리 코드

```SQL
    @Query("SELECT p FROM Place p WHERE p.placeType = :placeType AND p.placeLocation LIKE %:placeLocation%" + "ORDER BY p.placeHeart DESC, p.placeName ASC")
    Page<Place> findAllByPlaceTypeAndPlaceLocationContainingOrdered(@Param("placeType") PlaceType placeType, 
                                                             @Param("placeLocation") String placeLocation,
                                                                                      Pageable pageable);
```