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