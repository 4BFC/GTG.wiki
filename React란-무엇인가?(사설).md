# 개요

 우리는 리액트를 당연하단 듯이 사용하고 있다. 아무래도 프론트의 트렌드를 따라가려다 보니 주변에 널려있는 강의들이 리액트 프레임워크를 자연스럽게 컬리큘럼이 짜지게 되고 학생들으 자연스럽게 리액트를 선태하게 되는 결과다. 하지만 여러 강의를 들어보면서 리액트를 사용하는 방법에 급급하다. 리액트가 무엇인지에 대한 설명은 대다수 OT에 간단하게만 설명하고 끝난다. 사실 보통 설명들은 리액트와 프레임워크를 엮어서 설명하고 끝낸다. 그럼 우리는 다시 돌아와서 **리액트는 무엇인가?** 라는 질문을 스스로에게 물어보고 답을 찾아가야 옳바르게 리액트를 대하는 태도를 가지게 되고 그것이 곧 개발자의 올바른 소양을 가질 수 있지 않을까 한다.

# React란 무엇인가?

 리액트는 독자들에겐 무엇인가? 진부한 답들을 나열해본다면 React는 대표적인 프레임워크이며 컴포넌트로 Tree를 이루고 클라이언트 입장에서 머리 속으로 DOM과 유사한 형태로 사고할 수 있는 환경을 제공해준다. 그렇다. 리액트는 그러하다. 하지만 이 글은 이러한 접근으로 다가가지 않을 것이다. 

## useState의 상태란 단어, 또 다르게 정의해보기

 이 글에서 리액트는 상태 업데이트와 컴포넌트의 라이프 싸이클을 중점으로 접근 한다. 리액트에서 기본적으로 사용되는 useState는 상태를 관리하고 상태를 업데이트 하기 위한 훅이다. useState라는 상태관리 훅은 참조, 정의하고 있는 상태가 변경되면 해당 **컴포넌트**가 다시 렌더링하는 역할이다. 다시 정리하자면 상태(트리거)가 변경, 변동(반응하게) 되면 UI와 같은 요소가 다시 렌더링 되는 것이다. 그래서 리액트를 한 줄로 표현하자면 **트리거**로 웹을 동작하게 하는 것이 리액트의 기본 사용 제약 조건인 것이다. 예시 코드를 보면 다음과 같다.

```
import React, { useState } from 'react';

function Test() {
  // useState로 상태 선언 (초기값 0)
   const [count, setCount] = useState(() => {
    console.log('useState 초기화 (마운트 시 실행)');
    return 0; // 초기값 설정
  });

  // 상태 변경을 트리거하는 함수
  const handleClick = () => {
    console.log('버튼 클릭 전:', count); // 이전 값 출력
    setCount(count + 1); // 상태 변경 요청 (렌더링 트리거)
    console.log('버튼 클릭 후:', count); // 이전 값 출력 (setCount는 비동기)
  };

  return (
    <div>
      {/* 상태 렌더링 (현재 상태값 count를 화면에 표시) */}
      <h1>현재 값: {count}</h1> 

      {/* 상태 변경을 트리거하는 버튼 */}
      <button onClick={handleClick}>증가</button>
    </div>
  );
}

export default Test;

```

## 라이프 싸이클과 useState

 이제 우리는 라이프 싸이클과 상태 관리의 연관 관계를 생각해볼 수 있다. 우선, **라이프 싸이클의 주요 단계**는 다음과 같다.
  1. 마운트(Mount) : 컴포넌트가 처음 DOM에 추가되고 렌더링 된다. 이때, useState와 useEffect가 수행 된다.
  2. 업데이트(Update) : 상태 또는 속성(Props)가 변경되어 컴포넌트가 다시 렌더링 된다. 따라서 DOM이 업데이트 된다.
  3. 언마운트(Unmount) : 컴포넌트가 DOM에서 제거될 때 실행되며 메모리 누수를 방지가힉 위해서 리소스를 정리(Clean-Up)한다.

 이러한 전체 흐름에 따라 useState의 상태 업데이트를 보면 확실히 useState, 리액트는 전체적으로 **트리거**란 개념이 없으면 VanillaJS를 사용하는 것과 다를 바가 없으며 동작하는 방식을 직접적으로 이해하기 어렵다. useState의 마운트와 언마운트는 **useEffect와 동작 방식이 조금은 다르다.** useState는 **마운트 시** 초기화되고 컴포넌트의 라이프 싸이클 주기와 함께 상태를 유지 관리한다. useState의 **언마운트**는 해당 컴포넌트가 언마운트 될 때 트리거(상태)와 관련된 참조가 알아서 자동으로 제거되며 메모리를 헤제한다. useState는 DOM에 직접적인 영향을 주거나 마운트, 언마운트되는 개념은 아니다. 대신 리액트 내부적으로 컴포넌트의 연결된 트리거(상태)를 **생성**하고 **관리**한다.

## 라이프 싸이클과 useEffect

 라이프 싸이클의 동작 과정을 위에서 대략적으로 확인해 봤다. 그렇다면 useEffect는 어떻게 동작할까? useEffect의 마운트와 언마운트는 어떻게 되는 걸까? 위 코드에서 useEffect를 추가해서 살펴보면 다음과 같다.

```
import React, { useState, use } from 'react';

function Test() {
  // useState로 상태 선언 (초기값 0)
   const [count, setCount] = useState(() => {
    console.log('useState 초기화 (마운트 시 실행)');
    return 0; // 초기값 설정
  });

  useEffect(() => {
      console.log('컴포넌트가 마운트되었습니다!');  // useState 마운트
      return () => {
        console.log('컴포넌트가 언마운트되었습니다!');    // useState 언마운트
      };
    }, []);

  // 상태 변경을 트리거하는 함수
  const handleClick = () => {
    console.log('버튼 클릭 전:', count); // 이전 값 출력
    setCount(count + 1); // 상태 변경 요청 (렌더링 트리거)
    console.log('버튼 클릭 후:', count); // 이전 값 출력 (setCount는 비동기)
  };

  return (
    <div>
      {/* 상태 렌더링 (현재 상태값 count를 화면에 표시) */}
      <h1>현재 값: {count}</h1> 

      {/* 상태 변경을 트리거하는 버튼 */}
      <button onClick={handleClick}>증가</button>
    </div>
  );
}

export default Test;

```

 위 코드를 보면 useEffect 또한 useState와 같이 트리거와 같은 역할을 한다. 단, useEffect는 초기화 또는 초기 렌더링에만 **한 번 동작**할 수 있다. 물론 상태나 props의 변화에 따라 다시 실행(마운트)될 수 있다. 다시 트리거(실행) 할 수 있게 이를 연결하는 부분이 **의존성 배열**이다. useEffect가 의존성 배열에 의존해서 상태, porps로 인해 다시 트리거 할 수 있게(동작하게) 설계 할 수 있다. 즉, 컴포넌트가 언마운트가 된 후 다시 마운트 될 때 트리거(실행)될 수 있다. 정리하자면 useEffect는 초기 렌더링에만 한 번 동작 하지만 의존성 배열에 상태, props 설정에 따라 다시 컴포넌트가 트리거(샐행<마운트>) 될 수 있고 useState의 마운트 언마운트는 리액트에서 자동으로 컴포넌트 주기에 맞게 마운트되고 언마운트될 수 있게 관리된다. 조금 더 이해를 돕기 위해 아래와 같이 `<h1>현재 값: {count}</h1>` 부분을 컴포넌트로 분리 해보았다.

```
function Child({ count }) {
  useEffect(() => {
    console.log('useEffect 실행: count가 변경되었습니다.');

    return () => {
      console.log('클린업 실행: count가 변경되었습니다.');
    };
  }, [count]);

  return <h1>현재 값: {count}</h1>;
}

export default Child;

```

 이제 이를 Test 컴포넌트에 추가하고 Child 컴포넌트 props로 count를 넘겨 주게 되면 Test 컴포넌트의 useState인 count 상태가 트리거(변경) 될 때 마다 Child는 마운트가 되고 언마운트가 되면 `console.log('클린업 실행: count가 변경되었습니다.');`가 실행 되면서 Child 컴포넌트의 생명 주기는 끝이나고 자연스럽게 useState들도 모두 언마운트 된다. 어떠한가, `상태` 또는 `실행`을 트리거로 생각 해보니 리액트를 바라보는 관점이 조금 더 심플 해진 것 같지 않은가? 조금 더 이해를 돕고자 설명하면, useState는 `[상태값, 상태 함수]`와 같이 이루어져 있다고 통상적으로 지칭하는데 이를 스위치로 비유하자면 `[1,0]`이 되는 것이다. (물론, 스위치로 설명하기 위해서는 useState의 제네릭 타입은 불리언일 것이다.)

## useEffect와 fetch 함수간 관계

 이제 우리는 리액트를 바라보는 관점이 조금 더 쉽고 명확며 직과적으로 이해를 했을 것이다. 이제는 조금 더 응용이 되어 있는 상태를 가정해서 useEffect의 동작을 살펴보자. 우리는 fetch를 안쓸 수가 없다. 일반적으로 제공하는 fetch가 아닌 커스텀 한 fetch 함수라 해도 무방하다. <다음에 이어서..>

# KeyWord
> 해당 Wiki에서 다룬 주용한 개념을 키워드로 정리하면 다음과 같습니다.
- DOM
- Tree
- CallStack
- EventLoop
- useState
- useEffect
- clean-up
- Side-Effect
- LifeCycle
- rendering
- FrameWork
- Library
- Mount
- Unmount
