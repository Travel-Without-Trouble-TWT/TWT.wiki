1. Node.js 및 npm 설치

```sql
sudo apt install nodejs npm
```

2. Nginx 설치

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/6321f5d0-e156-47a6-9109-c06ffa0d93ec" width="400" height="100">

설치 후 확인하기!!

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/81c06f5c-4404-444c-9a66-c6d3e41a0e89" width="300" height="100">

nginx version: nginx/version ( Ubuntu ) 라고 나오면 제대로 설치된 것이다.

FE 프로젝트는 git clone 명령어를 통해 프로젝트를 받아온다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/9bc541cc-6c3b-478b-9571-3260311b8b73" width="600" height="200">

npm install 을 통해 프로젝트에 필요로 하는 요소를 전부 받아올 수 있다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/4d26289d-23ce-4fa6-9bdf-a03b85c31633" width="400" height="100">

❗️npm run build:dev 실행 중 에러 발생

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/78a76158-6cb3-4d57-8b35-f57957dac01f" width="600" height="100">

✅ “fs/promises 모듈을 찾을 수 없습니다.” 에 대한 3가지 방안

- Node version 이 14 이상이어야한다.
- electron-builder 22.10.5.ver 이하로 변경해야한다.
- npm install 을 다시 한다.

서버에서 node -v 를 통해 버전을 확인한 결과 12.x 버전 을 사용 중이었다.

프로젝트에서 node version 은 18.12 버전이므로 업데이트를 실행했다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/84acaa39-2740-463b-a181-2617d5b4e26e" width="600" height="100">

```sql
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

아래 명령어도 이어서 실행해준다.

```sql
npm run build:dev
npm run start:dev
```

두 명령어 모두 에러 없이 잘 진행된다!

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/d36eb8d8-025b-4b83-bd89-1c5b5b0b5db2" width="600" height="200">

```sql
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 3000
sudo iptables -t nat -L --line-numbers
```

3000 포트포워딩 실행
