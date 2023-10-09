<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/6a907d79-a58a-4147-bbaf-5c8a307f5ea3" width="1000" height="800">


multipart/form-data로 post요청을 보내기 위해 FormData 객체를 사용해야 한다.

⇒ 파일 업로드와 함께 텍스트 데이터를 같이 전송할 수 있다.

이미지 같은 멀티미디어 파일을 페이지 전환 없이 폼 데이터를 비동기로 제출 하고 싶을 때나, 자바스크립트로 좀더 **타이트**하게 폼 데이터를 관리하고 싶을때 formData 객체를 이용한다고 보면 된다.

**🔥 formData 주의사항**


함수를 이용해 데이터를 넣을시에 value는 문자열로만 입력 된다.

만일 문자열 이외의 데이터 타이을 넣으면 무시되고 문자열로 자동 변환 된다.

```tsx
import React, { Component } from 'react';

class FileUpload extends Component {
  constructor(props) {
    super(props);
    this.state = {
      files: null,
      reviewDto: {
        // ReviewDto 객체의 필드들을 여기에 초기화
      },
    };
  }

  handleFileChange = (event) => {
    const files = event.target.files;
    this.setState({ files });
  };

  handleReviewDtoChange = (event) => {
    const { name, value } = event.target;
    this.setState((prevState) => ({
      reviewDto: {
        ...prevState.reviewDto,
        [name]: value,
      },
    }));
  };

  handleUpload = () => {
    const formData = new FormData();
    for (const file of this.state.files) {
      formData.append('files', file);
    }

    formData.append('request', JSON.stringify(this.state.reviewDto));

    // 이제 formData를 서버로 전송하십시오.
    fetch('YOUR_SERVER_URL', {
      method: 'POST',
      body: formData,
    })
      .then((response) => response.json())
      .then((data) => {
        // 업로드가 완료된 후 서버 응답을 처리하세요.
        console.log(data);
      })
      .catch((error) => {
        console.error('업로드 오류:', error);
      });
  };

  render() {
    return (
      <div>
        <input
          type="file"
          multiple
          onChange={this.handleFileChange}
        />
        <input
          type="text"
          name="reviewDtoField1"
          placeholder="ReviewDto 필드 1"
          value={this.state.reviewDto.reviewDtoField1}
          onChange={this.handleReviewDtoChange}
        />
        <input
          type="text"
          name="reviewDtoField2"
          placeholder="ReviewDto 필드 2"
          value={this.state.reviewDto.reviewDtoField2}
          onChange={this.handleReviewDtoChange}
        />
        {/* 다른 ReviewDto 필드들을 추가하세요 */}
        <button onClick={this.handleUpload}>업로드</button>
      </div>
    );
  }
}

export default FileUpload;
```