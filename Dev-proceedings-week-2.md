**1. DB 수집 계획**

  1) 숙소
     - [Booking](http://Booking.com) 크롤링 : 숙소뿐이지만 크롤링 허가된 정적 페이지라서 Jsoup 이용하여 크롤링 ✅
     - 숙소 주소 값이 너무 광범위하여 Kakao Maps API 로 숙소 이름 검색 후 주소 , 좌표 값을 받아오기로 결정
  2) 식당
     - Naver Search API 에서 식당 검색 후 Image API 로 이미지 주소 값까지 받아오기
  3) 명소
     - [한국관광공사 구석구석](https://korean.visitkorea.or.kr/main/main.do) 내 여행지 리스트 크롤링

**2. 참고 레퍼런스**
- [AWS 서버에 Spring, React 배포하기 1](https://velog.io/@choi-ju12g/Photorage-3.-React-Spring-%EC%9D%84-AWS-EC2-Nginx%EB%A1%9C-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B01)
- [AWS 서버에 Spring, React 배포하기 2](https://dwaejinho.tistory.com/entry/AWS-%ED%95%98%EB%82%98%EC%9D%98-EC2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4%EC%97%90-client-server-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%A0%84%EB%B6%80-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0-React-Spring-boot)