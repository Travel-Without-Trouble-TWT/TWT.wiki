일정 기간 및 날짜가 변경되는 경우 당일 일정 코스마다 값들이 변경되어야하고, 일 수가 늘어나는 경우보다 줄어드는 때에 로직이 생각보다 복잡했다.

기간을 줄이더라도 기존에 추가했던 여행지는 그대로 모두 추가해주면서 유저가 최대한 그 안에서 조율할 수 있는 기회를 제공하고 싶었기 때문에 일자가 부족하다면 마지막 날에 모든 여행지를 몰아 넣어 주기로 했다.

```java
@Transactional
    public Schedule changeTravelDate(HttpServletRequest request, SetDateDto dto) {
        String token = request.getHeader("Authorization").replace("Bearer ", "");
        String email = jwtTokenProvider.getPayloadSub(token);

        Member member = memberRepository.findByEmail(email)
                .orElseThrow(() -> new MemberException(USER_NOT_FOUND));

        Schedule schedule = scheduleRepository.findById(dto.getScheduleId())
                .orElseThrow(() -> new ScheduleException(NOT_REGISTERED_SCHEDULE));

        String startDate = dto.getStartAt();
        String endDate = dto.getEndAt();
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy.MM.dd"); // 프론트에서 날짜 값을 해당 형식으로 받는다.

        LocalDate parseStart = LocalDate.parse(startDate, formatter);
        LocalDate parseEnd = LocalDate.parse(endDate, formatter);
        int days = (int) ChronoUnit.DAYS.between(parseStart, parseEnd) + 1;

        schedule.updateDate(parseStart, parseEnd, days);
        
         // ... 이전 코드 ( 기간이 길거나 같을 때는 생략 )

            if (days < dayScheduleList.size()) { // 변경된 기간이 더 짧을 때
                if (days == 1) { // 변경 후 기간이 당일 여행일 때
                    DaySchedule daySchedule = dayScheduleList.get(0);
                    daySchedule.changeDate(parseStart);
                    LocalDateTime time = parseStart.atTime(23, 59);
                    List<Course> courseList = daySchedule.getCourseList();
                    for (int i = 0; i < courseList.size(); i++) {
                        Course course = courseList.get(i);
                        course.setTime(time);
                    }
                    for (int j = 1; j < dayScheduleList.size(); j++) {
                        DaySchedule oldDaySchedule = dayScheduleList.get(j);

                        for (int k = 0; k < oldDaySchedule.getCourseList().size(); k++) {
                            Course course = oldDaySchedule.getCourseList().get(k);
                            course.setTime(time);
                            courseList.add(course);
                            dayScheduleRepository.save(daySchedule);
                            daySchedule.calculateLatitude(course.getLatitude(), course.getLongitude());
                        }
                    }
                    dayScheduleService.setDistance(courseList);
                    for (int x = 1; x < dayScheduleList.size(); x++) {
                        dayScheduleRepository.delete(dayScheduleList.get(x));
                    }
                    dayScheduleRepository.save(daySchedule);
                } else { // 변경 후 길이가 더 짧지만 1 은 아닐 때
                    for (int i = 0; i < days; i++) {
                        LocalDate date = parseStart.plusDays(i);
                        DaySchedule daySchedule = dayScheduleList.get(i);
                        daySchedule.changeDate(date);

                        LocalDateTime time = date.atTime(23, 59);
                        List<Course> courseList = daySchedule.getCourseList();
                        for (int j = 0; j < courseList.size(); j++) {
                            Course course = courseList.get(j);
                            course.setTime(time);
                        }
                        dayScheduleRepository.save(daySchedule);
                    }
                    DaySchedule daySchedule = dayScheduleList.get(days - 1);
                    for (int j = days; j < dayScheduleList.size(); j++) {
                        DaySchedule oldDaySchedule = dayScheduleList.get(j);

                        LocalDateTime time = parseEnd.atTime(23, 59);
                        List<Course> courseList = oldDaySchedule.getCourseList();
                        for (int k = 0; k < courseList.size(); k++) {
                            Course course = courseList.get(k);
                            course.setTime(time);

                            daySchedule.addCourse(course);
                            dayScheduleRepository.save(daySchedule);
                            daySchedule.calculateLatitude(course.getLatitude(), course.getLongitude());
                        }
                    }
                    dayScheduleRepository.save(daySchedule);

                    for (int k = dayScheduleList.size() - 1; k >= days; k--) {
                        dayScheduleRepository.delete(dayScheduleList.get(k));
                    }
                }
        } else {
            throw new MemberException(AUTHENTICATION_FAILURE);
        }
        scheduleRepository.save(schedule);
        return schedule;
    }
```