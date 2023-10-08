게시판 내 글이나 자료들을 나열할 때 List 값으로 단순히 나열할 수도 있지만, 시각적으로나 실용적으로 편리한 게시글 목록 Paging 하기 

Paging 하는 2가지 방법 중에서 하나를 채택하는 것으로 했다.

1. OffSet
    - 페이지의 위치를 찾기 위해 값을 추가로 더해주어서 각 페이지가 몇번째 페이지인지 
    주소 값을 추가로 보유하고 있다.

1. No-OffSet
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

---

코드 실행 이후 테스트 과정에서 Page 내에 중복되는 엔티티가 확인되었다.

기존의 JPA 메서드 쿼리는
```SQL
@Query("SELECT p FROM Place p WHERE p.placeType = :placeType AND p.placeLocation LIKE %:placeLocation%")
Page<Place> findAllByPlaceTypeAndPlaceLocationContaing
(@Param("placeType") PlaceType placeType, @Param("placeLocation") String placeLocation, Pageable pageable);
```

```java
Pageable pageable = PageRequest.of(pageNum, 10, Sort.by(Sort.Direction.DESC, "placeHeart"));
```

JPA 로 페이징 처리를 한 뒤 `Sort.by(Sort.Direction.DESC, "placeHeart")` 를 통해 좋아요 수가 높은 순으로 정렬을 했다.
중복된 값이 발생하는 원인이 이 코드였던 것으로 확인했는데, 이유는
좋아요 값은 똑같은 값이 있을 수 있는 요소이기 때문에 중복된 값을 출력할 수 있다고 한다.

JPA 에서 Order by 를 추가하여 자체 필터링을 요청하고 placeName 의 가나다 순으로 정렬했다.
```SQL
@Query("SELECT p FROM Place p WHERE p.placeType = :placeType AND p.placeLocation LIKE %:placeLocation%" + "ORDER BY p.placeHeart DESC, p.placeName ASC")
Page<Place> findAllByPlaceTypeAndPlaceLocationContaingOrdered
(@Param("placeType") PlaceType placeType, @Param("placeLocation") String placeLocation, Pageable pageable);
```