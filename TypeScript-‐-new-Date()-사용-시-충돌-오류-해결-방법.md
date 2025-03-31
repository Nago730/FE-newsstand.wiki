# TypeScript ‐ `Date` 충돌 오류 해결 방법

## 오류 설명
TypeScript에서 `new Date()`를 호출할 때 다음과 같은 오류가 발생하는 경우가 있습니다:

```
ts(2554): 1개의 인수가 필요한데 0개를 가져왔습니다.
ts(7009): 대상에 구문 시그니처가 없는 'new' 식에는 암시적으로 'any' 형식이 포함됩니다.
```

### 원인
해당 오류는 `Date` 타입이 JavaScript의 내장 `Date` 객체가 아니라 `styled-components`의 스타일 컴포넌트로 재정의되었기 때문에 발생합니다. 예를 들어, `Date`가 다음과 같이 정의되어 있을 수 있습니다:

```typescript
const Date: StyledComponent<{
    theme?: Theme;
    as?: React.ElementType;
}, React.DetailedHTMLProps<React.HTMLAttributes<HTMLDivElement>, HTMLDivElement>, {}>;
```

이 경우 `new Date()`를 호출할 때 JavaScript의 내장 `Date` 객체가 아닌 `styled-component`의 `Date` 컴포넌트를 사용하려고 시도하기 때문에 오류가 발생합니다.

---

## 해결 방법
### 1. 전역 `Date` 객체 사용하기
JavaScript의 내장 `Date` 객체를 명확하게 지정하여 사용하면 충돌을 피할 수 있습니다.

```typescript
const date: globalThis.Date = new globalThis.Date();
```

### 2. 다른 변수명 사용하기
`Date` 대신 다른 변수명을 사용하여 충돌을 방지할 수 있습니다.

```typescript
const myDate: globalThis.Date = new globalThis.Date();
```

### 3. `import` 문 수정하기
`styled-components`에서 `Date`를 다른 이름으로 `import`하여 충돌을 방지할 수 있습니다.

```typescript
import { Date as StyledDate } from 'your-styled-components-library';

// 이제 StyledDate는 스타일 컴포넌트, Date는 내장 객체
const date: Date = new Date();
```

### 4. 모듈 스코프에서 `Date` 재정의하기
파일 상단에서 전역 `Date` 객체를 다른 이름으로 저장한 후 사용하면 충돌을 방지할 수 있습니다.

```typescript
// 파일 상단에 추가
const GlobalDate = global.Date;

// 사용할 때
const date: GlobalDate = new GlobalDate();
```

---

## 결론
TypeScript에서 `Date`와 같은 내장 객체와 컴포넌트 이름이 충돌하는 경우가 종종 발생합니다. 특히 `styled-components`를 사용할 때 컴포넌트 이름이 내장 객체와 충돌하지 않도록 주의해야 합니다. 위 방법 중 하나를 적용하면 오류를 해결할 수 있습니다.

