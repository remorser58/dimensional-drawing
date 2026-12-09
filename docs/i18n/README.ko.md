# Dimensional Drawing — 프로젝트 개요

[English](README.en.md) | [日本語](README.ja.md) | **한국어** | [简体中文](README.zh-CN.md)

이 문서는 프로젝트 개요이며 전체 번역이 아닙니다. 자세한 명령과 현재 동작은 연결된 주요 문서를 확인하세요.

Dimensional Drawing은 UI 컴포넌트를 치수가 있는 기술 도면으로 만들고 도면을 애니메이션으로 표현하는 두 에이전트 스킬입니다. 이 저장소는 [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing)의 포크입니다.

## 제공하는 기능

- 패딩·간격·모서리 반경·레이어·배치를 변수와 주석이 있는 흑백 도면으로 표현합니다.
- 소스 파일·Storybook·URL·스크린샷을 참고하며 확인하지 못한 치수는 `[TBD]`로 남깁니다.
- 완성 도면의 모션 스킬과 Claude Motion 또는 Playwright·ffmpeg 헤드리스 렌더링 경로가 있습니다.

## 시작하기

[메인 README](../../README.md)와 HTML 예시를 읽고 도면 또는 모션 흐름을 선택하세요. [헤드리스 어댑터 안내](../../skills/dimensional-drawing-motion/adapters/headless/README.md)에 Node.js 18 이상, ffmpeg, 의존성 설치와 렌더링 명령이 나옵니다.

## 지원 범위와 제약

- 도면은 컴포넌트 구조를 설명하며 실제 문구는 의도적으로 생략합니다. 확인할 수 없는 치수를 만들어 넣지 않습니다.
- 원본 README는 Claude Motion과 헤드리스 경로를 설명하고 다른 애니메이션 라이브러리는 미검증으로 구분합니다. 원본 MIT 라이선스와 저작자 표기를 유지합니다.

## 자주 묻는 질문

### 스크린샷으로 도면을 만들 수 있나요?

참고 자료로 사용할 수 있습니다. 다만 이미지에서 확인하지 못한 치수는 실측값처럼 쓰지 않고 미확인 상태로 남겨야 합니다.

### 영상 출력에 Claude가 꼭 필요한가요?

Playwright·Chromium·ffmpeg를 사용하는 헤드리스 어댑터도 있습니다. 별도 렌더링 경로이므로 해당 설정 안내를 따라야 합니다.

## 관련 문서

- [README](../../README.md)
- [Drawing skill](../../skills/dimensional-drawing/SKILL.md)
- [Motion skill](../../skills/dimensional-drawing-motion/SKILL.md)
- [Headless renderer](../../skills/dimensional-drawing-motion/adapters/headless/README.md)
- [Examples](../../skills/dimensional-drawing/examples)
- [License](../../LICENSE)
