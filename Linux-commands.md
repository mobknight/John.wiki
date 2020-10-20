# grep
- `grep -v "특정 내용"` : 특정 내용 제외하고 grep
- `grep "^시작문자열"` : 시작문자열로 시작하는 내용 모두 grep
- `grep "마지막문자열$"` : 마지막문자열로 끝나는 내용 모두 grep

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
