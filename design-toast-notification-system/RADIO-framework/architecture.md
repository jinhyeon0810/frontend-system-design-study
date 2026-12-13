# Architecture

## 이벤트 구독 패턴을 선택한 이유

토스트를 띄우는 코드를 React 컴포넌트와 분리하며, React 컴포넌트의 바깥 모듈에서도 동일한 방식으로 토스트를 띄울 수 있도록 external store와 구독 구조를 적용하였습니다.

다른 구현 방식들과 trade-off

1. 이벤트 구독/외부 스토어
   장점 : React 컴포넌트 밖에서도 호출 가능 (API 전역 오류 처리 등 여러 계층에서 사용가능)
   단점 : 구독자 등록 및 해제, 상태 관리 복잡도 추가

2. Context + 커스텀 훅
   장점 : React 안에서 쓰기 쉽고, 상태 흐름이 명확함
   단점 : 훅을 쓸 수 없는 모듈에서는 사용이 불가능

3. 전역 상태 라이브러리(zustand)
   장점 : React와 외부에서도 사용이 가능함.
   단점 : 라이브러리 의존도, 토스트 알림만을 위한 도입이면 과할 수 있음

toast.success(...)
↓
ToastStore.add()
↓
Store 상태 변경
↓
subscribe listener notify
↓
ToastContainer re-render
↓
ToastItem 렌더링

1. toast.success() 호출 -> store가 상태를 바꿉니다.
2. store가 등록된 구독자(listener)들을 전부 호출합니다.
3. React가 getSnapshot()으로 새 상태를 받아 이전 참조값과 비교를 합니다.
4. 값이 다를 때만 그 store를 구독한 컴포넌트가 리렌더 됩니다.
