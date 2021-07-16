# Rust 공부용 문서
## 참조문헌
- https://rinthel.github.io/rust-lang-book-ko/foreword.html

## Import
파이썬의 import와 동일한 기능을 use로 사용. C에서 stdio.h 임포트하듯 여기서는 std::io를 use해야 함.
- std::io인 이유는 std 라이브러리 내의 io를 임포트하기 때문. (import A from B와 같음)
```
use std::io;
```

## 변수 선언
Rust의 변수는 기본적으로 불변(Immutable). 타 언어에서의 Const에 해당. 우리가 일반적으로 쓰는 가변변수는 따로 mut (Mutable) 선언 필요.
```
let foo = 1;
let mut bar = 1;
```
아래와 같이 변수 타입을 지정할 수 있는데, 아래 코드는 정확히는 String 타입의 새로운 인스턴스와 str 가변변수를 연결하는 것임.
```
let mut str = String::new();
```
> ::new에 있는 ::는 new가 String 타입의 연관함수 임을 나타냅니다. 연관함수는 하나의 타입을 위한 함수이며, 이 경우에는 하나의 String 인스턴스가 아니라 String 타입을 위한 함수입니다. 몇몇 언어에서는 이것을 정적 메소드 라고 부릅니다.

> new 함수는 새로운 빈 String을 생성합니다. new 함수는 새로운 값을 생성하기 위한 일반적인 이름이므로 많은 타입에서 찾아볼 수 있습니다.

> 요약하자면 let mut guess = String::new(); 라인은 새로운 빈 String 인스턴스와 연결된 가변변수를 생성합니다.