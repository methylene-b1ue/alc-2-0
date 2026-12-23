# 인수인계 노트

새 세션이 가장 먼저 읽는 문서. 현재 상태만 담고 짧게 유지한다. 지난 기록은 git log에 있다.

## 현재 상태 (2026-12-23)

- 단계: **설계와 UI 시안 확정. 앱 코드는 아직 한 줄도 없다.** 다음은 M0.
- 브랜치: `main` (작업 브랜치 `claude/vibrant-keller-6lh73k`를 합침)
- UI 시안: https://claude.ai/artifact/2FPDTLEQri8Ty55e9YbwDR — artboard 14개 (소유자만 열람)
  - iPad: 작업보드 · 단계 편집 · 검증 오류와 Lucy 제안 · Lucy 대화 · Retro · 내보내기 · 라이브러리 · MO와 전하 · NMR
  - iPhone: 작업보드 · Lucy 대화 · 화살표 그리기 · Lucy 힌트 · MO
- 결정: D1–D11 전부 확정 ([docs/DECISIONS.md](docs/DECISIONS.md))
- 검증한 것: 전자 장부 모델을 Python으로 8개 사례에서 확인, GFN2-xTB를 브라우저에서 측정
  (formaldehyde 26ms, caffeine 31ms, ibuprofen 68ms, MO cube 50³ 143–403ms)
- 확인하지 못한 것: 실기기(iPad·iPhone WebKit)에서의 속도와 메모리, `occjs.wasm` 전송,
  `StorageManager.persist()` 실제 동작. 전부 M0에서 측정한다.

## 다음 할 일

M0을 시작한다 ([docs/ROADMAP.md](docs/ROADMAP.md)).

1. Vite + React + TypeScript 골격을 만든다. 모듈은 `chem` / `app` / `ui` / `compute` / `storage` / `lucy`
   ([docs/DESIGN.md](docs/DESIGN.md)의 경계를 지킨다. `chem`은 React와 DOM을 모른다).
2. `npm run check` = type check + lint + 모듈 경계 검사(dependency-cruiser 등) + Vitest.
3. CI에 Playwright WebKit을 넣는다. 컨테이너에는 Chromium만 있으니 CI에서 돌린다.
4. Cloudflare Workers로 빈 페이지를 배포한다. **여기서 사용자의 Cloudflare 계정 연결이 필요하다.**
5. 실기기에서 빈 캔버스를 열고, 양자화학 엔진의 속도·메모리를 재서
   `docs/spikes/2026-12-22-qm-engine.md`에 추가한다.

완료 기준: 실기기에서 빈 캔버스가 열리고, 실기기 측정값이 spike 문서에 적힌다.

## 사용자 결정 대기

없음. D1–D11 모두 확정.

## 주의할 점

- `occjs`의 TypeScript 정의는 실제 런타임과 다르다 (`mo.energies` 없음 → `mo.orbitalEnergies`,
  `generateMOCube`는 부호 없는 밀도를 준다). `docs/spikes/2026-12-22-qm-engine.md`의 호출 예시를 그대로 쓴다.
- `occjs.wasm`은 26.9 MiB라 Cloudflare 정적 파일 한도(25 MiB)를 넘는다. gzip(8.3 MB)으로 올리고
  `DecompressionStream`으로 푼다.
- occjs는 분자마다 `delete()`를 호출하지 않으면 메모리가 계속 는다 (6개에 690 MB). iPhone에서 가장 위험한 지점.
- UI 시안은 Python 스크립트로 만든 정적 artboard다. 소스는 세션 스크래치패드에 있었고 저장소에 없다.
  시안을 고칠 일이 생기면 artifact를 직접 편집하거나 새로 만든다.
- 개발 컨테이너에는 Chromium만 있다. WebKit 동작은 CI와 실기기로만 확인할 수 있다.
