1. 새로운 일정추가
2. 기존에 존재하는 일정에 추가

⇒ 아코디언 형식으로 `day` 선택

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/3ef33b88-ec39-4a68-9d1b-89ce30a5f135">


**의문점**

만일 유저가 메인페이지로부터 상세페이지에 들어왔다면 여행 기간은 어떻게 알고 일별로 일정 추가를 할 수 있는지?

⇒ UI 변경

기존 일정에 추가할 건지, 새롭게 추가할건지 유저가 선택하게끔

만일 기존 일정이라면 ⇒ `scheduleId` , `day` , `placeId` 넘겨줌

새로운 일정이라면 ⇒ 캘린더로 시작일과 마지막일을 선택하도록 구현하고 day 선택까지


<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/1ba74b01-91b3-48b0-852c-85ac7d5ad4aa">

**최종 변경 내용**

기존 일정에서 **해당 지역(도)**를 기준으로 일정 리스트들을 불러오도록 함

기존 일정을 선택한 후, 그 일정에 `day`들 반환하여 선택할 수 있도록 구현하였다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/3b86768e-5517-4351-9496-49333f8dfc69" width="800" height="600">