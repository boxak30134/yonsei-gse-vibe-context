---
title: AI 슬라이드 디자인 적용 시 기존 내용 삭제·타이틀 하단 잘림 및 편집 Enter 확정 버그 해결
major: 교육공학 / 공통
tags: [ai-design, json-patch, content-preservation, text-clipping, textarea, ime, rich-text]
date: 2026-11-30
---

# AI 슬라이드 디자인 적용 시 기존 내용 삭제·타이틀 하단 잘림 및 편집 Enter 확정 버그 해결

## [문제 상황]
1. **AI 디자인 적용 시 기존 내용 삭제**: 슬라이드에 '디자인 입히기'를 실행하면 기존 텍스트 일부, 도형 내 텍스트, 표, 이미지가 사라지는 현상이 발생했다.
2. **타이틀 글자 하단 잘림**: 디자인 적용 후 큰 폰트의 제목 텍스트 상자 하단이 짤려서 보였다.
3. **도형·텍스트 편집 `Enter` 반영 지연**: 텍스트 수정 후 `Enter`를 눌러도 즉시 반영되지 않고 이전 텍스트로 보였다가 다시 클릭해야 반영되거나, 도형 내 다중 줄 입력이 불가능했다.

## [원인 분석]
1. **프롬프트 직렬화 절삭 및 패치 덮어쓰기**:
   - 슬라이드 요약 시 `el.text.slice(0, 180)`, `el.rows.slice(0, 6)`, `elements.slice(0, 24)`로 입력을 잘라 보내고 `"요소 수 16개 이하"` 제약을 두어, 모델이 긴 텍스트나 초과 요소를 누락한 채 `elements` 전체 배열을 반환해 기존 콘텐츠가 덮어써지며 삭제되었다.
2. **폰트 메트릭을 무시한 텍스트 박스 높이(`h`)**:
   - `TextBoxItem`에 `padding: 8` + `leading-snug`(1.375) + `overflow-hidden`이 적용되어 있으나, AI가 반환한 `h`(예: `fontSize: 32`에 `h: 60`)에 대해 줄바꿈과 패딩을 반영한 최소 높이 보정이 없었다.
3. **`<input>` 단일 줄 제한 및 `onKeyDown`·`onBlur` 이중 커밋 충돌**:
   - 도형 편집기가 `<input>`이어서 다중 줄 입력이 불가능했고, `Enter` 키 핸들러가 `onCommit(draft)`와 `onBlur`를 동시에 타거나 최신 `e.currentTarget.value`를 전달하지 않아 상태가 되돌아갔다.

## [해결 패턴]
1. **원본 콘텐츠 100% 전달 + 파싱 후 누락 요소 자동 복원**:
   - `serializeElementSummary`의 텍스트·표·요소 수 임의 `.slice()` 제한을 제거하고, 시스템 프롬프트에 기존 `id` 유지 및 100% 보존 원칙을 명시했다.
   - `parseDesignPatchFromResponse` 마지막 단계에서 원본(또는 부분 디자인 대상) 요소 중 반환 목록에 ID가 없고 정규화된 텍스트·표·이미지도 포함되지 않은 요소를 자동 복원하도록 방어 로직을 추가했다.
2. **텍스트 높이 자동 계산(`estimateMinTextBoxHeight`) + 투명 박스 `overflow-visible`**:
   - 글자 폭(CJK vs ASCII)·줄바꿈(`\n` 및 래핑)·`fontSize * 1.4`·`padding * 2`를 합산해 최소 필요 높이를 산출하고 `Math.max(h, Math.min(SLIDE_HEIGHT - y, minH))`로 보정했다.
   - 배경색이 없는 텍스트 박스는 `overflow-visible`을 사용해 OS별 폰트 메트릭 차이로 하단이 잘리지 않게 했다.
3. **단일 커밋 가드(`committedRef`) + `<textarea>` 통일 + 부분 서식(`TextRun`)**:
   - `TextBoxItem`과 `ShapeBoxItem` 모두 `<textarea>`를 사용하고 `committedRef`로 `Enter`(미Shift)/`Escape`/`onBlur` 중복 커밋을 차단하며, `Shift+Enter`로 줄바꿈을 지원한다(`isImeComposing` 체크 필수).
   - 한 칸 내 부분 글자 크기·폰트·색상 조절은 평문 `text`를 유지한 채 `textRuns?: TextRun[]`를 병행하고, 툴바 클릭 시 `data-text-toolbar="true"`의 `e.relatedTarget` 체크로 편집 모드가 닫히지 않게 유지한다.

## [에이전트 방어 규칙 제안]
- AI 디자인 패치처럼 전체 `elements` 배열을 치환하는 기능에서는 프롬프트 입력 단계의 문자열·배열 절삭을 피하고, 파서 단계에서 누락된 이미지·표·비어 있지 않은 텍스트를 복원하는 안전장치를 둔다.
- AI가 생성한 텍스트 박스의 `h`는 반드시 `fontSize`, 예상 줄 수, `padding` 기준으로 최소 높이를 재계산해 하단 잘림을 방지한다.
