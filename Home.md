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

**상수**

- `SNAKE_CASE`

**함수**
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


**컴포넌트**

파일 이름
- `PascalCase`

컴포넌트는 화살표 함수로 통일한다.
```
const Component = () => {
  return <><>
};

export default Component;
```



폴더

- 일반폴더 : kebab-case (components, pages, utils, hooks, store)
- 컴포넌트,페이지폴더 : PascalCase

파일

- camelCase

Api일 때: getProduct.js

Hooks 일 때 : use~~~.js

이미지
aseets 폴더에 저장해서 불러온다
불러올 때 변수이름 camelCase

icName
bgName
iconName

확장자



## 커밋 컨벤션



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
CSS
- tailwind

API
- axios

