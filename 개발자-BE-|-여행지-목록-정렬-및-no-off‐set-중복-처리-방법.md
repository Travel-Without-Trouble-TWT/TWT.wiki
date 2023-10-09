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