# 🟩 GitHub Convention

- init : “프로젝트 시작, 초기 설정”
- feat : “새로운 기능”
- remove : “파일을 삭제하는 작업만 수행한 경우”
- fix : “버그 수정”
- readme : “문서 수정”
- comment : “필요한 주석 추가 및 변경”
- refactor : “기능, 코드 개선”
- publish : “기능 없이 디자인, 퍼블리싱 작업”
- depend : “의존성 추가”
- chore : “단순 작업”

<br/>
<br/>
<br/>

----


# ⚪️ 코드 컨벤션

## prettier 설정
- 들여쓰기(tab), 공백문자 2번
- 문자열을 처리할 때는 쌍따옴표(“”) 사용
- 세미콜론(;) 미사용

## 작명
- 함수명, 변수명은 `camelCase` 로 작성
- 상수명은 모두 대문자로 작성 (단, 공백은 ‘_’ 로 구분)
- 이벤트 핸들러 함수는 “on-” 으로 시작하는 `camelCase` 로 작성한다.
- Component의 폴더명은 소문자로 시작하는 `kebob-case` 로 작성한다.
- Component의 파일명은 대문자로 시작하는 `kebob-case` 로 작성한다.

## 함수
- 함수 스타일은 arrow-function 으로 통일한다.
- 파라미터에 반드시, 소괄호 사용한다.

- axios 호출 함수 작명은 다음과 같은 형식을 따른다.
```
{메서드명}{대상}From{서버-alias}

ex)
 - getUserFromPeanut()
 - getBookDetailFromAladin()

- 메서드명 : get, post, patch, put, delete
- 서버-alias 
  - 메인 서버는 Peanut
  - 그 외 서드파티의 경우, 특정할 수 있는 이름
```



## import/export
- 모든 모듈 export/import 시, `named export` 를 사용한다.

## barrel file
- barrel file 은 `src` 폴더 아래, (직계 자식) 폴더에서만 작성한다.

<br/>
<br/>
<br/>

----

# 🔷 TS 컨벤션

- React.FC 명시한다.

```tsx
import { FC } from 'react';

const Component: FC = () => {
  return ();
}
export default Component;
```
## 일반

- type 선언 시, 어쩔 수 없는 경우를 제외하고 type alias 로 선언한다.

## 컴포넌트 프롭스

- 컴포넌트 프롭스 타입을 선언시, 해당 타입의 이름에는 "-PT" 접미사 사용한다.

- 컴포넌트 프롭스 중, "children" 이 필요할 경우 다음과 같이 타입을 선언한다.

```ts
type SomeComponentPT = PropsWithChildren & {
  // ...나머지 속성 정의 
}
```

## 호출 시그니처

- Component 외, 모든 함수는 가까운 type 파일에 호출 시그니쳐 작성한다.

- 함수에 타입을 부여할 경우, 파라미터 이름은 input 으로 통일하여 다음과 같이 작성한다.
```ts
// 타입 선언 시,
type SomeFunctionFT = ( input : {props1 : number, props2 : string} ) => void

// 함수 선언 시,
const SomeFunction: SomeFunctionFT = ( { props1, props2 } ) => {}
```

- 입력/반환 값이 없는 함수의 호출시그니처 선언은 다음과 같이 작성한다.
```ts
type SomeFunctionFT = VoidFunction
```

<br/>
<br/>
<br/>

----

