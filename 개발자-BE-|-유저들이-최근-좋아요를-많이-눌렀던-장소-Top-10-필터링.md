좋아요 Entity 에 좋아요 누른 날짜 값을 추가하고 한 달 동안 인기있었던 여행지를 내림차순 정렬하여 10 개를 뽑았다.

자바 코드

```java
public List<Place> searchTopTenPlace() {
        LocalDate endLocalDate = LocalDate.now().plusDays(1);
        LocalDate startLocalDate = endLocalDate.minusMonths(1);

        Date endDate = java.sql.Date.valueOf(endLocalDate);
        Date startDate = java.sql.Date.valueOf(startLocalDate);

        List<Object []> heartList = heartRepository.findTopPlacesByLikesInLastMonth(startDate, endDate);

        List<Place> placeList = new ArrayList<>();

        for (Object [] heart : heartList) {
            Long placeId = (Long) heart[0];
            Place place = placeRepository.findById(placeId).get();
            placeList.add(place);
        }

        int maxResults = 10;
        if (placeList.size() > maxResults) {
            placeList = placeList.subList(0, maxResults);
        }

        return placeList;
    }
```