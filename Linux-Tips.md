# vi editor (VIM) 관련
## 화살표 이동 / 백스페이스 등 안 됨
홈 디렉토리(~)에 .vimrc 파일을 생성하고 아래 내용을 추가
```
set nocompatible  " 화살표 이동 가능하도록 설정
set autoindent    " 자동 Indent
set smartindent   " 스마트 Indent
set tabstop=4     " 탭 키를 4칸 공백으로 설정
set shiftwidth=4  " Shiftwidth를 4칸으로 설정
set ruler         " 가장 아래 줄에 라인/컬럼 수 표시
set backspace=indent,eol,start   " 백스페이스 설정
```