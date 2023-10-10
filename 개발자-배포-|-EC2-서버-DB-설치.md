1. MySQL 설치

AWS RDS 를 이용하는 것보다 자체 서버에 MySQL 를 설치하여 사용

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/1d087ebb-85d8-439d-bdcd-4706d6d0ba6d" width="400" height="100">

2. MySQL 설정

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/77bcd4e6-ee18-4269-b169-1af2230722c2" width="400" height="300">

초기 설정된 암호가 없기 때문에 엔터만 쳐서 접속이 가능하다.

```sql
select Host, User, authentication_string from user;
```
이후 root 계정의 암호를 변경해주었다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/1b536b65-04ad-441b-8abd-1ccc0ba48024" width="400" height="100">

외부 접속 허용 설정

```sql
cd /etc/mysql/mysql.conf.d // 디렉토리 이동
vi mysqld.cnf // mysqld.cnf 파일 수정
```

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/63ce1069-a35f-4c57-9153-278ad27da54b" width="600" height="400">

외부 접속 허용을 위해 mysqld.cnf 파일 수정 → 아래의 bind-address 값을 0.0.0.0 으로 변경해주었다.

3. MySQL 내 DB , 유저 생성 / 권한 설정

- 유저 생성 및 권한 설정

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/af2f55ba-6770-49fd-bf19-3a67ebd48678" width="400" height="200">

- DB 생성

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/a1a07b34-3c6c-41c4-9f59-450e89efb540" width="400" height="100">

4. DBeaver 로 AWS MySQL 연결

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/bdb712c0-9b50-4fcb-bed7-5f7999b8be5d" width="600" height="400">


❗️연결 테스트시 에러 발생

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/47b8fe0c-87dc-40cb-83e0-c54d9d7ea8e7" width="400" height="300">

- ✅ How To Solve 
   - Driver Properties 의 “allowPublicKeyRetrieval” 값이 false 일 경우 발생하는 에러이다.
     해당 값을 true 로 변경해준다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/d55c58ce-a4a3-4fc8-b04d-d59014219707" width="600" height="400">

연결 테스트가 성공적으로 된 모습 !

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/763a6757-1b79-48e6-b86c-48533e0c1a21" width="400" height="400">

5. 로컬 환경에서 수집했던 DB 를 AWS 서버로 옮기기

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/6f137489-2d21-4fa4-b041-1c40acb19cd1" width="600" height="400">