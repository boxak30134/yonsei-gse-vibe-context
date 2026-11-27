# CSS Transform 줌 환경에서 고해상도 PDF 재렌더링 포화 및 타일 크롭 패턴

## 1. 문제 현상
- CSS `transform: scale(zoom)`으로 문서를 확대/축소하는 웹/태블릿 뷰어에서 확대 시 `pdf.js` 재렌더링을 트리거해도 고DPR 태블릿에서 텍스트·수식 선명도가 거의 개선되지 않음.

## 2. 근본 원인
1. **CSS `transform` 하의 `clientWidth` 불변**: `transform: scale()`만 변경하면 페이지 요소의 `clientWidth`가 100% 배율 값으로 고정되어, DOM 크기 기반 스케일 계산이 확대를 인지하지 못함.
2. **단일 캔버스 `4096px` 상한 조기 포화**: GPU 텍스처 한계(`4096px`)에 맞춰 페이지 전체를 클램프하면, 고DPR 기기(`dpr >= 2.0`)에서는 `1.5x` 확대 시점부터 이미 픽셀 수가 포화되어 `250%` 확대 시 추가 선명화가 불가능함.
3. **초기 마운트 시 스크롤 컨테이너 미연결**: 에디터 NodeView 생성 시점에는 아직 스크롤 뷰포트 DOM에 부착되기 전이라 `closest('.viewport')`가 `null`이 됨.

## 3. 해결 패턴
- **무감쇠 배율 계산**: `targetScale = (cssWidth / basePdfWidth) * currentZoom * dpr`로 실제 물리 픽셀 밀도에 직결된 배율을 유지한다.
- **전체 캔버스 vs 가시 영역 타일 크롭 하이브리드**:
  - `viewportWidth <= 4096 && viewportHeight <= 4096` 구간은 전체 페이지를 단일 `<canvas>`에 렌더링한다.
  - `4096px` 초과 고배율에서는 배율을 깎지 않고 스크롤 뷰포트와 교차하는 가시 영역(+마진)만 `pdf.js` `transform: [1, 0, 0, 1, -cropX, -cropY]`로 타일 `<canvas>`(`<= 4096px`)에 렌더링하고 CSS `%` 좌표(`left/top/width/height`)로 배치한다.
- **지연 리스너 부착 + LRU 제한**: `requestAnimationFrame`/`ResizeObserver` 시점에 스크롤 뷰포트를 지연 탐색해 `scroll`·`IntersectionObserver`를 연결하고, 활성 고해상도 캔버스는 최대 6개 LRU로 제한한다.

## 4. 주의점
- 타일 모드에서는 확대 상태에서 스크롤 이동 시 타일 경계 이탈 여부를 판정해 `200ms` 디바운스 후 타일 영역만 재렌더링해야 공백이 생기지 않는다.
