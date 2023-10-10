1. 포트 포워딩

기존에 팀 프로젝트를 진행했을 때 인스턴스를 2개 생성하여 사용했기 때문에

두 인스턴스 모두 80 포트에 포트 포워딩을 실행할 수 있었다.

이번 프로젝트는 하나의 인스턴스에 두 프로젝트를 모두 담아서 사용하기 때문에

80 포트 포워딩은 Port 3000 에 지정하고, 8080 은 FE 에서 호출해서 사용하는 방법을 채택했다.

2. 동시 실행 시 멈춤 현상

이 현상 역시 두 프로젝트를 동시 실행시키다보니 AWS 프리 티어에서 감당할 수 있는 메모리를 초과해서 일어나는 문제라고 한다.

**🔨 메모리 부족 현상을 해결하기 위한 방법**

```sql
sudo dd if=/dev/zero of=/mnt/swapfile bs=1M count=2048
sudo mkswap /mnt/swapfile
sudo swapon /mnt/swapfile
```

3 개의 명령어를 입력하여 Swap 메모리를 생성한다.

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/963f1378-005b-404f-b946-cb8b104a095d" width="600" height="100">

- 명령어 사용 전 Swap 메모리는 0으로 지정되어 있다.

**Swap 메모리 생성 명령어 실행**

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/a8a89e0a-88cf-46fc-9682-0afb8e4d5c00" width="600" height="400">

Swap 메모리 생성 명령어 실행 후 다시 조회했을 때

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/1b98b525-39d7-4988-ba17-ac68e2a9b795" width="600" height="100">

2GB 할당된 모습

<img src="https://github.com/Travel-Without-Trouble-TWT/TWT/assets/122004333/8b42ff63-98c8-47bb-af5d-7f2090405962" width="800" height="600">

이후 실행에는 멈춤없이 잘 진행되었다.

추가 )
**`sudo vi /etc/fstab`** 파일을 열어서 

INSERT → `/root/swapfile swap swap auto 0 0`  해주어야
매번 접속마다 swap 메모리 하는 과정을 생략할 수 있다.
