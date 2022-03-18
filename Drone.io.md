# 설치
```
sudo docker pull drone/drone:2
sudo docker pull drone/drone-runner-docker:1
```

### SCM 설정
- Git 리모트 리파지토리 필요 (여기서는 로컬 Gitlab 사용)
- User settings > Application에 application 추가
  - Name: `Drone`
  - Redirect URI: `http://192.168.0.128:2280/login`
  - Scope: `api`, `read_user`
- 로컬 네트워크 설치인 경우, Admin 계정으로 아래 설정 점검
  - Admin > Settings > Network > Outbound Request
  - `Allow request to local network from system hooks` 체크
  - Local IP Addresses and domain names that hooks and services may access 텍스트박스에 해당 IP 추가

### docker-compose.yml
```
version: "3.2"
services:
    drone:
        container_name: drone
        image: drone/drone:2
        volumes:
            - ./drone:/data
        ports:
            - 2280:80
            - 22443:443
        environment:
            - DRONE_GITLAB_SERVER=http://192.168.0.128
            # Gitlab Application 설정의 ID 및 SECRET
            - DRONE_GITLAB_CLIENT_ID=30f6858c8e76b63803fa12d50c866689e1754d59b952019482807a01db8e6580
            - DRONE_GITLAB_CLIENT_SECRET=ebae45e34cce1c83592eb7324be675646d9730fe5869d0f6cb2e297b3770eb2f
            # openssl rand -hex 16 커맨드로 생성
            - DRONE_RPC_SECRET=9c48d674bcf34fed2b57ab9bf714da99
            # IP로 세팅하는 경우 포트 정보까지 기재 필요
            - DRONE_SERVER_HOST=192.168.0.118:2280
            - DRONE_SERVER_PROTO=http
            # 디버그 로그 출력 (초기 트러블슈팅 용도)
            - DRONE_LOGS_DEBUG=true
    drone_runner:
        container_name: drone_runner
        image: drone/drone-runner-docker:1
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
        ports:
            - 3000:3000
        environment:
            # 위에서 openssl rand로 생성한 SECRET 동일하게 입력
            - DRONE_RPC_SECRET=9c48d674bcf34fed2b57ab9bf714da99
            # 컨테이너 이름으로 입력해서 컨테이너 네트워크 사용
            - DRONE_RPC_HOST=drone
            - DRONE_RPC_PROTO=http
            - DRONE_RUNNER_CAPACITY=2
            - DRONE_RUNNER_NAME=this-is-sparta
```

---

# 사용

### Activate
- Sync된 리파지토리들을 클릭하고 `Activate Repository`를 클릭
- 자동으로 Integration 완료되며, push나 merge request가 들어오면 파이프라인이 동작함

### `.drone.yml`
- Gitlab CI의 `.gitlab-ci.yml`과 동일한 CI/CD 설정 파일
- 해당 리파지토리의 루트 경로에 있어야 함
- 도커 이미지 리파지토리를 어딘가에 설정할 수 있을 것으로 추정. 일단 없는 이미지는 죄다 Docker hub에서 pull함
- 문법은 다큐먼트 참조 (https://docs.drone.io/pipeline/overview/)

예시
```
---
kind: pipeline
type: docker
name: ma_this_is_pipeline

steps:
    - name: test1
      image: alpine
      commands:
          - echo "hello world"
    - name: test2
      image: alpine
      commands:
          - echo "goodbye"
```