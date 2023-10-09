<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/7a64e673-8f87-4298-82da-4220c5e74040">


장소 상세보기 후 유저가 이미 좋아요 를 누른 장소인지 확인

좋아요 확인 여부 응답 값에 likeIt : true / false 로 기록

```java
public Place detailPlace(HttpServletRequest request, HttpServletResponse response, String placeName) { 
// 특정 장소 상세 보기 + 유저가 좋아요를 눌렀는지 체크
    String token = request.getHeader("Authorization").replace("Bearer ", "");
    String email = jwtTokenProvider.getPayloadSub(token);

    Member member = memberRepository.findByEmail(email)
            .orElseThrow(() -> new MemberException(USER_NOT_FOUND));

    Place place = placeRepository.findByPlaceName(placeName)
            .orElseThrow(() -> new PlaceException(WRONG_ADDRESS));

    if(heartRepository.findByMemberAndPlaceId(member, place.getPlaceName()).isPresent()) {
        response.addHeader("likeIt", "true");
    } else {
        response.addHeader("likeIt", "false");
    }

    return place;
}
```