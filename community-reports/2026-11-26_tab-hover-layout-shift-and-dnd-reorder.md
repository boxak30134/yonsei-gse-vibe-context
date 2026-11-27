# 탭 Hover 시 너비 변동에 의한 닫기 버튼 오클릭 방지 및 드래그 순서 이동 패턴

## 1. 문제 현상
- 문서 탭에 마우스를 올릴 때 보조 아이콘 버튼이 나타나면서 탭 너비(`width`)가 갑자기 커지고, 이로 인해 우측의 `X` 닫기 버튼이 마우스 커서 아래로 밀려 들어와 의도치 않게 탭을 닫게 됨.

## 2. 근본 원인
- 보조 버튼에 `hidden group-hover:inline-flex` (`display: none ↔ inline-flex`) 클래스를 적용해 Hover 여부에 따라 레이아웃 박스 크기가 동적으로 변함.

## 3. 해결 패턴
- **고정 크기 레이아웃 슬롯 유지**:
  - `display: none` 토글을 제거하고 `inline-flex h-5 w-5 shrink-0`으로 항상 동일한 공간을 점유하게 둔다.
  - 시각적 노출과 클릭 가능 여부만 `opacity-0 pointer-events-none group-hover:opacity-60 group-hover:pointer-events-auto focus-visible:opacity-100 focus-visible:pointer-events-auto`로 전환해 Hover 전후 너비 변위 `0px`를 보장한다.
- **드래그 앤 드롭 & 키보드 순서 이동 격리**:
  - 탭 요소에 `draggable`과 `Alt+ArrowLeft/Right` 키보드 이동을 구현하되, 내부 액션 버튼(`X`, 분할 등)에서는 `onDragStart` 차단 및 `onMouseDown`/`onClick` `stopPropagation()`으로 드래그·탭 활성화 간섭을 막는다.

## 4. 주의점
- 탭 순서 배열만 원자적으로 재정렬하고 활성 탭 ID나 에디터 세션 키(`noteId`)는 그대로 유지해야 순서 이동 시 편집 상태가 초기화되지 않는다.
