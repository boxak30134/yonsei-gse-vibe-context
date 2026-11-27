# 문서 재열람 시 마지막 페이지·스크롤 위치 복원 패턴 (초기 0 덮어쓰기 & 비동기 레이아웃 클램핑 방어)

## 1. 문제 현상
- 다중 페이지 문서나 PDF 뷰어 탭을 닫았다가 앱을 재실행하면, 마지막에 보던 문서 탭은 열리더라도 **항상 첫 페이지 상단(`scrollTop = 0`, `pageIndex = 0`)으로 초기화**되는 현상.
- 단순히 마운트 시 `scrollTop`을 대입하더라도, 비동기 이미지/문서 높이가 아직 확정되지 않았거나 초기 스크롤 스파이 이벤트가 `0`으로 상태를 덮어써 복원이 실패하는 문제가 빈번하다.

## 2. 근본 원인
1. **탭 식별자만 영속화**: 열린 탭 ID 목록만 저장하고 문서별 열람 메타데이터(`pageIndex`, `scrollTop`, `scrollLeft`, `zoom`)를 영속 저장하지 않음.
2. **초기 마운트 레이스 컨디션**:
   - 마운트 직후 `scrollTop = 0` 상태에서 발생하는 첫 `scroll`·`ResizeObserver`·스크롤 스파이 콜백이 저장된 마지막 위치를 `0`으로 덮어씀.
   - 비동기 페이지/이미지 렌더링으로 `viewport.scrollHeight`가 뒤늦게 커지는 경우, 초기 1회 `viewport.scrollTop = savedTop` 호출이 브라우저에 의해 현재 `scrollHeight` 상한으로 잘림(clamping).

## 3. 해결 패턴
1. **문서별 위치 맵 영속화 (LRU 상한 포함)**:
   - 탭 스토어(`localStorage` persist)에 `viewPositions[docId] = { pageIndex, scrollTop, scrollLeft, zoom, updatedAt }`를 저장하고, 오래된 항목은 최대 N개(예: 100개) 기준으로 정리한다.
2. **세션 초기화 단계에서 상태 선반영**:
   - 뷰포트 DOM이 붙기 전 세션 모델 생성 시점에 저장된 `pageIndex`(현재 문서 페이지 수 범위로 클램핑)와 `zoom`을 먼저 복원해 페이지 배지·레이아웃 기준을 맞춘다.
3. **복원 가드(`isRestoringRef`) + 지연 재적용(`rAF` / `setTimeout`)**:
   - 복원이 완료되기 전까지 스크롤 스파이·디바운스 저장이 저장소에 `0`을 쓰지 않도록 `isRestoringRef`로 차단한다.
   - 즉시 `scrollTop`/`scrollLeft`를 반영한 뒤 `requestAnimationFrame` 및 짧은 타임아웃(예: `180ms`)으로 비동기 높이 확장 이후에도 목표 오프셋을 재확인·보정한다.
4. **우선순위 예외 및 이탈 플러시**:
   - 딥링크·블록 앵커 이동(`pendingScroll`)이 존재하면 이전 열람 위치 복원을 건너뛰어 링크 목적지 스크롤을 우선한다.
   - `scrollend` / 150ms 디바운스뿐 아니라 탭 언마운트, `pagehide`, `beforeunload` 이벤트에서 즉시 위치를 플러시한다.

## 4. 주의점
- 문서가 수정되어 페이지 수가 줄어든 경우를 대비해 `pageIndex`는 반드시 `[0, pages.length - 1]` 범위로 클램핑해야 한다.
- 분할 화면(Split Pane)을 지원하는 경우 각 패널의 `docId`별로 독립된 키로 위치를 저장·복원해야 서로의 스크롤을 덮어쓰지 않는다.
