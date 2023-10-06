**1. 카테고리 범위 지정**


|도|시군|
|---|---|
|강원|강릉,속초,양양,춘천,홍천|
|경기|가평,양평,인천|
|인천|인천|
|전북|전주, 군산, 익산|
|전남|여수, 순천, 광양|
|충남|서산,태안|
|경북|경주,포항,울릉도(?),안동|
|대구|대구|
|경남|통영,거제|
|부산|부산|
|제주|제주,서귀포|

**구현한 검색창 이미지**

<img width="30%" src="https://user-images.githubusercontent.com/87015084/256305385-2f6147dc-d204-4bb5-82ed-742a7e024385.png"/>


**2. 알림 방식 선정**

> 🤔 알림 기능을 어디에 쓸 수 있을까?

- 일정이 곧 시작임을 알리기 /  ( 잊은 물건은 없는지 잘 챙겨요! , 날씨 등 )

알림 기능을 구현할 때 쓰이는 여러가지 방식 중 초기에 계획했던 웹소켓 활용은 충분히 가능하다.

양방향 통신을 모두 상시 연결하는 것이 불가능한 것은 아니지만 분,초 단위의 알림을 필요로 하는 것이 아니라

여행 출발 전 날에 알림을 받을 수만 있다면 된다. 그렇다면 꼭 웹소켓을 사용하는 것이 아닌 다른 방식을 채택해도 된다.

- **구현 방법**

   - Polling

   - SSE ( Server Sent Event ) ✅

   - Web-Socket

Spring Boot 의 `@Scheduled` 어노테이션을 통해서 여행 계획 테이블에 매일 00시에 D DAY - 1 인 값을 찾고 알림을 띄우는 방식도 채택 가능하다.

이러한 다른 기술이 있었고 이 기능을 채택하는 것이 더 효율이 좋지만 웹소켓에 대해 배우는 목적으로 웹소켓을 채택할 경우에 다른 것에 대해 설명할 수 있도록 알아두기 😁

> 채택한 알림 SSE 란 ?
<img width="50%" src="https://ssup2.github.io/images/theory_analysis/Web_Polling_Long_Polling_Server-sent_Events_WebSocket/Server-sent_Events.PNG"/>

**Server-sent Events 기법은 Web Browser 의 간섭없이 Server 에서 Web Browser 단방향으로 Event 를 전송하는 기법이다.**

- Web Browser 가 Server 의 Event 를 Subscribe 를 통해서 Server 의 Event 를 전송받는 기법이다.
- 일반적으로 JavaScript의 `EventSource()` 함수를 통해서 Server-Sent Event 를 이용할 수 있다. Internet Explore 와 같은 일부 Web Browser 에서 제대로 지원하지 않는다는 단점도 가지고 있다.