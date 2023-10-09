각 day별 장소마다 이동거리를 알기 쉽도록 지도에 거리가 나타나도록 구현

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/cb6c917d-97e7-4ac8-baba-82c26adfc613" width="800" height="800">

해당 기능은 카카오맵 api에서 제공하는 Polyline을 이용하여 좌표별로 선을 나타내도록 구현하였다.

```tsx
<Polyline
    path={paths} //긱 장소의 좌표리스트
    strokeWeight={3} // 선의 두께
    strokeColor={"#db4040"} // 선의 색깔
    strokeOpacity={1} // 선의 불투명도(0에서 1 사이값)
    strokeStyle={"solid"} // 선의 스타일
    onCreate={setClickLine}
/>
```

해당 장소별 마커는 **CustomOverlayMap** 이용

- `장소` ⇒ **핑크 pink-500**
- `맛집` ⇒ **파랑 blue**
- `숙소` ⇒ **노랑 amber-500**

~~카테고리 별로 다른 아이콘 이용~~

하려고 했으나 일정순서가 더 중요할 듯 싶어 순서로 변경

하려고 했으나 카테고리 + 순서 모두 구분하기 위해 기존 아이콘 배경색을 이용

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/7512607f-65d0-40d6-b3cc-a721c9cfce7b" width="600" height="400">


### ⭐️ 이슈
<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/cb7244f6-d33e-4ae3-b206-652457e4e7bd" width="600" height="600">

해당 일정의 마지막 장소는 로직 상 다음 장소가 없기 때문에 거리가 0으로 측정됨.

따라서, 마지막 리스트의 거리표시는 없애는 걸로..!! 결정

**구현방법**

해당 index를 사용하여 마지막 값인지 확인하고 마지막 아이템이 아닌 경우에만 거리를 표시하도록 구현

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/5a4eded3-683c-4bde-b527-7b130c257f8e" width="600" height="600">
