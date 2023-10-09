다른 사람들이 올린 일정들이 마음에 들었다면??

해당 일정을 참고하거나 자기가 원하는 대로 수정할 것이라는 가정 하에 다음과 같은 공유 버튼을 만들게 되었다.

사실 해당 공유 버튼은 카카오 API를 이용한 말 그대로 카카오톡 기반 공유 기능을 하려고 하였으나 meta 태그 중 오픈 그래프 기능을 있다는 것을 확인하고 해당 기능을 이용하는 걸로 변경하였다.

 

**오픈 그래프란?**

메타 정보에 해당하는 제목, 설명, 문서 타입, 대표 URL, 이미지 등을 통일해서 쓸 수 있도록 정의한 프로토콜로 요약된 내용을 최적화된 상태로 게시가 가능하다.

```tsx
<meta property="og:title" content="TWT-TogetherWithoutTrouble" />
  <meta property="og:url" content="http://13.124.68.229" />
  <meta property="og:type" content="website">
  <meta property="og:image" content="/assets/logo.png" />
  <meta property="og:description" content="여러분의 여행 플래너 트윗입니다." />
```

트위터나 모바일 앱도 따로 설정이 가능하다.

```tsx
<meta name="twitter:card" content="트위터 카드 타입(요약정보, 사진, 비디오)" /> 
<meta name="twitter:title" content="콘텐츠 제목" /> 
<meta name="twitter:description" content="웹페이지 설명" /> 
<meta name="twitter:image" content="표시되는 이미지 " />
```

```tsx
<--iOS-->
<meta property="al:ios:url" content=" ios 앱 URL" />
<meta property="al:ios:app_store_id" content="ios 앱스토어 ID" /> 
<meta property="al:ios:app_name" content="ios 앱 이름" /> 
<--Android-->
<meta property="al:android:url" content="안드로이드 앱 URL" />
<meta property="al:android:app_name" content="안드로이드 앱 이름" />
<meta property="al:android:package" content="안드로이드 패키지 이름" /> 
<meta property="al:web:url" content="안드로이드 앱 URL" />
```

해당 공유 버튼에 대한 기능들은 다음과 같다.

버튼 클릭 시, 날짜 선택이 가능한 모달 창을 띄워 일정을 새로 등록하게끔 구현하였다.

기존 일정에 추가도.. 가능하겠지만 아무래도 모든 일정들을 복사 + 붙여넣기 하는 것이기 때문에 먼저 새로운 일정으로 등록한 뒤, 유저가 마음껏 수정하는 게 낫지 않을까 싶어 새로운 일정으로 등록으로 구현하였다.