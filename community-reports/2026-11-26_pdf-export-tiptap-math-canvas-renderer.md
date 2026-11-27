# 리치 에디터 PDF 내보내기 시 LaTeX 수식 atom 노드 누락 및 2D Canvas 수식 렌더링 패턴

## 1. 문제 현상
- TipTap/ProseMirror 기반 노트를 Canvas → PDF(`pdf-lib`)로 내보낼 때 일반 텍스트는 정상 출력되지만 인라인 수식(`$...$`)과 블록 수식(`$$...$$`)이 완전히 사라짐.

## 2. 근본 원인
1. **atom 노드 추출 누락**: 에디터 JSON 순회기가 `type === 'text'`와 `content` 배열만 수집하여, `content` 없이 `attrs.latex`만 가지는 `inlineMath`/`blockMath` 같은 atom 노드를 빈 문자열(`''`)로 처리함.
2. **SVG `foreignObject` 캔버스 오염 위험**: KaTeX HTML을 SVG `<foreignObject>`로 감싸 Canvas에 그리면 외부 웹폰트(`.woff2`)가 로드되지 않거나 브라우저 보안 정책으로 `canvas.toBlob()` 시 `SecurityError`가 발생할 수 있음.

## 3. 해결 패턴
- **세그먼트 기반 AST 추출**: 줄 추출 단계에서 단순 문자열 대신 `{ type: 'text' | 'math', ... }` 세그먼트 배열과 블록 수식 플래그를 유지하고, 루비 주석·위키링크·콜아웃·표 셀·원시 `$...$` 구문까지 모두 세그먼트로 보존한다.
- **Taint-Free 2D Canvas 네이티브 수식 렌더러**:
  - 경량 LaTeX AST 파서로 그리스 문자/연산자 유니코드 치환, 아래첨자/위첨자 오프셋 및 축소 폰트(`0.72x`), `\frac` 상하 배치 + 수평 분수선, `\sqrt` 근호를 2D Canvas API(`fillText`, `moveTo`, `lineTo`)로 직접 그린다.
  - 텍스트·수식이 단일 페이지 높이를 초과하면 다음 PDF 페이지로 자동 이월한다.

## 4. 주의점
- Canvas 목(mock)만 사용하는 단위 테스트 환경에서도 안전하게 동작하도록 표준 2D 컨텍스트 기본 메서드(`fillText`, `measureText`, `moveTo`, `lineTo`, `stroke`)만 사용해야 한다.
