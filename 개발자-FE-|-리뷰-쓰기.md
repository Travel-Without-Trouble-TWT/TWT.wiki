1. 별점 구현
2. 다중 이미지 등록 구현 (🔐 최대 업로드 할 수 있는 이미지를 9개로 제한)
    1. input 디자인을 바꾸기 위해 label 태그 사용
    2. 해당 label 태그에 onChange event 등록
    3. 이미지 데이터들 받아오기
    4. 받아온 이미지들을 순회하면서 **URL.createObjectUrl()**의 매개변수로 이미지를 넣고 상대경로를 반환 받는다
    5. 반환 받은 상대경로를 배열로 관리하고 useState를 통해 데이터를 관리
3. 리뷰 작성란 구현
4. 등록 버튼

모두 입력해야 버튼이 활성화되도록 구현

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/1ea988ca-614f-43ca-87b2-53c58c26d92d" width="600" height="400">
<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/b0594038-9cc4-4bed-95cc-e8f33840623d" width="600" height="400">

기능 구현 로직

```tsx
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