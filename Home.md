# 1️⃣ 팀 규칙 (Ground Rule)

1. 월~토 오전 9시 짧게 데일리 스크럼을 진행한다.
2. 스크럼 이후 오늘 할 일들을 issue 생성한다.
3. 오후 4시부터 코어타임 1시간을 가진다.
4. 회의시간이 아닌 프로젝트 관련 대화는 디스코드 프로젝트 스레드에서 한다.
5. 스레드를 확인한 사람은 👀 표시한다.

# 2️⃣ Git Branch 전략


# 3️⃣ 컨벤션

## 네이밍 컨벤션

### **변수**

- `camelCase`

**불린형 변수일 때**

- `is~`
- `has~`

### **상수**

- `SNAKE_CASE`

### **함수**
- `동사 + 목적어` 형태의 `camelCase`
- 함수는 모두 `화살표 함수`로 통일한다. (`this`를 써야하는 상황 예외)

**함수 예시**

핸들러 관련 함수
- `handleClick + ~`
- `handleChange + ~`

폼 관련 함수
- `submit + ~`

state 상태 변경 함수
- `set + ~`

api 관련 함수
- `get + ~`
- `create + ~`
- `update + ~`
- `delete + ~`


### **컴포넌트**

컴포넌트는 화살표 함수로 통일한다.
```
const Component = () => {
  return <><>
};

export default Component;
```

### **폴더명**

- 일반폴더 : `kebab-case` `(components, pages, utils, hooks, store)`
- 컴포넌트,페이지폴더 : `PascalCase`

### **파일명**

일반 js파일
- `camelCase`

예시 

api관련: `get + ~ .js`

hooks관련: `use + ~.js`

컴포넌트 jsx
- `PascalCase`

예시

`HomePage.jsx`

상수파일(constant)

``

### **이미지**

aseets 폴더에 저장해서 불러온다

- `camelCase` 

예시 
- `icName`
- `bgName`
- `imgName`

## 커밋 컨벤션

[깃모지 사용](https://www.npmjs.com/package/gitmojis)

| 태그  |  설명  |
| - | ------ |
|Feat |   새로운 기능 추가 |
|Fix |   버그 수정 |
|Docs|    문서 내용 변경|
|Style|    포맷팅, 세미콜론 누락 등 코드 동작에 영향 없는 변경|
|Refactor|    코드 리팩토링|
|Test|    테스트 코드 작성|
|Chore|    빌드 수정, 패키지 설정 등 운영 코드 변경이 없는 작업|


## 코드 컨벤션

ESLint, Prettier

prettier 설정

```
  "singleQuote": "false",
  "semi": "true",
  "useTabs": "false",
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 120,
  "arrowParens": "avoid",
  "endOfLine": "auto"
```

# 4️⃣ 기술 스택
- TailwindCss
- React
- axios
- 

