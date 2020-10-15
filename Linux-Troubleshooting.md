# ssh key 관련
### 현상
- ~/.ssh/authorized_keys에 Public key를 정상적으로 등록했는데도 ssh 로그인시 패스워드를 확인하는 현상
```
ssh -vvv id@10.10.10.10
...
debug3: send packet: type 50
debug2: we sent a publickey packet, wait for reply
debug3: receive packet: type 51
```
정상적인 경우에서는 위 상황에서 receive packet이 type 60으로 확인됨.

### 원인
#### 1. 권한 설정 문제
- User home의 권한 : 755
- .ssh 디렉토리 권한 : 700
- authorized_keys 파일 권한 : 600

#### 2. authorized_keys 설정 문제
- Public key 등록시 중간에 개행이 들어가거나, Copy&Paste 실수로 일부가 잘린 경우

#### 3. sshd 설정 문제
- /etc/ssh/sshd_config 파일 내용 중 아래 설정 확인
```
PubkeyAuthentication  yes
AuthorizedKeysFile    .ssh/authorized_keys
...
```
- 이 외에도 파일 하단에 해당 계정 혹은 그룹에 대한 별도 설정이 있는지 확인
- 변경한 내용이 있을 경우 sshd 재기동

