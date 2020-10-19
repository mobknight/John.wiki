
# 변수 다루기
### 변수에서 특정 문자 삭제하고 출력
- `echo ${//}`
```
var='웅넴'
echo ${var//\'}
웅넴
```
(상기 예시처럼 특수문자의 경우 각각 문자 앞에 이스케이프 문자 필요)

### 변수에서 특정 문자 이전/이후의 내용만 가져오기
```
$ var='/fsapp/devwas/a.txt'

$ echo ${var%/*}
/fsapp/devwas

$ echo ${var##*/}
a.txt
```