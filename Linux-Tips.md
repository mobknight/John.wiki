# vi editor (VIM) 관련
## 화살표 이동 / 백스페이스 등 안 됨
홈 디렉토리(~)에 .vimrc 파일을 생성하고 아래 내용을 추가
```
set nocompatible  " 화살표 이동 가능하도록 설정
set autoindent    " 자동 Indent
set smartindent   " 스마트 Indent
set expandtab     " 탭 대신 스페이스바 (공백) 사용
set tabstop=4     " 탭 키를 4칸 공백으로 설정
set shiftwidth=4  " Shiftwidth를 4칸으로 설정
set ruler         " 가장 아래 줄에 라인/컬럼 수 표시
set backspace=indent,eol,start   " 백스페이스 설정
```

## 파일 마지막에 자동 `\n` 제거하기
```
vi -b <filename>
:set noeol
:wq
```
- `vi -b`는 바이너리 모드 실행

# 이전 커맨드 다시 쓰기
- 방법 1. 위 화살표로 불러다가 쓰기
- 방법 2. history 커맨드 활용 (history | grep도 가능)
- 방법 3. `Ctrl + R`하고 전 커맨드 중에 찾을 내용 입력. 내용 중에 변경이 필요하면 왼쪽 화살표 누를 것 (박영준B 방식)

# 파일시스템 관련
## 신규 디스크 추가
추가된 디바이스 확인
```
$ fdisk -l
```
fdisk 해당 디바이스 => 신규 파티션 생성
```
$ fdisk /dev/sdx
Command (m for help): n
이후 내용은 default대로 진행
```

파티션 타입을 Linux LVM으로 변경
```
Command (m for help): t
Hex code (type L to list all codes): 8e
```

저장
```
Command (m for help): w
```

Physical Volume, Volume Group, Logical Volume 생성 or 확장
```
$ pvs
$ pvcreate /dev/sdx1
$ vgs
$ vgextend vgname /dev/sdx1
$ lvs
$ lvcreate -L 200g -n newlv vgname
```

포맷
```
$ mkfs.ext4 /dev/mapper/vgname-newlv
```

마운트
```
$ mount /dev/mapper/vgname-newlv /newfolder
$ vi /etc/fstab
해당 내용 추가
```

## 파일시스템 확장
링크 참고 : https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=hanajava&logNo=220782712559
