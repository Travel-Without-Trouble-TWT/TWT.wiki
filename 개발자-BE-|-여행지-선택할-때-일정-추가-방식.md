플랫폼 서비스를 개발하는 데에 있어서 가장 중요한 요소는 “유저에게 편리한 서비스 환경을 구축하는 것” 이라는 점을 다시금 느꼈다.  

여러가지 API 구현 방식을 제시하고 피드백 받는 과정 중에, 이 코드가 좋은 코드가 맞을까? 또는 이 방식보다는 다른 방식이 좀 더 이후에 프로젝트를 진행하면서 편하지 않을까? 라는 생각을 여러번 했다.

의견 조율 과정 후에 나에게 문제점을 찾았다.  개발자가 어떻게 편하게 진행할 수 있을지는 고민했지만 유저에게 편한 서비스인지는 고려하지 않았다는 것이다. 

여행지 추가 API 구현 이후 다른 페이지를 진행함에 있어서는 개발자의 입장이 아닌 사용하는 유저의 시선에서 다시 한번 생각해볼 수 있게 되었다.

스케줄 최초 생성 API

```Java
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