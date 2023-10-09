해당 날짜에 장소들이 없을 경우, ***장소를 추가해주세요***

클릭 시, 해당 지역선택 페이지로 넘어간다.

```tsx
<a
    href={`/search/${placeLocation}`}
    className="flex justify-center mr-10 text-gray text-sm"
  >
    장소를 추가해주세요.
</a>
```

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/e544bc27-dba8-4d45-8660-20520109e911" width="800" height="600">


✨ **추가 기능 구현**

해당 day별 여행지가 `3`개까지만 보이게끔 구현

나머지 데이터들은 더보기로 지도와 함께 보여주도록 함!

```tsx
<div className="col-span-7 lg:col-span-11 shadow-md shadow-gray rounded-md px-5 py-5">
  {item.courseList && (
    <>
      <Feeds
        setIsShowTimeModal={setIsShowTimeModal}
        setIsShowAlert={setIsShowAlert}
        data={
          isMoreOpen === item.id
            ? item.courseList
            : item.courseList.slice(0, 3)
        }
        placeLocation={schedule.travelPlace}
      />
      {isMoreOpen === item.id && item.courseList && (
        <CustomMap data={item} />
      )}
      {item.courseList.length > 3 && (
        <div className="flex justify-center mb-1 mt-2">
          <button
            className="text-sm"
            onClick={() => setIsMoreOpen(item.id)}
          >
            {isMoreOpen === item.id ? '닫기' : '더보기'}
          </button>
        </div>
      )}
    </>
  )}
</div>
```

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/a03593ad-374c-42ae-a4fb-97ab4ba2f677" width="800" height="600">