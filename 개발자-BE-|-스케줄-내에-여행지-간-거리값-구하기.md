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