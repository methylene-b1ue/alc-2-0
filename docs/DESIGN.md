# Alc. 전체 설계 보고서

버전 1, 2026-12-22. 상태: 사용자 승인 대기.

## 1. 요약

Alc.는 **구조를 그리면 전자의 이동을 계산하는 작업대**로 설계한다. 그림을 저장하는 대신 valence electron의 위치를 저장하므로 생성물, formal charge, 타당성 검증, 3D와 MO 계산의 입력이 모두 한 모델에서 나온다.

- **요구한 기능은 모두 브라우저에서 구현할 수 있다.** 가장 불확실했던 두 가지를 먼저 시험했다. MO 계산은 caffeine 크기에서 약 0.03초에 끝났고, 전자 이동 모델은 SN2, E2, 첨가, radical 반응의 생성물을 맞게 만들었다.
- **에디터는 직접 만들고, 3D와 양자화학은 검증된 라이브러리를 쓴다.** 직접 만드는 노력은 Alc.만의 가치인 arrow-pushing과 터치 UX에 집중한다.
- **작업은 기기에 먼저 저장하고 서버로 동기화한다.** iOS 브라우저의 저장소만 믿으면 작업을 잃을 수 있다.
- **가장 큰 남은 위험은 iPhone의 메모리다.** 아직 실기기에서 재지 않았으며, 첫 마일스톤에서 확인한다.

승인이 필요한 결정은 [9장](#9-결정이-필요한-것)에 있다.

## 2. 설계를 결정한 조건

| 조건 | 설계에 미친 영향 |
|---|---|
| iPad와 iPhone의 Chrome | 엔진이 Chromium이 아니라 WebKit이라고 보고 WebKit으로 테스트한다. 터치와 Pencil이 기본 입력이다 |
| 1인 개발, 세션 단위 작업 | 모듈 경계를 도구로 강제하고, 문서는 역할마다 하나만 둔다 |
| 학습에서 연구로 이어짐 | 빠른 추정과 정밀한 계산을 구분해 표시한다. SMILES, molfile로 데이터를 꺼낼 수 있다 |
| Claude Pro와 API는 별도 결제 | Pro는 Claude Code를 통한 개발에, API는 앱 안의 Lucy에 쓴다. Pro 구독으로 Lucy를 호출할 수는 없다 |
| public 저장소 | API key와 개인 작업물을 저장소에 두지 않고, 배포한 앱은 로그인 뒤에만 열리게 한다 |

## 3. 전체 구조

```mermaid
flowchart TB
  subgraph B[브라우저]
    UI[ui: 화면과 입력] --> APP[app: 상태, undo, 작업 흐름]
    APP --> CHEM[chem: 구조, 메커니즘, 검증]
    APP --> COMP[compute: 3D, MO, spectra]
    APP --> STORE[storage: 저장, 동기화]
    APP --> LUCY[lucy: 대화, 도구]
    COMP --> CHEM
    STORE --> CHEM
    LUCY --> CHEM
    COMP -.-> W[Web Worker: OpenChemLib, occjs]
    STORE -.-> IDB[(IndexedDB)]
  end
  STORE -.-> CF[Cloudflare Worker]
  LUCY -.-> CF
  CF --> D1[(D1)]
  CF --> API[Anthropic API]
```

의존 방향은 위에서 아래로만 흐른다. `chem`은 순수 TypeScript로, 화면도 네트워크도 모른다. 그래서 화학 규칙을 브라우저 없이 빠르게 테스트할 수 있다. 이 경계는 lint 규칙으로 검사한다.

    src/
      chem/      structure, mechanism, validate, groups, pka, io
      compute/   conformer, xtb, huckel, ir, nmr  (각각 Worker와 어댑터)
      storage/   db, migrations, sync, backup
      lucy/      client, tools, prompt
      app/       store, commands
      ui/        canvas, panels, library, viewer3d, design
    server/      인증 확인, API 중계, 동기화
    tests/       golden (화학 기준값), e2e (WebKit)

### 스택

| 역할 | 선택 | 비고 |
|---|---|---|
| 앱 | TypeScript, React, Vite, Zustand | 널리 쓰여 자료가 많고 오래 유지하기 쉽다 |
| 2D 캔버스 | 자체 SVG | 이미지로 그대로 내보낼 수 있다 |
| cheminformatics | OpenChemLib | SMILES, substructure, conformer, MMFF94 |
| 양자화학 | occjs (WASM) | GFN2-xTB. 필요할 때만 내려받는다 |
| 3D | 3Dmol.js | isosurface와 cube 형식 지원 |
| 저장 | IndexedDB(Dexie), Cloudflare D1 | |
| 테스트 | Vitest, Playwright WebKit | 실기기 확인을 대신하지는 못한다 |

## 4. 핵심: 구조와 메커니즘

세부 규칙은 [MECHANISM.md](MECHANISM.md)에 있다. 요점은 세 가지다.

1. **화살표는 그림이 아니라 연산이다.** lone pair나 bond에서 전자를 꺼내 다른 자리로 옮긴다. 생성물과 전하는 결과로 나온다.
2. **이어서 편집할 수 있다.** 앞 step을 고치면 뒤 step이 다시 계산된다. 맞지 않게 된 화살표는 지우지 않고 표시한다.
3. **검증은 막지 않고 설명한다.** octet 위반 같은 확실한 오류, pKa에 근거한 경고, 단순 참고를 구분한다.

모든 편집은 `command`로 실행한다. 덕분에 undo, 자동 저장, Lucy의 수정 제안이 같은 경로를 쓴다.

## 5. 기능별 설계

| 기능 | 방법 | 한계와 표시 |
|---|---|---|
| 작용기 | substructure 패턴. 겹치면 큰 쪽을 우선 (ester는 ether로 세지 않음) | |
| Conformation | OpenChemLib로 여러 conformer 생성, MMFF94로 최적화하고 필요하면 xTB로 재평가. dihedral 회전과 에너지 곡선 | gas phase |
| Acidity | 산성 H마다 pKa. 실험값 표를 우선하고, 없으면 작용기 기준값에 substituent 보정 | 실험값인지 추정값인지 구분하고 범위로 표시 |
| Hückel MO | π 전자계만 직접 계산. α, β 단위의 에너지와 계수 표시 | 교과서 비교용. 평면 conjugation에만 적용 |
| 전체 MO (LCAO) | GFN2-xTB. MO diagram에서 준위를 누르면 3D 모양 표시 | valence 궤도만 다루는 반경험적 방법. 절대 에너지를 실험값과 비교하지 않는다 |
| HOMO, LUMO | 위 결과의 isosurface. 두 위상을 색으로 구분 | 축퇴된 MO는 함께 표시 |
| ESP map | 전자 밀도 표면에 ESP를 색으로 표시 | 분자끼리 비교할 때 색 범위를 고정한다 |
| 2D 전하 밀도 | xTB 원자 전하를 2D 구조 위에 δ+, δ-와 색으로 표시 | formal charge와 다르다는 설명을 붙인다 |
| IR | xTB로 진동수와 intensity 계산, 작용기 표로 band 해석. peak를 누르면 진동 애니메이션 | harmonic 근사. gas phase |
| NMR | additivity rule로 1H와 13C shift 예측. 대칭으로 equivalent H를 묶고 n+1 rule로 splitting 표시 | 추정 근거를 표시. diastereotopic H는 구분해 알린다 |
| 라이브러리 | 이름, 태그, substructure 검색. 학습용 기본 분자 포함. 메커니즘에 바로 넣을 수 있다 | |

MO 엔진은 압축해서 약 10MB이다. 처음 쓸 때 한 번만 내려받아 기기에 보관하고 진행률을 표시한다. 계산은 버튼으로 시작하고, 결과는 구조별로 저장해 다시 쓴다. 측정값과 함정은 [spike 문서](spikes/2026-12-22-qm-engine.md)에 있다.

## 6. Lucy

**역할은 정답을 주는 사람이 아니라 옆에서 함께 푸는 조교다.** 기본은 힌트 모드로, 질문에 단계적으로 답하고 사용자가 원하면 전체 풀이를 보여 준다.

Lucy는 구조를 추측하지 않고 앱의 도구로 확인한다.

| 도구 | 하는 일 | 승인 |
|---|---|---|
| `get_canvas` | 현재 구조, 화살표, 선택 영역, 검증 결과 읽기 | 불필요 |
| `analyze` | 작용기, pKa, 전하, MO 등 앱의 계산 결과 조회 | 불필요 |
| `search_library` | 저장한 분자 찾기 | 불필요 |
| `highlight` | 설명하는 원자와 bond를 캔버스에서 강조 | 불필요 |
| `propose_edit` | 구조나 화살표 수정 제안 | **필요** |

`propose_edit`은 먼저 검증 엔진을 통과해야 한다. 그 뒤 캔버스에 반투명하게 표시되고, 사용자가 적용해야 반영된다. 적용한 뒤에도 undo할 수 있다.

**연결**: 브라우저가 대화와 도구를 진행하고, 서버는 로그인 확인과 API key 추가, 한도 검사만 맡는다. 대화 기록은 덧붙이기만 한다. 최신 모델은 지난 기록을 고친 요청을 거부하고, 고치면 prompt caching도 깨지기 때문이다.

**비용**: 기본 모델은 Claude Opus 5.6(100만 token당 입력 $4, 출력 $20)을 제안한다. 질문 하나를 캐시된 입력 6천, 새 입력 3천, 출력 1.5천 token으로 가정하면 약 $0.04이고, 하루 20개면 월 약 $26이다. Claude Sonnet 5.6은 그 절반이다. 도구를 여러 번 쓰는 질문은 더 든다. 실제 사용량은 앱에 표시하고, 정한 월 한도에 닿으면 멈춘다. Opus 5.6은 대화 데이터가 Anthropic에 30일 보관된다.

## 7. 저장과 데이터 보호

1. 편집이 끝날 때마다 IndexedDB에 저장한다.
2. 온라인이면 서버(D1)로 동기화한다. 두 기기에서 같은 문서를 고쳤으면 자동으로 덮어쓰지 않고 충돌 사본을 만든다.
3. 전체 작업을 파일 하나로 내보내고 가져올 수 있다. 동기화가 생기기 전인 M1부터 제공한다.
4. 지운 문서는 휴지통에 30일 보관한다.

WebKit은 저장 공간이 부족하면 오래 쓰지 않은 사이트의 데이터를 지울 수 있고, 영구 보관 요청은 홈 화면에 추가한 웹앱인지 등을 보고 허용한다([WebKit 저장 정책](https://webkit.org/blog/14403/updates-to-storage-policy/)). 그래서 홈 화면 추가를 권하되 동기화를 최종 안전장치로 둔다.

문서마다 `schemaVersion`이 있어 앱이 바뀌어도 예전 작업을 열 수 있다.

## 8. 품질과 위험

### 테스트

- **화학 기준값**: 답이 분명한 분자와 반응의 결과를 고정해 둔다. 예: 기준 메커니즘 8개, benzene의 Hückel 준위(α±2β, α±β).
- **무작위 검사**: 임의의 편집을 해도 전자 수가 보존되고, undo하면 처음 상태로 돌아온다.
- **WebKit e2e**: 그리기, 저장, 다시 열기 같은 핵심 흐름을 CI에서 실행한다.
- **실기기**: Pencil 감각, 메모리, 저장소 동작은 자동화할 수 없어 마일스톤마다 직접 확인한다.

### 위험

| 위험 | 대응 |
|---|---|
| iPhone에서 MO 엔진이 메모리 부족으로 종료 | M0에서 측정한다. 격자 크기와 원자 수를 제한하고, 그래도 안 되면 iPhone에서는 다른 기기가 계산해 동기화한 결과를 보여 준다 |
| 작은 화면에서 화살표를 정확히 긋기 어려움 | 확대경, 자석처럼 붙는 자리, 탭-탭 입력. M2 초반에 iPhone에서 먼저 시험한다 |
| 추정값을 사실로 오해 | 모든 값에 방법과 한계를 표시한다. Lucy도 같은 표시를 따른다 |
| occjs의 API 변경 | 버전을 고정하고 어댑터 한 파일에서만 부른다 |
| 1인 개발에 비해 넓은 범위 | 각 마일스톤을 그 자체로 쓸 수 있게 끝낸다. 순서는 [ROADMAP.md](ROADMAP.md) |

## 9. 결정이 필요한 것

| | 제안 | 다르게 정하면 |
|---|---|---|
| **배포와 동기화** (D4) | Cloudflare. 무료 범위로 예상하며 계정이 필요하다 | 서버를 두지 않으면 기기 간 동기화가 없고, Lucy의 API key를 기기에 직접 저장해야 한다 |
| **Lucy 모델과 월 한도** (D7) | Claude Opus 5.6, 한도 $30 | Sonnet 5.6은 비용이 절반이다. 앱 설정에서 언제든 바꿀 수 있다 |
| **개발 순서** | 작도 → 메커니즘 → 라이브러리/동기화 → Lucy → 3D → MO → spectra | M4 이후는 순서를 바꿔도 된다 |

M0와 M1은 Lucy 모델과 무관하며, 배포 단계 외에는 Cloudflare 계정 없이 진행할 수 있다. 나머지 기술 결정과 이유는 [DECISIONS.md](DECISIONS.md)에 있다.
