```java
public class DaySchedule {
// ... 엔티티

@PrePersist
    public void setDistance() {
        for (int i = 0; i < this.courseList.size() - 1; i++) {
            double x1 = this.courseList.get(i).getLatitude();
            double y1 = this.courseList.get(i).getLongitude();
            double x2 = this.courseList.get(i + 1).getLatitude();
            double y2 = this.courseList.get(i + 1).getLongitude();

            Course course = this.courseList.get(i);

            course.calculateDistance(x1, y1, x2, y2);
        }
    }
}
```

@PrePersist 를 통해 DaySchedule 엔티티가 DB에 저장될 때 마다 값을 새로 넣어준다.
- 유저가 순서를 임의로 계속 변경할 수도 있기 때문에



거리 구하기 위한 하버사인 공식

```java
public class Course {
// ...
	private double distance; // 다음 여행지와 거리


	public void calculateDistance(double x1, double y1, double x2, double y2) {
        double radius = 6371; // 지구 반지름(km)
        double toRadian = Math.PI / 180;

        double deltaLatitude = Math.abs(x1 - x2) * toRadian;
        double deltaLongitude = Math.abs(y1 - y2) * toRadian;

        double sinDeltaLat = Math.sin(deltaLatitude / 2);
        double sinDeltaLng = Math.sin(deltaLongitude / 2);
        double squareRoot = Math.sqrt(
                sinDeltaLat * sinDeltaLat +
                        Math.cos(x1 * toRadian) * Math.cos(x2 * toRadian) * sinDeltaLng * sinDeltaLng);

        this.distance = 2 * radius * Math.asin(squareRoot);
    }
}
```
