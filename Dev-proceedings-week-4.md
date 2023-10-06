**1. 일정 상세 페이지 내 유저간 공유 및 동시 작업 기능**

<img src='https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/c63776ae-a652-48b0-b34d-5b3764fa664d' width="500" height="700">


- 우측 공유 버튼을 눌러서 유저(친구)를 초대하고 수락하고 들어오면 같이 스케줄을 실시간 조정이 가능한 페이지 구현
- 자료가 거의 없어..🥲 다른 프로젝트의 메인 기능 정도라 러닝커브가 필요할 수 있다.
    - 서칭해본 후 제일 좋은 깃 소스 링크 → [프론트엔드](https://github.com/kjsu0209/Refresheet_frontend) 
[백엔드](https://github.com/kjsu0209/Refresheet_backend/tree/master)
- 절대적인 마감 기간을 정하진 않았지만 무리하게 길어지면 늘어질 수도 있으니 논의 후 결정하기 !

**2. S3 이미지 삽입 방식**

<img src='https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/695d9512-499d-458c-a8e7-b28e514a1bd7' width="600" height="400">

- Content-Type 속성이 multipart/form-data 로 지정
- Content-Type이 multipart/form-data로 지정되어야 함
- 파일 데이터의 구분은 boundary에 지정되어 있는 문자열 이용
- `--` 는 body의 끝을 알리는 의미

**3. 지도 API 비교**

- 구글맵 : 장소를 통해 사용자에게 위치 이름, 주소, 평점, 리뷰, 연락처 정보, 분위기에 대한 정보를 제공 ⇒ 국내 정보에 대해선 정확하진 않음
- 네이버맵 : 국내 한정 정확한 정보 제공
   - 정적 지도 제공: Static Map REST API를 호출하여 요청한 지도 이미지를 받을 수 있습니다. 지도 크기, 지도 유형, 지도 형식, 줌 레벨, 해상도, 마커, 언어, 대중교통 정보 등을 요청 파라미터로 전달함으로써 다양한 지도 이미지를 생성할 수 있습니다. CDN 캐시 무효화를 위한 Data version API를 추가 제공하며, HTTP Referer 기반 인증도 지원합니다.
   - 경로 데이터 제공: Directions 5 REST API, Directions 15 REST API를 호출하여 경로 데이터를 조회할 수 있습니다. 탐색 옵션에 따라 최적 경로, 최단 경로, 편한 경로, 경제적인 경로, 자동차 우선도로 회피 경로를 조회할 수 있습니다. Directions 5 API는 경유지를 최대 5개 추가 가능하고, Directions 15 API는 경유지를 최대 15개까지 추가 가능합니다.
   - 주소-좌표값 변환 기능 제공: Geocoding REST API나 Web Dynamic Map의 Geocoder 서브 모듈을 사용하여 지번주소, 도로명 주소를 지도 좌표로 변환할 수 있습니다.
   - 좌표값-주소 변환 기능 제공: Reverse Geocoding REST API나 Web Dynamic Map의 Geocoder 서브 모듈을 사용하여 지도 좌표를 지번주소, 도로명주소, 법정동, 행정동 정보로 변환할 수 있습니다.
- 카카오맵 : - 국내 한정 정확한 정보 제공
    - `clusterer`: 마커를 클러스터링 할 수 있는 [클러스터러](https://apis.map.kakao.com/web/documentation/#MarkerClusterer)
    - `services`: [장소 검색](https://apis.map.kakao.com/web/documentation/#services_Places) 라이브러리 입니다.
    - `drawing`: 지도 위에 마커와 그래픽스 객체를 쉽게 그릴 수 있게 그리기 모드를 지원하는 [drawing](https://apis.map.kakao.com/web/documentation/#drawing) 라이브러리 입니다.

**4.레퍼런스**

[S3 이미지 업로드](https://develop-writing.tistory.com/128)

[S3 리액트 유튜브](https://youtu.be/_TPIddmgjv4)

[S3 이미지 업로드](https://velog.io/@jellyjw/axios%EB%A1%9C-s3%EC%97%90-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C)

[Google Docs 같은 실시간 협업 에디터를 만드는 방법](https://hackerwins.github.io/2019-04-16/co-editor) → 내용이 너무 어려워😂