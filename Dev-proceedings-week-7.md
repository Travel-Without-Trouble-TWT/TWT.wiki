**1. 🗓️ 일정 추가**

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/909b5553-683c-4629-a667-0a1222ba1cdf" width="600" height="400">

장소 상세 페이지의 일정추가 방식

1. 일정추가 버튼 클릭 시, 기존 일정 리스트 반환 + 새로운 일정 추가 (유저가 선택하게끔)
2. 만일 기존 일정  ⇒ scheduleId , day , placeId

선택 여행지 페이지의 일정추가 방식

1. 신규 일정 생성 시 스케줄 추가 api 양식
2. 기존 일정 선택시 위(장소 상세 페이지)와 동일

- 여행 날짜 먼저 보내주기
- 한번에 보내주기
    - 고려사항 : 기존 일정에 장소 및 day는 불가
    - 애초에 말도 안되는 모달창 구현,,,

```java
public class CreateScheduleDto { // 스케줄 생성 + 일정 추가 API 실행 DTO
    private String scheduleName;
    private String placeLocation;
    private String startAt;
    private String endAt;
    private Long placeId;
    private int when;
}
```

유저가 가진 schedule 중에서 `scheduleName` , `placeLocation` , `startAt` , `endAt` 이 같은 값을 가진 schedule 이 있다면 해당 schedule에 일정 추가하고, 같은 값을 가진 schedule 이 없다면 
새로운 schedule 을 생성해준다.
아래 **기존 일정** 에는 유저가 생성한 스케줄 중에 `placeLocation` 이 같은 Schedule List 를 불러온다.

```TypeScript
var str = dt.getFullYear()+'-'+(dt.getMonth()+1)+'-'+dt.getDate();
```

```TypeScript
Date.prototype.getInterval = function (otherDate) {
    var interval;
 
    if(this > otherDate)
        interval = this.getTime() - otherDate.getTime();
    else
        interval = otherDate.getTime() - this.getTime();
 
    return Math.floor(interval / (1000*60*60*24));
}
```

```TypeScript
Date.prototype.getInterval = function (otherDate) {
    var interval;
 
    if(this > otherDate)
        interval = this.getTime() - otherDate.getTime();
    else
        interval = otherDate.getTime() - this.getTime();
 
    return Math.floor(interval / (1000*60*60*24));
}
```

**2. 🏠 메인 페이지 API**
메인 페이지를 호출할 때 필요로 하는 데이터가 2가지이다.

1. Hot 한 여행지 TOP 10
2. 최근 종료된 스케줄 ( 페이징 )

**한 개의 API** **진행 방법**

EC2 서버에서 실행해본 결과 반복적인 에러가 발생해서 혹시나 하나의 페이지에 2개의 API를 호출하면 안되는 것인가,, 생각이 들었다.

- [리액트 이중 페이지네이션](https://medium.com/code-states/react%EC%97%90%EC%84%9C-%EC%9D%B4%EC%A4%91-%ED%8E%98%EC%9D%B4%EC%A7%80%EB%84%A4%EC%9D%B4%EC%85%98-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-1a6417620bcc)
    - 위의 여행지 Top 10 은 List 형태지만 Page 형식으로 페이징 처리해서 보내줄 수 있다.

**두 개의 API 진행 방법**

반드시 한 페이지에 API 가 하나만 사용되어야 한다는 건 아니었다. ~~(잘못 알고 있었어,,,)~~

- [리액트 여러 API 동시 호출하기](https://baegofda.tistory.com/215)

```JavaScript
import React, { useEffect, useState } from 'react';

function App() {
  const [api1Data, setApi1Data] = useState([]);
  const [api2Data, setApi2Data] = useState([]);

  useEffect(() => {
    async function fetchData() {
      try {
        // 첫 번째 API 호출
        const response1 = await fetch('https://api.example.com/endpoint1');
        const data1 = await response1.json();
        setApi1Data(data1);

        // 두 번째 API 호출
        const response2 = await fetch('https://api.example.com/endpoint2');
        const data2 = await response2.json();
        setApi2Data(data2);
      } catch (error) {
        console.error('API 호출 중 오류 발생: ' + error);
      }
    }

    fetchData();
  }, []); // 빈 배열을 전달하여 컴포넌트가 마운트될 때 한 번만 호출

  return (
    <div>
      {/* API1 데이터 표시 */}
      <h1>API1 Data</h1>
      <ul>
        {api1Data.map(item => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>

      {/* API2 데이터 표시 */}
      <h1>API2 Data</h1>
      <ul>
        {api2Data.map(item => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </div>
  );
}

export default App;
```

**3. 🌎 스케줄 상세 조회 여행 장소 간 거리 구하기**

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/86b04324-2332-4261-b0b7-103887d92b2e" width="500" height="600">

코스 index[n] 값에 index[n + 1] 의 좌표 간 거리값을 추가하여 `123km` 와 같이 두 좌표 사이 거리를 표시해줄 예정이다.

지구 좌표 간 최단거리 구하는 [하버사인 공식](https://kayuse88.github.io/haversine/) 을 이용

- 지구는 둥글기 때문에 위도(Latitude)와 경도(Longitude)로 이런 방법을 써서 구하면 오차가 생기게 된다.

```java
public static double distanceInKilometerByHaversine(double x1, double y1, double x2, double y2) {
    double distance;
    double radius = 6371; // 지구 반지름(km)
    double toRadian = Math.PI / 180;

    double deltaLatitude = Math.abs(x1 - x2) * toRadian;
    double deltaLongitude = Math.abs(y1 - y2) * toRadian;

    double sinDeltaLat = Math.sin(deltaLatitude / 2);
    double sinDeltaLng = Math.sin(deltaLongitude / 2);
    double squareRoot = Math.sqrt(
        sinDeltaLat * sinDeltaLat +
        Math.cos(x1 * toRadian) * Math.cos(x2 * toRadian) * sinDeltaLng * sinDeltaLng);

    distance = 2 * radius * Math.asin(squareRoot);

    return distance;
}
```

**3. 🌄 S3 이미지 파일 + Json 형태 데이터를 파라미터로 동시에 보내기**

```java
@PostMapping("/uploadFileAndJson")
    public String uploadFileAndJson(
            @RequestPart("file") MultipartFile file,
            @RequestPart("request") JsonClass jsonData) {
        // 파일 업로드와 JSON 데이터 처리 로직을 작성
        // file.getInputStream()를 사용하여 파일 데이터를 처리
        // jsonData 객체를 사용하여 JSON 데이터 처리

        return "File and JSON data uploaded successfully!";
    }
```

파일이 따로 없을 때 Json을 받기 위해서는 컨트롤러 API 에 `@RequestBody` 어노테이션을 추가해줘야한다. 

하지만 MultipartFile 과 함께 보낼 때는 `@RequestBody` 는 사용할 수 없다. ( 이미 multipart/form-data 에 `@RequestPart` 를 써야하기 때문 )

Json 데이터에도 `@RequestPart` 어노테이션을 추가해주고 사용한다.

프론트 로직
```TypeScript
export const postReviewFn = async (data: any, files: File) => {
  const formData = new FormData();

  const requestObj = {
    reviewComment: data.reviewComment,
    placeId: data.placeId,
    star: data.star,
  };

  const requestBlob = new Blob([JSON.stringify(requestObj)], {
    type: 'application/json',
  });

  formData.append('request', requestBlob);
  for (let i = 0; i < files.length; i++) {
    formData.append('files', files[i]);
  }

  const response = authApi.post('/review/place', formData, {
    headers: {
      'Content-Type': 'multipart/form-data',
    },
  });
  return response;
};
```

참고자료 : https://pobsiz.tistory.com/12

📌 **FIle vs FileList**

- FileList

input 요소의 files 속성 : `FileList`를 반환하는 `files` 특성이 있어서 파일의 목록에 접근할 수 있음

Drag and Drop API의 DataTransfer

- File

https://www.taeny.dev/file-object

**lastModified** : 마지막 수정 날짜 number타입으로 반환 (없을 경우, 현재 시간)

**name** : 단순 파일의 이름 string타입으로 반환 (경로는 포함하지 않는다.)

**size** : 64비트 정수의 바이트 단위 파일의 크기 number타입으로 반환

**type** : 문자열인 파일의 `MIME` 타입 string타입으로 반환

추가 ) file 객체 URL을 생성해서 해당 file에 접근하는 방법

1️⃣ **createObjectURL()**

2️⃣ **revokeObjectURL()**

****FileReader로 접근****

FileReader 객체는 비동기적으로 file을 읽고 저장하는 것을 가능하게 해준다.

1️⃣ **FileReader.abort()** : 파일 읽기를 중단함.

2️⃣ **FileReader.readAsArrayBuffer()** : 파일을 읽고, result속성에 파일의 ArrayBuffer 형태를 저장.

> 데이터를 일정한 크기로 잘라 서버로 보낼 때 사용.
> 

3️⃣ **FileReader.readAsBinaryString()** : 파일을 읽고, result속성에 파일의 원시 이진 데이터 형태를 저장.

4️⃣ **FileReader.readAsDataURL()** : 파일을 읽고, result속성에 파일을 나타내는 URL을 저장.

5️⃣ **FileReader.readAsText()** : 파일을 읽고, result속성에 파일의 텍스트 문자열 형태를 저장.

그리고 FileReader는 비동기 매커니즘을 사용하기 때문에, 이벤트핸들러를 등록하여 사용할 수도 있다. 총 6개의 이벤트핸들러를 사용할 수 있다.

1️⃣ **FileReader.onabort** : 읽기 중단 시, 트리거 됨.

2️⃣ **FileReader.onerror** : 읽는 도중 오류 발생시, 트리거 됨.

3️⃣ **FileReader.onload** : 읽기 완료 시(성공만), 트리거 됨.

4️⃣ **FileReader.onloadstart** : 읽기 시작 시, 트리거 됨.

5️⃣ **FileReader.onloadend** : 읽기 완료 시(성공,실패), 트리거 됨.

6️⃣ **FileReader.onprogress** : 읽는 도중, 트리거 됨.

****Blob 객체****

지금까지 File 객체의 읽기전용 속성들과, URL로 접근 혹은 FileReader객체 메소드를 이용해서 접근하는 방법에 대해서 알아보았는데, 그럼 사용자로부터 입력받은 file을 다른 곳으로 전송하려면 어떻게 할까? 이럴 때는 Blob (Binary large object)객체를 이용하면 된다.

사실 File 인터페이스도 사용자에게 file의 형태를 입력값으로 받기 위해서 Blob 인터페이스를 확장한 것이고, 모든 blob 기능을 상속한다. 그래서 blob객체도 file객체와 비슷한 형태를 가진다.

blob은 file객체의 name, lastModified 속성이 없고 size와 type(MIME)속성만 갖는다.

그럼 어떻게 blob객체를 생성해서 다른 곳으로 전송할까?

위에서 File객체의 실제 데이터에 **FileReader.readAsDataURL()**를 통하여 접근했을 때, 이런식의 URL 값이 출력되는 것을 확인할 수 있었다.

사용자가 입력한 file을 접근하는 방법을 두가지로 알아보았고, 다시 재전송될 수 있는 blob객체로 만드는 법까지 알아보았다.
프론트엔드는 사용자로 하여금 View에서 넘어오는 action들을 처리하기 때문에, 여러 다양한 이벤트가 발생할 수 있고, 또한 요청하는 데이터의 형태도 다양할 수 있다. 이러한 action을 적절히 처리하는 것도 프론트엔드 개발자의 역량 중 하나가 아닐까 다시한번 생각해보았다.