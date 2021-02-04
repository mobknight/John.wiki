# 개념

# 폐쇄망 설치 방법
### Dependencies

### 도커 데몬 기동
- CentOS : `sudo systemctl start docker`
- Ubuntu : `sudo service docker start`

### Root 외의 사용자로 Docker CLI 실행
- `/etc/group` 파일의 docker 그룹에 해당 사용자를 추가
```
$ cat /etc/group
...
docker:x:984:thisuser
```

# CLI
### docker run
```
$ docker run --name nginx-v1 -v /fsapp/nginx/conf.d:/etc/nginx/conf.d:ro /fsapp/nginx/log:/var/log/nginx:rw -d -p 80:80 nginx
```
- `-d` : Detached. 백그라운드에서 컨테이너 실행
- `-v` : Volume. 볼륨 마운트
- `-p` : 포트 지정

### docker start / stop / restart

### docker system
- `docker system prune` : 미사용 컨테이너, 네트워크, Dangling 볼륨 등을 모두 제거