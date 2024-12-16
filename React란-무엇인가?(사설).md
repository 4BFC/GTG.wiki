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
  > 리액트 생명주기는 런타임에서 컴포넌트의 상태 업데이트와 렌더링 과정을 제어한다. 즉, 지금 까지의 단계들은 런타임일 때 동작한다.

  1. 마운트(Mount) : 컴포넌트가 처음 DOM에 추가되고 렌더링 된다. 이때, useState와 useEffect가 수행 된다.
  > 런타임: 리액트는 가상 DOM(Virtual DOM)에 컴포넌트를 생성, 초기 렌더링 후 실제 DOM이 업데이트
  2. 업데이트(Update) : 상태 또는 속성(Props)가 변경되어 컴포넌트가 다시 렌더링 된다. 따라서 DOM이(가상 DOM과 기존 가상 DOM을 비교 후) 업데이트 된다.
  > 런타임: 트리거(상태 변경(setState))가 발생하면 리액트는 컴포넌트를 다시 렌더링, 필요한 DOM 업데이트가 완료되면 UI가 변경
  3. 언마운트(Unmount) : 컴포넌트가 DOM에서 제거될 때 실행되며 메모리 누수를 방지가힉 위해서 리소스를 정리(Clean-Up)한다.
  > 런타임: 리액트는 DOM에서 컴포넌트를 제거하고 관련 이벤트 리스너나 메모리 리소스를 해제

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

 이제 우리는 리액트를 바라보는 관점이 조금 더 쉽고 명확며 직과적으로 이해를 했을 것이다. 이제는 조금 더 응용이 되어 있는 상태를 가정해서 useEffect의 동작을 살펴보자. 우리는 fetch를 안쓸 수가 없다. 일반적으로 제공하는 fetch가 아닌 커스텀 한 fetch 함수라 해도 무방하다. fetch함수를 사용할 컴포넌트에서 이제 우리는 어떻게 할 것인가? 보통 useEffect에 삽입해서 동작하게 하지만 왜 useEffect에서 동작하게 해야하는가? 우선 첫 번째로 앞서 말했지만 리액트는 **트리거**를 중점으로 동작한다. fetch 역시도 트리거에 의존해서 동작해야한다. 그렇지 않으면 무한 로딩에 빠지게 된다. 즉, fetch를 외부에 두게 되면 계속해서 fetch함수를 호출하면서 무한로딩에 빠지게 되고 이를 **예외적 처리**를 할 수 없으므로, fetch를 **컨트롤** 할 수 없게 된다.

```
import React, { useState, useEffect } from 'react';
import fetchData from '../fetch/fetchData.js'

function Test() {
  // 상태와 관련된 useState 정의
  const [count, setCount] = useState(() => {
    console.log('useState 초기화 (마운트 시 실행)');
    return 0; // 초기값 설정
  });

  const [data, setData] = useState(null); // fetch 데이터 상태

  useEffect(() => {
  console.log('App 컴포넌트가 마운트되었습니다!');

  // fetchData 호출 및 결과 처리
  fetchData()
    .then((result) => {
      setData(result); // 결과를 상태에 저장
    })
    .catch((error) => {
      console.error('데이터 로드 실패:', error);
    });

  return () => {
    console.log('App 컴포넌트가 언마운트되었습니다!');
  };
}, []); // 빈 배열: 마운트 시 한 번 실행

  const handleClick = () => {
    setCount((prevCount) => {
      console.log('상태 변경 트리거: 이전 상태값', prevCount);
      return prevCount + 1;
    });
  };

  return (
    <div>
      <h1>현재 값: {count}</h1>
      <p>데이터: {data || '로딩 중...'}</p>
      {/* Child 컴포넌트로 버튼 전달 */}
      <Child handleClick={handleClick} />
    </div>
  );
}

export default Test;
```

> 현재 fetchData 함수는 다음과 같다.

```
function fetchData() {
  console.log('fetchData 호출 (마운트 시 실행)');
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('데이터 로드 완료');
      resolve('API 데이터');
    }, 2000); // 2초 지연 시뮬레이션
  });
}

```
> 본래라면 async/await을 주로 사용해서 await으로 원하는 값으 반환 하지만 이번에는 Promise를 사용하고 `return new Promise((resolve)`인 `Promise`를 반환하고 있기 때문에 외부 컴포넌트에서 `then`을 사용해서 데이터를 처리하고 있다. 이 둘은 단순히 문법 차이이며 이 부분은 추후에 다시 다룰 것이다.

 위 코드를 보면서 우리가 생각해보자. setTimeout인 **webAPI**를 사용하는 fetch가 동작하는 동안 다른 함수, 컴포넌트는 동작 할 수 있게 해야한다. 따라서 Promise/then 또는 async/awiat을 사용해서 webAPI를 **비동기로 컨트롤** 해야한다. 다시 본론으로 돌아와서 fetchData는 useEffect에 동작 해야하는 **또 다른 이유는** 리액트에서는 fetchData가 생명주기에 **직접적인 영향을 주지 않기 때문**에 fetchData가 리액트에 영향을 주기 위해서 useEffect에 **랩핑**을 한 것이다. 상상해보자. 브라우저가 동작할 때, API를 가져와서 fetch를 하는 동안 다른 함수, 컴포넌트는 동작 할 수 있게해야 하며 fetchData는 한번 동작하게 하면 된다. 그래서 fetchData는 비동기로 컨트롤 할 수 있는 함수로 설계되어야 하고 리액트 생명주기에 영향을 주기 위해서 useState가 아닌 useEffect에 **랩핑** 해야한다.

 이제 리액트가 무엇인지 조금씩 이해되지 않는가? 아직도 의문이 남는 몇 주제들과 키워드들이 보인다. 지금부터는 의문이 남는 키워드들 설명하려 한다. 여기서 부터는 Web이 동작하는 것들과 함께 엮어가며 나름 깊이있게 설명하려 한다.

# fetchData함수가 동작하는 원리
 위에서 우리는 Promise/then을 사용했다. 하지만 앞서 말했 듯, 평소라면 async/await와 axios를 사용한다. 이 둘의 차이는 문법적 차이와 **가독성 차이**가 있다. 먼저 알아야 할 것은 axios는 Promise로 동작을 한다. async/await은 Promise를 처리하기 위한 더 간결한 문법이다. async/await을 사용하는 이유는 async/await를 사용하지 않을 경우 Promise를 처리하기 위해서는 then을 사용해서 then 체인과 같은 낮은 가독성을 벗어나기 위해서 async/await을 사용하는 것이다. 이것들의 차이를 비교하기 위해서 다음과 같이 코드를 살펴보자. (물론, axios가 Promise를 반환하지만 axios와 Promise를 같이 사용하지 못하는 것은 아니다. 구체적으로 말하면 axios와 thne을 사용할 수도 있다.)

## Promies/then
### fetchData 함수
> 기존의 fetchData를 사용하여 Promise와 then 체인을 사용하는 방식입니다.
```
function fetchData() {
  console.log('fetchData 호출 (마운트 시 실행)');
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('데이터 로드 완료');
      resolve('API 데이터');
    }, 2000); // 2초 지연 시뮬레이션
  });
}
```
### 사용 예시
```
fetchData()
  .then((data) => {
    console.log('받은 데이터:', data);
  })
  .catch((error) => {
    console.error('에러 발생:', error);
  });

```
### useEffect 사용 예시
```
  useEffect(() => {
    console.log('컴포넌트 마운트!');
    
    fetchData()
      .then((result) => {
        setData(result);
      })
      .catch((error) => {
        console.error('에러 발생:', error);
      });

    return () => {
      console.log('컴포넌트 언마운트!');
    };
  }, []); // 빈 배열: 마운트 시 한 번 실행

  return <div>{data || '로딩 중...'}</div>;
}
```
### 실행 결과
```
fetchData 호출 (마운트 시 실행)
데이터 로드 완료
받은 데이터: API 데이터
```
#
## Promies/async/await
### fetchData 함수
> 기존의 fetchData를 사용하여 Promise와 then 체인을 사용하는 방식입니다.
```
function fetchData() {
  console.log('fetchData 호출 (마운트 시 실행)');
  return new Promise((resolve) => {
    setTimeout(() => {
      console.log('데이터 로드 완료');
      resolve('API 데이터');
    }, 2000); // 2초 지연 시뮬레이션
  });
}
```
### 사용 예시
```
async function getData() {
  try {
    const data = await fetchData(); // await으로 Promise 결과 처리
    console.log('받은 데이터:', data);
  } catch (error) {
    console.error('에러 발생:', error);
  }
}

getData();
```
### useEffect 사용 예시
```
  useEffect(() => {
    console.log('컴포넌트 마운트!');

    const fetchDataAsync = async () => {
      try {
        const result = await fetchData();
        setData(result);
      } catch (error) {
        console.error('에러 발생:', error);
      }
    };

    fetchDataAsync();

    return () => {
      console.log('컴포넌트 언마운트!');
    };
  }, []); // 빈 배열: 마운트 시 한 번 실행

  return <div>{data || '로딩 중...'}</div>;
}
```
### 실행 결과
```
fetchData 호출 (마운트 시 실행)
데이터 로드 완료
받은 데이터: API 데이터
```
#
## axios/async/await
### fetchData 함수
> 기존의 fetchData를 사용하여 Promise와 then 체인을 사용하는 방식입니다.
```
import axios from 'axios';

async function fetchData() {
  console.log('fetchData 호출 (마운트 시 실행)');
  const response = await axios.get('https://jsonplaceholder.typicode.com/posts/1'); // HTTP 요청
  console.log('데이터 로드 완료');
  return response.data; // API 응답 데이터 반환
}
```
### 사용 예시
```
async function getData() {
  try {
    const data = await fetchData();
    console.log('받은 데이터:', data);
  } catch (error) {
    console.error('에러 발생:', error);
  }
}

getData();
```
### useEffect 사용 예시
```
  useEffect(() => {
    console.log('컴포넌트 마운트!');

    const fetchDataAsync = async () => {
      try {
        const result = await fetchData();
        setData(result);
      } catch (error) {
        console.error('에러 발생:', error);
      }
    };

    fetchDataAsync();

    return () => {
      console.log('컴포넌트 언마운트!');
    };
  }, []); // 빈 배열: 마운트 시 한 번 실행

  return <div>{data ? JSON.stringify(data) : '로딩 중...'}</div>;
}
```
### 실행 결과
```
fetchData 호출 (마운트 시 실행)
데이터 로드 완료
받은 데이터: { userId: 1, id: 1, title: "...", body: "..." }
```
#
 어떠한가, axios와 async/await을 사용했을 때가 훨신 가독성측면서 나은것 같지 않은가? 여기서 살짝 방향을 틀어서 라이브러리를 이야기 하자면 라이브러리는 클라이언트(개발자)측면에서 **편리성**을 중심으로 도움을 주는 역할과도 같다. 반대로 프레임워크는 해당 프레임워크의 개발 철학을 기반하여 클라이언트(개발자)에게 환경을 제공해주는 역할을 한다.(물론, 리액트는 라이브러리라 한다. 하지만 본인은 프레임워크에 가깝지 않나 싶다.)

# 왜 fetchData는 리액트에 영향을 주지 않을까?
 fetchData가 리액트에 영향을 주지 않는 이유는 앞서 간단하게 'fetchData가 트리거(상태)에 설정 되어 있지 않아서'라고 설명했지만 이는 트리거(상태)에 연결이 되지 않았다는 가정이고 연결을 한 경우 **일정 구간**에서는 fetchData는 리액트에 영향을 주지 않기도 한다. 이를 깊이 있게 들여다 보기 위해선 **콜스택**과 **콜(백)큐**, **이벤트 루프**의 개념을 알아야한다. (이 개념을 모른다면 [링크](https://github.com/HSU-Likelion12-yourSide/YourSide-Front/wiki/%E2%9A%99%EB%B9%84%EB%8F%99%EA%B8%B0%EC%99%80-%EA%B0%99%EC%9D%80-%EC%9E%91%EC%97%85%EB%93%A4%EC%9D%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%B2%98%EB%A6%AC%ED%96%88%EB%8A%94%EA%B0%80%3F)를 통해 이해하고 돌아오길 바란다.) 우선 이 개념들을 알고 있다는 전제하에 쉽게 설명하면, fetchData가 VSC 내부에 존재한다. VSC 내부에 존재할 경우 모든 코드들은 **콜스택**에 존재한다. 그리고 런타임이 동작하기 전, 컴파일이 동작하고 전체 코드를 파싱하면서 **동기** 작업과 **비동기** 작업을 구분하게 된다. 이제 **브라우저에서 실행(렌더링)**되는 단계인 **런타임**이 동작하는데 이때 우리가 보는 웹의 형태가 추출되면서 useEffect의 fethData가 **콜스택**으로 부터 호출(호출 받을 때, fetchData는 콜스택에서 제거) 받고 브라우저는 fetData의 결과를 **네트워크에 요청**을 한다. 이 요청은 **Web APIs**에서 **비동기 작업으로 처리**하게 되며, 이때, fetchData 함수는 비동기 작업(Promise)의 완료까지 await으로 **일시 중단**이 되며 **리액트가 관여**하지 않는다. 요청 결과(Promise, **결과값**이 아니다.)는 **콜큐**로 넘어가게 된다. 그동안 콜스택에서 **나머지 코드들은 동작**한다. 현재까지의 작업은 다음과 같이 표현할 수 있다.
```
> Promise&Req = await is pendding(request)
> Promise&Res = await is resolved(response)

         Component.jsx
               |
Compile(JSX → JavaScript)
               |
            Mount(컴포넌트 실행 준비,생명주기 시작/컴포넌트 DOM에 추가, useEffect/useState 실행)
               |
  (Compile END / Runtime Start)
               |
               └─>CallStack ───────────────────────────────(계속 진행)──────────────────────────────────-------> 
                    |
                비동기 작업
                    |
                    └─────────────> NetWork
                                      |
                                   Web APIs
    비동기 작업/await으로 함수 실행 중지 ─> <Asncy Result→ type/Promise>
                                      |
                           << *Promise&Req 대기>>
                                      |
                                      └─>  Call(back)Queue ────────────────────────────────────────────------->

```
 이제 콜큐에 담겨 있는 요청 결과(Promise)가 다시 콜스택으로 삽입되어야 하는데 이때, 콜스택이 비었는지 확인하는 담당이 **이벤트 루프**이다. (싱글 스레드 특징 상 작업을 직렬로 처리하기 때문에 이벤트 루프가 중요하다.) 그렇게 이벤트 루프가 콜스택이 비어 있다 판단하면 <u> **Promise**와 .then() 또는 .catch()로 전달된 함수나 async/await에서 await 구문 이후 실행되는 함수가 **콜스택**으로 넘어가 콜백함수와 나머지 코드가 실행</u>되고 useState에서 이를 전달 받아서 setState가 호출되면서 리액트가 업데이트(생명주기를 트리거) 된다. 이때, 리액트는 변경된 상태를 반영하여 컴포넌트를 다시 렌더링하며 가상 DOM과 실제 DOM을 비교하여 필요한 부분만 업데이트한다. 즉, 트리거가 동작하게 되면서 컴포넌트를 다시 렌더링 하게 되는 것이다. 이를 다음과 같이 표현할 수 있다.
```
> Promise&Req = await is pendding(request)
> Promise&Res = await is resolved(response)

                                                                                      UnMount(DOM에서 컴포넌트 제거)
                                                                                                    |
CallStack ──────────── (prev CallStack Task End) ───────────── Promise/then: Run, Queue Task ───────┘
                                                                   |                    |
                                                                   |                    |
                                                                   |                    |
                                                                   |                    |
                                                                   |                    |
                                                  EventLoop ───────┘                    |
                                                       |                                |
                                            *Promsie/await해지&Res                      |
                                                       |                                |
----─── Call(back)Queue ───────────────────────────────┘                                | 
                                                                                        |
                                                                                        |
                          Browser/React 업데이트(setState → 재렌더링 : < 변화된 isState 또는 Props 변화 반영 >)

```
위의 모든 작업 과정을 다이어그램으로 간랸히 표현하면 다음과 같다.
> CSR/비공기를 기준으로 정리했다.

```
> Promise&Req = await is pendding(request)
> Promise&Res = await is resolved(response)

        Component.jsx
              |
Compile (JSX → JavaScript)                                                                       END
              |                                                                                   |
       Mount(RunTime on)                                                                 UnMount(RunTime off)
              |                                                                                   |
              |                                                                                   |
              └─>CallStack ──────────────── (prev CallStack Task End) ─────────────── Promise Call back Runing
                    |                                                                             |
         << Browser is Loading >>                                                                 |
                    |                                                                             |
                    |                                                                             |
                  async                                                   EventLoop(Promise) ─────┤
                    |                                                       |          ║          |
                    └─> NetWork                                             |          ║          |
                           └─> Web APIs(Asncy Result → type/Promise)        |          ║          |
                                     |                                      |          ║          |
                                     |                                      ↑          ║          |
                             << *Promise&Req >>                  << *Promsie/&Res >>   ║          |
                                     |                                      ↓          ║          |
                                     ├──────────> Call(back)Queue ──────────┤          ║          |
                                     ║                                      |          ║          |
                                     ║                           *if recject is Error  ║          |
                                     ║                                                 ║          |
                                     ╚══════<< Browser is Still Loading >>═════════════╝          |
                                                                                                  |
                                                                                                  |
                                                                                  Browser/React Update
                         (setState → Re-Rendering : <Changed isState value or Props value approve to UI>)

```


<details>
<summary>React와 비동기 작업의 실행 흐름 요약</summary>

### 전체 과정

1. **컴파일 단계 (Compile)**
    - JSX가 JavaScript로 변환
    - 코드가 정적 분석되고, 실행 가능한 상태로 준비
    - React 생명주기와는 관련이 없다.

2. **마운트 단계 (Mount)**
    - 컴포넌트가 DOM에 추가
    - `useEffect`가 실행되어 `fetchData`가 호출
    - `fetchData`는 콜스택에서 실행되다가 비동기 작업(`fetch`)을 Web APIs로 전달

3. **비동기 작업 처리**
    - 네트워크 요청은 Web APIs에서 처리
    - 요청이 완료되면 결과(Promise)가 콜백 큐로 전달
    - React는 이 과정에 관여하지 않는다.

4. **콜스택 복귀와 상태 업데이트**
    - 이벤트 루프가 콜스택이 비어 있음을 확인하면, 콜백 큐에서 작업을 가져와 콜스택에 추가
    - `fetchData`의 결과를 받아 `setState`가 호출
    - React는 상태 변경을 감지하고 업데이트 생명주기를 트리거

5. **업데이트 단계 (Update)**
    - React는 변경된 상태를 반영하여 컴포넌트를 다시 렌더링.
    - 가상 DOM과 실제 DOM을 비교(diffing)하여 필요한 부분만 업데이트

6. **언마운트 단계 (Unmount)**
    - 컴포넌트가 DOM에서 제거되면 React는 관련 리소스(이벤트 리스너, 타이머 등)를 정리

</details>


<details>
<summary>CSR 트리 구조와 흐름</summary>

```
          Request
             |
     ┌──> Browser ────────────┐
     |                        |
 Empty HTML            JavaScript Bundle
     |                        |
     |       ┌────────────────┘
     |       ▼
 DOM Rendering (React mounts)
             |
    Fetch Data (API Call)
             |
    Update State (React)
             |
 Re-Render (Dynamic UI Ready)

```

#

- **장점**
  - 서버 부하가 적음 (렌더링 작업이 브라우저에서 이루어짐)
  - 복잡한 UI 구현과 동적 상호작용에 유리
  - SPA(Single Page Application)로 구현 시 페이지 전환 속도가 빠름

- **주의사항**
  - 초기 화면 로드 속도가 느릴 수 있음 (JavaScript 번들 크기에 따라 다름)
  - SEO(검색 엔진 최적화)에 불리 (추가적인 작업 필요)
  - JavaScript 의존도가 높아 비활성화된 환경에서 동작하지 않을 수 있음

#

### CSR 작업 과정

1. **Request**  
   브라우저가 서버에 요청을 보냄

2. **서버 응답**  
   서버는 **빈 HTML** 템플릿과 **JavaScript 번들 파일**을 브라우저로 전달
   
   - HTML: `<div id="root"></div>` 같은 기본 템플릿.
   - JavaScript 번들: React 및 애플리케이션의 로직이 포함된 코드.

3. **브라우저 처리**  
   브라우저는 JavaScript 번들을 실행하여 React를 초기화하고, DOM을 생성  
   (React가 HTML을 동적으로 생성하여 DOM에 렌더링)

4. **데이터 요청**  
   React는 API 호출을 통해 필요한 데이터를 가져옴  
   이 과정은 비동기 작업으로 진행

5. **React 상태 업데이트**  
   API 호출이 완료되면 React의 상태(state)가 업데이트

6. **UI 업데이트 (Re-Render)**  
   React는 변경된 상태를 반영하여 컴포넌트를 다시 렌더링  
   사용자에게 동적으로 업데이트된 UI가 표시

</details>

#

# 번외

<details>
<summary>SSR에서 React와 서버-클라이언트의 동작 흐름(비동기 기준)</summary>

```
        Component.jsx
              |
Compile (JSX → JavaScript)                                                                      END
              |                                                                                  |
       Server Rendering (SSR)                                                             Component Unmount
              |                                                                                  |
              |                                                                                  |
              └─> Server Render HTML ─────→ Send to Browser ─────→ Hydration ────────────── React Client
                    |                                |                                           |
                    |                                |                                           |
                    └─> CallStack                    |                                           |
                          |                          └─────────────────────────────> Browser Rendering (HTML → DOM)    
                          |                                                                      |
             << Server is Rendering HTML >>                                                      |
                          |                                                                      |
                          └─> Pre-Fetched Data (API Calls, etc.) ──── React State (Initial) ─────┤
                                                        |                                        |
                                                        |                                        |
                                                        └───────────<< React Hydrated >>─────────┘
```
</details>


<details>
<summary>SSR 트리 구조와 흐름</summary>

```
             Request
                |
      ┌────── Server ───────┐
      |                     |
 HTML with Data      API Call (Pre-fetch Data)
      |                     |
      └─> Send to Browser ──┘
               |
      Browser Rendering (HTML → DOM)
               |
      Hydration (React Client Activation)
               |
         React Activation
               |
      Interactive (Dynamic UI Ready)


```

#
- 장점
  - 초기 화면 로드 속도가 빠름 (HTML에 데이터가 포함되어 있으므로)
  - SEO(검색 엔진 최적화)에 유리
- 주의사항
  - 서버 부하가 증가할 수 있음
  - 클라이언트와 서버 간의 데이터 동기화(Hydration) 과정에서 복잡성이 증가할 수 있음

#

### SSR 작업 과정

1. **Request**
   - 클라이언트(브라우저)가 서버에 HTML 요청을 보냅니다.

2. **Server Rendering**
   - 서버는 React 컴포넌트를 실행하여 HTML을 생성
   - 필요한 데이터를 서버에서 미리 로드(API 호출)하여 HTML에 포함

3. **HTML 전송**
   - 서버는 생성된 HTML을 브라우저로 전송
   - HTML에는 데이터가 포함되어 있으므로 브라우저가 이를 즉시 렌더링할 수 있음

4. **Browser Rendering**
   - 브라우저는 서버에서 받은 HTML을 기반으로 DOM(Document Object Model)을 생성

5. **Hydration**
   - React의 클라이언트 코드(JavaScript)가 브라우저에서 실행되어 이미 렌더링된 HTML과 연결
   - Hydration 단계에서 React는 이벤트 핸들러 등을 초기화하여 동적 동작을 활성화

6. **React Activation**
   - React 컴포넌트가 완전히 활성화
   - 클라이언트 측 동적 상호작용이 가능해짐

7. **Interactive**
   - 최종적으로 사용자와의 동적 상호작용을 지원하는 인터페이스가 준비됨


</details>


# 마치며
 이렇게 우리는 전반적으로 코드와 브라우저가 어떻게 동작하고 이를 리액트가 어떻게 받아들이고 동작하는지 알 수 있다. 부족한 부분이 많지만 이를 해결하고자 계속해서 수정 보완을 할 예정이며 이에대한 요청은 해당 메일로 문의 바란다.
- [4Bee.code@gamil.com](https://mail.google.com/mail/?view=cm&to=4Bee.code@gmail.com)

# KeyWord
> 해당 Wiki에서 다룬 주용한 개념을 키워드로 정리하면 다음과 같습니다.
- DOM
- Tree
- CallStack
- Call(back)Queue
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
- Update
- Unmount
