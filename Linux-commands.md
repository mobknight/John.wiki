# grep
- `grep -v "특정 내용"` : 특정 내용 제외하고 grep
- `grep "^시작문자열"` : 시작문자열로 시작하는 내용 모두 grep
- `grep "마지막문자열$"` : 마지막문자열로 끝나는 내용 모두 grep

# sed
- Linux Stream Line Editor
- `sed '/찾는내용/바꿀내용/' 파일명` 형태로 사용 (파일명 2개 이상 가능)
- `sed '/찾는내용/d' 파일명` : 찾는 내용이 포함된 라인을 모두 삭제
- `sed '/찾는내용/!d' 파일명` : 찾는 내용이 포함된 라인만 제외하고 모두 삭제
- `sed -i '/찾는내용/바꿀내용/' 파일명` : 해당 파일을 직접 수정

# tr
- `translate`의 약자로, stdin으로 받은 내용의 일부를 변경함.
```
$ echo "Hi, my name is John." | tr [:lower:] [:upper:]
HI, MY NAME IS JOHN.
```

# ssh
- `ssh 계정@주소` : 해당 주소의 해당 계정으로 접속
- `ssh 계정@주소 "명령어"` : 해당 주소의 해당 계정에서 해당 명령어 실행
- 다중 명령어 실행시 :
```
ssh 계정@주소 "명령어1;명령어2;명령어3"
```
- 로그인시 상세 debug 정보 확인 옵션 : `ssh -vvv`

# xargs
- 내용을 인자로 받아서, 각 행에 대해 커맨드 실행
```
$ cat abcd.txt
abcd.txt
download/efgh.jpg
directory1/directory2/hijklmn.xlsx

$ cat abcd.txt | xargs -t -I % scp % john@192.168.10.1:/home/john/%
```
- `-I` 뒤에 나오는 문자는 각 행에서 인자로 받은 내용임. 즉 abcd.txt의 3줄을 순서대로 받아서, scp 뒤에 % 표기된 곳에 치환하여 줌.
- `-t` 옵션은 각 커맨드를 화면에 보여주면서 처리

# printf
- echo와 동일하나, wc -m 했을 때 잡히는 마지막 라인브레이크가 없음.

# sort
```
sort <filename>
cat <filename> | sort
```
- 파일 내용 정렬

# uniq
```
uniq <filename>
cat <filename> | uniq
```
- 중복되는 행(바로 아래에 동일 내용이 반복되는 행)을 1줄로 표기
- 따라서 동일한 내용이 바로 아래에 존재하지 않으면 중복으로 인식하지 않아 여러 번 표시됨
- sort 명령어와 함께 활용하여 파일 내용에 대한 중복 제거 가능
```
sort <filename> | uniq
```

# crontab
- 현재 설정된 내용을 `crontab -e`로 확인 가능
- 해당 계정으로 cron job을 추가
- 추가된 내용은 /var/spool/cron에서 확인 가능
- 크론 로그는 /var/log/cron으로 확인 가능
- (CentOS 기준) `systemctl status crond`로 서비스 상태 확인
- 계정 단위로 설정된 cron job이 정상 동작하지 않는 경우, 로그 확인
  - Command not found일 경우, `crontab -e`에 PATH를 추가 (ex. PATH=/usr/local/bin:/usr/bin)

# rsync, scp
- 원격지로 파일 복사
- `rsync`와 `scp` 모두 22번 포트 (ssh) 사용하며, rsync는 873을 사용하는 경우도 있음. 데몬 확인 필요
- `rsync`의 archive mod(`a` 옵션)을 통해 권한, 변경일자 등을 모두 유지한 채로 증분 복제하는 것이 가장 간편
- `scp -R`로 recursive 복제 가능
```
$ rsync -avz <SOURCE> ID@IP:PATH
$ scp -R <SOURCE> ID@IP:PATH
```

# ab
- 벤치마킹 툴 (apache benchmark의 약자)
