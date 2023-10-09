### 1. 새로운 일정을 추가할 때

```java
public Schedule createSchedule (HttpServletRequest request, CreateScheduleDto dto) {
        String token = request.getHeader("Authorization").replace("Bearer ", "");
        String email = jwtTokenProvider.getPayloadSub(token);

        Place place = placeRepository.findById(dto.getPlaceId())
                .orElseThrow(() -> new PlaceException(WRONG_ADDRESS));

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd"); // 프론트에서 날짜 값을 해당 형식으로 받는다.
        LocalDate startAt = LocalDate.parse(dto.getStartAt(), formatter);
        LocalDate endAt = LocalDate.parse(dto.getEndAt(), formatter);

        Member member = memberRepository.findByEmail(email)
                .orElseThrow(() -> new MemberException(USER_NOT_FOUND));
        int days = (int) ChronoUnit.DAYS.between(startAt, endAt) + 1;

        String defaultImage = defaultImageUrl.findDefaultImage(place.getPlaceLocation());

        Schedule schedule = Schedule.builder()
                .scheduleName(dto.getPlaceLocation() + " 여행")
                .startAt(startAt)
                .endAt(endAt)
                .travelPlace(dto.getPlaceLocation())
                .days(days)
                .member(member)
                .scheduleImageUrl(defaultImage)
                .build();

        Schedule schedule1 = scheduleRepository.save(schedule);

        List<DaySchedule> dayScheduleList = new ArrayList<>();

        for (int i = 0; i < days; i++) {
            List<Course> courseList = new ArrayList<>();
            LocalDate date = startAt.plusDays(i);
            DaySchedule daySchedule = DaySchedule.builder()
                    .schedule(schedule)
                    .dateNumber(i + 1)
                    .day(date)
                    .courseList(courseList)
                    .build();

            if (dto.getWhen() == i) {
                LocalDateTime time = date.atTime(LocalTime.of(23, 59));

                Course course = Course.builder()
                        .placeName(place.getPlaceName())
                        .placeType(place.getPlaceType())
                        .latitude(place.getLatitude())
                        .longitude(place.getLongitude())
                        .arriveAt(time)
                        .placeId(place.getId())
                        .build();

                daySchedule.addCourse(course);
                daySchedule.calculateLatitude(course.getLatitude(), course.getLongitude());
            }
            dayScheduleRepository.save(daySchedule);
            dayScheduleList.add(daySchedule);
        }


        schedule1.insertDays(days);
        schedule1.changeDayScheduleList(dayScheduleList);
        return schedule1;
    }
```

### 2. 기존 일정에 여행지 추가할 때

```java
@Transactional
    public Schedule addNewCourse(AddNewCourse course) { // 코스 추가
        Schedule schedule = scheduleRepository.findById(course.getScheduleId())
                .orElseThrow(() -> new ScheduleException(NOT_REGISTERED_SCHEDULE));

        DaySchedule daySchedule = schedule.getDayScheduleList().get(course.getWhen());
        LocalDateTime time = daySchedule.getDay().atTime(LocalTime.of(23, 59));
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

    public void saveDaySchedule(DaySchedule daySchedule) { // 시간 순 정렬
        daySchedule.getCourseList().sort(Comparator.comparing(Course::getArriveAt));
        dayScheduleRepository.save(daySchedule);
    }
```