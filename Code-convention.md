## 변수명
* camelCase
* 상수: SNAKE_CASE
* Boolean: `is[대상][상태]` (ex. `isMovieCreated`)
* 의도가 드러나는 변수명으로 작성하기!

## 함수명
* camelCase
* 동사로 시작 (ex. `addCount`)
* 하나의 함수가 하나의 책임을 지도록 한다.


## 파일이름
* 폴더이름은 소문자
* 파일 확장자는 `jsx` 사용하기

## 폴더구조
```
├── root
│   ├── public # public
│   └── src
│       ├── components # components
│       ├── hooks # custom hooks
│       ├── apis # axios apis, axios instance
│       ├── redux
│       ├── routes # page
│       ├── styles # 공통 스타일
│       └── utils # 두루 사용될 공공재 함수
```

## 컴포넌트 구조
```
├── components
│   └── common # 2개 이상의 페이지에서 사용되는 공공재 컴포넌트
│   └── camps # 캠핑 전용 컴포넌트
│   └── reservations # 예약 전용 컴포넌트
│   └── users # 일반 사용자 전용 컴포넌트
│   └── hosts # 사업체 사용자 전용 컴포넌트
```

외부 라이브러리
(ex. react, react-route-dom, styled-components, axios, @reduxjs/toolkit, react-redux)
