스케줄 기간 변경하는 API 의 진행 방식을 기반으로 작성하였다.

```java
public Schedule saveShareSchedule(HttpServletRequest request, SaveSharedScheduleDto dto) {
        String token = request.getHeader("Authorization").replace("Bearer ", "");
        String email = jwtTokenProvider.getPayloadSub(token);

        Member member = memberRepository.findByEmail(email)
                .orElseThrow(() -> new MemberException(USER_NOT_FOUND));

        Schedule schedule = scheduleRepository.findById(dto.getScheduleId())
                .orElseThrow(() -> new ScheduleException(ScheduleErrorMessage.NOT_REGISTERED_SCHEDULE));

        List<DaySchedule> dayScheduleList = dayScheduleRepository.findAllBySchedule(schedule);
        List<DaySchedule> newDayScheduleList = new ArrayList<>();

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd"); // 프론트에서 날짜 값을 해당 형식으로 받는다.
        LocalDate startAt = LocalDate.parse(dto.getStartAt(), formatter);
        LocalDate endAt = LocalDate.parse(dto.getEndAt(), formatter);
        int days = (int) ChronoUnit.DAYS.between(startAt, endAt) + 1;

        Schedule newSchedule = Schedule.builder()
                .scheduleName(schedule.getScheduleName())
                .member(member)
                .travelPlace(schedule.getTravelPlace())
                .startAt(startAt)
                .endAt(endAt)
                .days(days)
                .scheduleImageUrl(schedule.getScheduleImageUrl())
                .dayScheduleList(newDayScheduleList)
                .build();
        scheduleRepository.save(newSchedule);

        if (days > schedule.getDays()) { // 바꾼 후 기간이 기존 기간보다 더 길 때
            for (int i = 0; i < dayScheduleList.size(); i++) {
                DaySchedule daySchedule = dayScheduleList.get(i);
                LocalDate date = startAt.plusDays(i);
                List<Course> newCourseList = new ArrayList<>();
                for (int j = 0; j < daySchedule.getCourseList().size(); j++) {
                    LocalDateTime arriveAt = date.atTime(LocalTime.of(23, 59));
                    Course course = daySchedule.getCourseList().get(j);
                    Course newCourse = Course.builder()
                            .placeId(course.getPlaceId())
                            .placeType(course.getPlaceType())
                            .longitude(course.getLongitude())
                            .latitude(course.getLatitude())
                            .arriveAt(arriveAt)
                            .distance(course.getDistance())
                            .placeName(course.getPlaceName())
                            .build();
                    newCourseList.add(newCourse);
                }
                DaySchedule newDaySchedule = DaySchedule.builder()
                        .schedule(newSchedule)
                        .day(date)
                        .dateNumber(i + 1)
                        .courseList(newCourseList)
                        .averageLatitude(daySchedule.getAverageLatitude())
                        .averageLongitude(daySchedule.getAverageLongitude())
                        .totalLatitude(daySchedule.getTotalLatitude())
                        .totalLongitude(daySchedule.getTotalLongitude())
                        .build();
                dayScheduleRepository.save(newDaySchedule);
                newDayScheduleList.add(newDaySchedule);
            }
            for (int j = dayScheduleList.size(); j < days; j++) {
                LocalDate date = startAt.plusDays(j);
                List<Course> courseList = new ArrayList<>();
                DaySchedule newDaySchedule = DaySchedule.builder()
                        .dateNumber(j + 1)
                        .day(date)
                        .schedule(newSchedule)
                        .courseList(courseList)
                        .build();
                dayScheduleRepository.save(newDaySchedule);
                newDayScheduleList.add(newDaySchedule);
            }
            newSchedule.changeDayScheduleList(newDayScheduleList);
            scheduleRepository.save(newSchedule);
        }

        if (days == schedule.getDays()) { // 기간이 같을 때
            for (int i = 0; i < dayScheduleList.size(); i++) {
                DaySchedule daySchedule = dayScheduleList.get(i);
                LocalDate date = startAt.plusDays(i);
                List<Course> newCourseList = new ArrayList<>();
                for (int j = 0; j < daySchedule.getCourseList().size(); j++) {
                    LocalDateTime arriveAt = date.atTime(LocalTime.of(23, 59));
                    Course course = daySchedule.getCourseList().get(j);
                    Course newCourse = Course.builder()
                            .placeId(course.getPlaceId())
                            .placeType(course.getPlaceType())
                            .longitude(course.getLongitude())
                            .latitude(course.getLatitude())
                            .arriveAt(arriveAt)
                            .distance(course.getDistance())
                            .placeName(course.getPlaceName())
                            .build();
                    newCourseList.add(newCourse);
                }
                DaySchedule newDaySchedule = DaySchedule.builder()
                        .schedule(newSchedule)
                        .day(date)
                        .dateNumber(i + 1)
                        .courseList(newCourseList)
                        .averageLatitude(daySchedule.getAverageLatitude())
                        .averageLongitude(daySchedule.getAverageLongitude())
                        .totalLatitude(daySchedule.getTotalLatitude())
                        .totalLongitude(daySchedule.getTotalLongitude())
                        .build();
                dayScheduleRepository.save(newDaySchedule);
                newDayScheduleList.add(newDaySchedule);
            }
            newSchedule.changeDayScheduleList(newDayScheduleList);
            scheduleRepository.save(newSchedule);
        }

        if (days < schedule.getDays()) { // 변경된 기간이 더 짧을 때
            if (days == 1) { // 당일치기일 때
                LocalDateTime arriveAt = startAt.atTime(LocalTime.of(23, 59));
                List<Course> newCourseList = new ArrayList<>();
                double totalLatitude = 0;
                double totalLongitude = 0;
                for (int i = 0; i < dayScheduleList.size(); i++) {
                    DaySchedule daySchedule = dayScheduleList.get(i);
                    totalLongitude += daySchedule.getTotalLongitude();
                    totalLatitude += daySchedule.getTotalLatitude();
                    for (int j = 0; j < daySchedule.getCourseList().size(); j++) {
                        Course course = daySchedule.getCourseList().get(j);
                        Course newCourse = Course.builder()
                                .placeId(course.getPlaceId())
                                .placeType(course.getPlaceType())
                                .longitude(course.getLongitude())
                                .latitude(course.getLatitude())
                                .arriveAt(arriveAt)
                                .distance(course.getDistance())
                                .placeName(course.getPlaceName())
                                .build();
                        newCourseList.add(newCourse);
                    }
                }
                dayScheduleService.setDistance(newCourseList);

                DaySchedule newDaySchedule = DaySchedule.builder()
                        .schedule(newSchedule)
                        .day(startAt)
                        .dateNumber(1)
                        .courseList(newCourseList)
                        .averageLatitude(totalLatitude / dayScheduleList.size())
                        .averageLongitude(totalLongitude / dayScheduleList.size())
                        .totalLatitude(totalLatitude)
                        .totalLongitude(totalLongitude)
                        .build();
                dayScheduleRepository.save(newDaySchedule);
                newDayScheduleList.add(newDaySchedule);

                newSchedule.changeDayScheduleList(newDayScheduleList);
                scheduleRepository.save(newSchedule);
            } else {
                for (int i = 0; i < days; i ++) {
                    DaySchedule daySchedule = dayScheduleList.get(i);
                    LocalDate date = startAt.plusDays(i);
                    List<Course> newCourseList = new ArrayList<>();
                    for (int j = 0; j < daySchedule.getCourseList().size(); j++) {
                        LocalDateTime arriveAt = date.atTime(LocalTime.of(23, 59));
                        Course course = daySchedule.getCourseList().get(j);
                        Course newCourse = Course.builder()
                                .placeId(course.getPlaceId())
                                .placeType(course.getPlaceType())
                                .longitude(course.getLongitude())
                                .latitude(course.getLatitude())
                                .arriveAt(arriveAt)
                                .distance(course.getDistance())
                                .placeName(course.getPlaceName())
                                .build();
                        newCourseList.add(newCourse);
                    }
                    DaySchedule newDaySchedule = DaySchedule.builder()
                            .schedule(newSchedule)
                            .day(date)
                            .dateNumber(i + 1)
                            .courseList(newCourseList)
                            .averageLatitude(daySchedule.getAverageLatitude())
                            .averageLongitude(daySchedule.getAverageLongitude())
                            .totalLatitude(daySchedule.getTotalLatitude())
                            .totalLongitude(daySchedule.getTotalLongitude())
                            .build();
                    dayScheduleRepository.save(newDaySchedule);
                    newDayScheduleList.add(newDaySchedule);
                }
                LocalDate date = startAt.plusDays(days - 1);
                LocalDateTime arriveAt = date.atTime(LocalTime.of(23, 59));
                List<Course> newCourseList = new ArrayList<>();
                double totalLatitude = 0;
                double totalLongitude = 0;
                for (int i = days; i < dayScheduleList.size(); i++) {
                    DaySchedule daySchedule = dayScheduleList.get(i);
                    totalLongitude += daySchedule.getTotalLongitude();
                    totalLatitude += daySchedule.getTotalLatitude();
                    for (int j = 0; j < daySchedule.getCourseList().size(); j++) {
                        Course course = daySchedule.getCourseList().get(j);
                        Course newCourse = Course.builder()
                                .placeId(course.getPlaceId())
                                .placeType(course.getPlaceType())
                                .longitude(course.getLongitude())
                                .latitude(course.getLatitude())
                                .arriveAt(arriveAt)
                                .distance(course.getDistance())
                                .placeName(course.getPlaceName())
                                .build();
                        newCourseList.add(newCourse);
                    }
                }
                dayScheduleService.setDistance(newCourseList);

                DaySchedule newDaySchedule = DaySchedule.builder()
                        .schedule(newSchedule)
                        .day(date)
                        .dateNumber(days)
                        .courseList(newCourseList)
                        .averageLatitude(totalLatitude / dayScheduleList.size())
                        .averageLongitude(totalLongitude / dayScheduleList.size())
                        .totalLatitude(totalLatitude)
                        .totalLongitude(totalLongitude)
                        .build();
                dayScheduleRepository.save(newDaySchedule);
                newDayScheduleList.add(newDaySchedule);

                newSchedule.changeDayScheduleList(newDayScheduleList);
                scheduleRepository.save(newSchedule);
            }
        }
        return newSchedule;
    }
```