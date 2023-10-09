<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/6aa2d040-40d2-46cf-aea9-626a4880a209" width="1000" height="800">

`index`를 통해 순서 구분

**CustomMap** 컴포넌트로 분리

```tsx
<Map
        center={{
          lat: data.averageLatitude,
          lng: data.averageLongitude,
        }}
        style={{ width: '100%', height: '450px' }}
        level={3}
      >
```

해당 지도의 center값은 일정들의 **위/경도 값의 평균**으로 계산

⇒ 유저들이 최대한 보기 쉽도록 구현

level은 selected 페이지에서보다는 근접하게 `3`으로 지정