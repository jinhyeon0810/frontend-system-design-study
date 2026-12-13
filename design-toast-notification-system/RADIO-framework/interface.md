# Interface

## 1. 외부 API (앱 코드에서 사용)

toast.success(title, options?)
toast.error / warning / info 위와 같은 형태
toast.dismiss(id)

## 2. Store API

subscribe(listener)
getSnapshot()
add(type, title, options?)
dismiss(id), dismissAll()

## 관측 이벤트

### toast_shown {id, type, delayMs}

- delayMs를 통해 토스트가 뜨는데 얼마만큼의 지연이 있었는지 확인 가능
- delayMs는 만들어진 뒤 대기열에 있었던 시간

### toast_dismissed {id, reason: 'timeout' | 'manual' | 'programmatic'}

- dismissed된 reason을 보며 toast duration 등의 속성을 판단할 수 있음
- manual이 많을경우, 사용자에게 거슬린다고 판단할 수도 있음

### toast_dupliacted_suppressed {dedupeKey}

- 중복이라 합쳐진 순간, 높을수록 해당하는 에러가 반복된다는 신호

### toast_queue_overflow {droppedId}

- 넘쳐서 대기열에서 버린 것들, 사용자가 못 본 알림이 있을 수 있음
