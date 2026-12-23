# 인수인계 노트

새 세션이 가장 먼저 읽는 문서. 현재 상태만 담고 짧게 유지한다. 지난 기록은 git log에 있다.

## 현재 상태 (2026-12-23)

- 단계: 설계와 UI 시안 승인 완료. **M0 시작 가능**. 앱 코드는 아직 없다.
- 브랜치: `claude/vibrant-keller-6lh73k`
- UI 시안: https://claude.ai/artifact/2FPDTLEQri8Ty55e9YbwDR (artboard 14개)

## 다음 할 일

1. `docs/ROADMAP.md`의 M0를 시작한다 (Vite + React + TS 골격, `npm run check`, WebKit CI, Cloudflare 배포).
2. M0에서 Cloudflare 계정 연결이 필요하다. 사용자에게 계정 접근을 요청할 것.

## 사용자 결정 대기

- D10: retro 엔진 구성 (제안: 규칙 엔진이 만들고 Lucy는 후보 제시와 설명)

## 주의할 점

- `occjs`의 TypeScript 정의는 실제 런타임과 다르다. `docs/spikes/2026-12-22-qm-engine.md`의 호출 예시를 쓴다.
- 개발 컨테이너에는 Chromium만 있다. WebKit 동작과 실제 기기의 속도, 메모리는 아직 측정하지 않았다.
