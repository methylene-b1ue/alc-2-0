# Alc.

유기화학 workbench 웹앱. 사용자는 개발자 본인 1명이고, 기준 환경은 iPad와 iPhone의 Chrome(WebKit 엔진)이다.

현재 상태: @HANDOFF.md

## 규칙

1. UX와 maintainability가 최우선이다. 둘이 충돌하면 사용자에게 묻는다.
2. UI 언어는 한국어, 화학 도메인 용어는 영어로 쓴다. (예: "nucleophile을 선택하세요")
3. 화학적 사실은 `chem` 코드가 계산한다. Lucy(AI)의 출력으로 구조를 직접 바꾸거나 검증을 통과시키지 않는다.
4. 추정값에는 항상 방법과 한계를 함께 표시한다. (예: "GFN2-xTB, gas phase")
5. 외부 화학 라이브러리는 어댑터 한 곳에서만 import한다. `chem`은 React와 DOM을 모른다.
6. 저장 데이터의 형식을 바꾸면 `schemaVersion`을 올리고 migration과 테스트를 함께 넣는다.
7. API key를 저장소나 브라우저 코드에 넣지 않는다. 이 저장소는 public이다.
8. 채팅 보고는 간결하게 한다.
9. 세션을 마칠 때 `/wrap-up`으로 HANDOFF.md를 갱신한다.

## 목차 (필요할 때만 읽기)

| 문서 | 읽을 때 |
|---|---|
| [docs/PRODUCT.md](docs/PRODUCT.md) | 요구사항 원문과 범위를 확인할 때 |
| [docs/DESIGN.md](docs/DESIGN.md) | 구조, 스택, 모듈 경계를 확인할 때 |
| [docs/UX.md](docs/UX.md) | 화면이나 입력 동작을 만들 때 |
| [docs/MECHANISM.md](docs/MECHANISM.md) | 에디터, arrow-pushing, 검증을 만질 때 |
| [docs/ROADMAP.md](docs/ROADMAP.md) | 다음 작업과 완료 기준을 확인할 때 |
| [docs/DECISIONS.md](docs/DECISIONS.md) | 결정을 뒤집거나 새로 내릴 때 |
| [docs/spikes/](docs/spikes/) | 양자화학 엔진을 붙일 때 |
