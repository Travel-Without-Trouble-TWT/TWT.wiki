Course List 정렬 방식은 반드시 도착 예정 시간 순으로 정렬되기 때문에, 

새로운 여행지를 추가했을 때 도착 예정 시간 값을 00:00 으로 지정해줄 경우 맨 앞으로 정렬된다.

다만 정렬을 위해 값을 넣어줘야하므로 당일 23:59으로 지정해서 당일 여행지 리스트에 추가한다.

23:59 로 같은 값일 경우 늦게 들어온 여행지 코스가 후순위로 자동 정렬된다.

```java
@Transactional
    public Schedule addNewCourse(AddNewCourse course) {
        Schedule schedule = scheduleRepository.findById(course.getScheduleId())
                .orElseThrow(() -> new ScheduleException(NOT_REGISTERED_SCHEDULE));

        DaySchedule daySchedule = schedule.getDayScheduleList().get(course.getWhen());
        LocalDateTime time = daySchedule.getDay().atTime(LocalTime.of(23, 59)); // 23 : 59 시간 설정

        Place place = placeRepository.findById(course.getPlaceId())
                .orElseThrow(() -> new PlaceException(WRONG_ADDRESS));

        Course addCourse = Course.builder()
                .placeName(place.getPlaceName())
                .placeType(place.getPlaceType())
                .latitude(place.getLatitude())
                .longitude(place.getLongitude())
                .arriveAt(time)
                .placeId(place.getId())
                .build();

        daySchedule.addCourse(addCourse);
        daySchedule.calculateLatitude(addCourse.getLatitude(), addCourse.getLongitude());
        saveDaySchedule(daySchedule);
        setDistance(daySchedule.getCourseList());

        return schedule;
    }
```

```java
public void saveDaySchedule(DaySchedule daySchedule) { // 시간 순 정렬
        daySchedule.getCourseList().sort(Comparator.comparing(Course::getArriveAt));
        dayScheduleRepository.save(daySchedule);
    }
```