1. sudo apt update 이후 java 설치

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/4d9c8b88-b049-4aa6-9d29-400fedb70994" width="600" height="200">


<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/3f980abe-7891-4137-94a7-733a84a552ac" width="600" height="100">

한번 더 실행하여 프로젝트 버전과 일치하게 설치했는지 확인할 것

2. gradle 설치
<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/3f980abe-7891-4137-94a7-733a84a552ac" width="600" height="100">

프로젝트 파일 전달 방식에 FE 는 Git Clone 으로 진행하지만, BE 는 FileZilla 로 파일을 전송해서 관리한다.

3. FileZilla 와 EC2 서버 연동하기

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/4252e276-0ccb-4dea-9967-d7dee295a824" width="800" height="400">

 SFTP 프로토콜로 호스트 IP 및 pem 키 파일로 연결한다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/b2cd85f3-5733-4fad-bc8f-10016e98d308" width="600" height="600">

인텔리제이 Gradle → DB → Tasks → build → build 를 통해 .jar 파일을 생성할 수 있다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/dd4307ab-163b-47b7-b54c-20d6ad0c6add" width="800" height="600">

위와 같이 연결된 EC2 서버에 파일을 옮겨 넣는다.

```sql
java -jar 파일명 // ubuntu 서버 .jar 파일 실행 명령어
```

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/2cdbb204-01fb-4bcf-8c3a-f8227b7cad6c" width="1200" height="50">


4. 서버 연결 + DB 옮기기 테스트

포트 포워딩까지 된 상태로 옮겨진 DB 내용을 확인하는 API 사용이 가능했다. 

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/b7bbd088-81c1-4fd0-b8cb-1c9ffd9db2c1" width="800" height="600">


