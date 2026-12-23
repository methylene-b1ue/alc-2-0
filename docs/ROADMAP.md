# 로드맵

각 마일스톤은 혼자서도 쓸 수 있는 상태로 끝난다. 완료하려면 `npm run check` 통과와 **사용자의 iPad 또는 iPhone 실기기 확인**이 모두 필요하다.

| | 내용 | 완료 기준 |
|---|---|---|
| **M0 기반** | Vite + React + TypeScript 골격, `npm run check`(type, lint, 모듈 경계, 단위 테스트), WebKit 포함 CI, 배포 | 실기기에서 빈 캔버스가 열린다. 양자화학 엔진의 속도와 메모리를 실기기에서 재고 spike 문서에 기록한다 |
| **M1 작도** | 원자, bond, 고리, 전하, wedge/dash, 선택과 이동, undo, 구조 검증, SMILES/molfile 입출력, 자동 저장, 백업 파일 | ibuprofen, caffeine, glucose를 iPhone에서 손가락으로 그릴 수 있다. 앱을 강제 종료해도 작업이 남는다 |
| **M2 메커니즘** | 화살표, step, 재계산, resonance, 메커니즘 검증, 여러 메커니즘을 담는 보드, 내보내기(SVG/PNG/PDF/.alc/MOL/SMILES) | `MECHANISM.md`의 기준 사례 통과. aldol 전체를 그린 뒤 step 1을 고쳐도 뒤 step이 이어진다 |
| **M3 라이브러리** | 저장한 분자와 기본 제공 분자, 이름/구조/substructure 검색, 태그, 휴지통, 기기 간 동기화, 로그인 | iPad에서 그린 것을 iPhone에서 이어서 편집한다. 양쪽에서 고쳐도 어느 쪽도 사라지지 않는다 |
| **M4 Lucy** | 전용 대화 탭, 캔버스 읽기, 그려 주기와 출발 물질 세팅, 수정 제안, 힌트 모드, 비용 표시와 한도 | Lucy가 메커니즘의 잘못된 화살표를 짚는다. 제안은 미리보기와 승인을 거쳐야만 반영된다 |
| **M5 3D와 성질** | 3D viewer, conformer 비교, dihedral 회전, 작용기, pKa, 3D 내보내기(XYZ/MOL/glTF) | cyclohexane chair와 butane anti/gauche를 비교한다. pKa마다 근거 유형이 보인다 |
| **M5.5 Retro** | 규칙 기반 retrosynthesis 제안, 경로 트리, 보드에 메커니즘으로 전개 | aspirin과 ibuprofen에서 2단계 이상의 경로가 나오고, 각 disconnection의 근거와 한계가 보인다 |
| **M6 MO** | Hückel, GFN2-xTB, MO diagram, HOMO/LUMO, ESP, 2D 전하 | benzene의 π MO 축퇴와 acetate 두 O의 동일한 전하가 보인다 |
| **M7 Spectra** | IR, 1H/13C NMR, peak와 원자의 상호 강조 | acetone의 C=O stretch와 ethyl acetate의 1H NMR(splitting, integration)이 맞는다 |
| **M8 컴퓨터** | 단축키, 넓은 화면 배치, 다중 선택 | 마우스와 키보드만으로 모든 기능을 쓴다 |

## 순서의 이유

- M1과 M2가 앱의 정체성이고, 나머지 기능은 모두 구조 모델을 입력으로 쓴다.
- 동기화(M3)를 Lucy보다 먼저 둔다. iOS 브라우저 저장소는 지워질 수 있어 데이터 보호가 우선이고, Lucy에 필요한 서버와 로그인도 이때 생긴다.
- M5.5(retro)는 M2의 메커니즘 모델과 M3의 라이브러리를 입력으로 쓴다. 규칙 기반이므로 문헌 검색과 혼동하지 않게 표시한다.
- M4 이후는 서로 거의 독립이라 필요에 따라 순서를 바꿀 수 있다. M6은 M5의 3D 좌표가 필요하다.
