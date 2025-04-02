# Emotion CSS Hover vs React State (`useState`) 방식 비교

## 문제 상황
특정 영역에 마우스를 호버했을 때 버튼을 표시하고, 호버가 아닐 때는 이미지를 표시하는 UI를 구현해야 했다. 이를 해결하는 방법으로 두 가지 방식을 고려했다:

1. **React 상태(`useState`)를 활용하는 방식**
2. **CSS의 `:hover`를 이용하는 방식**

각 방식의 성능, 코드 작성 난이도, 가독성을 비교한 후 최종적으로 Emotion의 Babel 플러그인을 도입하여 `:hover` 방식으로 해결했다.

---

## 두 가지 방식의 비교

### 1. **React 상태(`useState`)를 이용하는 방식**
#### ✅ 장점
- **정교한 상태 관리 가능** → 추가적인 논리 적용 가능 (예: 일정 시간 후 변경, UI 상태 연계 등)
- **별도 플러그인 없이 Emotion 사용 가능** → `@emotion/babel-plugin` 없이 동작
- **함수형 프로그래밍 방식과 일관된 패턴** → 기존 React 상태 관리 방식과 통일성 유지

#### ❌ 단점
- **불필요한 렌더링 발생 가능** → 상태 변경 시 리렌더링이 발생하여 성능 저하 가능성
- **코드량 증가** → `useState`, `onMouseEnter`, `onMouseLeave` 등을 선언해야 함
- **스타일을 직접 조작해야 함** → `css` prop에 동적으로 값 전달 필요

#### 📌 예제 코드
```tsx
import { css } from "@emotion/react";
import { useState } from "react";

const HoverComponent = () => {
  const [isHover, setIsHover] = useState(false);

  return (
    <div
      onMouseEnter={() => setIsHover(true)}
      onMouseLeave={() => setIsHover(false)}
      css={css`
        width: 200px;
        height: 200px;
        display: flex;
        align-items: center;
        justify-content: center;
        background-color: ${isHover ? "blue" : "gray"};
      `}
    >
      {isHover ? <button>버튼</button> : <img src="image.jpg" alt="이미지" />}
    </div>
  );
};
```

---

### 2. **CSS의 `:hover`를 이용하는 방식**
#### ✅ 장점
- **성능상 유리** → 브라우저에서 자체 처리하여 리렌더링 없이 hover 적용 가능
- **코드가 간결** → `useState` 및 이벤트 핸들러 없이 CSS만 작성하면 됨
- **Emotion 스타일링 패턴과 자연스럽게 연결됨** → `&:hover` 사용 가능

#### ❌ 단점
- **정교한 상태 관리 불가능** → 단순한 hover 효과만 가능, 추가 논리 적용 어려움
- **Emotion의 Babel 플러그인 필요** → `@emotion/babel-plugin` 설정이 필요함
- **조건부 렌더링이 아닌 스타일 변경만 가능** → `display: none;` 등으로 숨길 수는 있으나 React 조건부 렌더링과는 차이가 있음

#### 📌 예제 코드
```tsx
/** @jsxImportSource @emotion/react */
import { css } from "@emotion/react";

const hoverStyle = css`
  width: 200px;
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: gray;
  
  &:hover {
    background-color: blue;
    
    img {
      display: none;
    }
    
    button {
      display: block;
    }
  }

  img {
    display: block;
  }

  button {
    display: none;
  }
`;

const HoverComponent = () => {
  return (
    <div css={hoverStyle}>
      <img src="image.jpg" alt="이미지" />
      <button>버튼</button>
    </div>
  );
};
```

---

## 최종 선택: Emotion CSS `:hover` 방식 + Babel 플러그인 도입
CSS의 `:hover` 방식이 성능과 코드 간결성에서 우수하다고 판단하여 최종적으로 선택했다. 이를 위해 `@emotion/babel-plugin`을 도입했다.

---

## Emotion Babel Plugin (`@emotion/babel-plugin`) 기능
Emotion의 Babel 플러그인은 Styled Components와 `css` prop을 더욱 최적화하는 역할을 한다.

### 📌 주요 기능
1. **자동 클래싱 최적화** → 중복된 스타일을 줄이고, 더 효율적인 CSS 클래스를 생성
2. **CSS 중복 제거** → 동일한 스타일을 여러 곳에서 사용하더라도 한 번만 정의하여 CSS 크기를 줄임
3. **`css` prop 지원** → JSX에서 직접 `css` prop을 사용할 수 있도록 도와줌
4. **서버 사이드 렌더링(SSR) 지원** → Emotion의 스타일을 SSR 환경에서 더욱 원활하게 적용 가능
5. **`&:hover` 같은 스타일 네스팅 지원** → 일반적인 CSS-in-JS보다 더 직관적인 스타일링 가능

### 📌 설치 방법
```bash
npm install --save-dev @emotion/babel-plugin
```

### 📌 Babel 설정 추가 (`babel.config.json` 또는 `.babelrc`)
```json
{
  "presets": ["@babel/preset-react"],
  "plugins": ["@emotion"]
}
```

### 📌 사용 예시
```tsx
/** @jsxImportSource @emotion/react */
import { css } from "@emotion/react";

const boxStyle = css`
  width: 100px;
  height: 100px;
  background-color: gray;

  &:hover {
    background-color: blue;
  }
`;

const Box = () => <div css={boxStyle}>Hover Me</div>;
```

---

## 결론
- React 상태(`useState`)를 이용하는 방식과 CSS `:hover` 방식의 차이를 비교한 결과, 성능과 코드 간결성에서 유리한 `:hover` 방식을 선택함.
- Emotion의 Babel 플러그인을 도입하여 `&:hover`와 같은 스타일 네스팅을 원활하게 적용할 수 있도록 설정함.
- 플러그인을 활용하면 Emotion의 스타일 최적화, 중복 제거, SSR 지원 등의 추가적인 이점을 얻을 수 있음.

