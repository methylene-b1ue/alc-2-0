# 결정 기록

새 결정은 아래에 추가한다. 뒤집을 때는 지우지 않고 상태를 "대체됨 → D번호"로 바꾼다.
상태: **제안**(사용자 승인 전), **확정**, **대체됨**.

| ID | 상태 | 결정 | 이유와 버린 대안 |
|---|---|---|---|
| D1 | 확정 | 에디터를 직접 만든다 (SVG) | 핵심인 전자 이동 모델과 터치 UX가 에디터와 한 몸이다. Ketcher는 기능이 많지만 데이터 모델을 바꾸기 어렵고 무겁다(ketcher-react와 core가 압축 전 약 34MB) |
| D2 | 확정 | 전자 장부를 구조의 유일한 원본으로 쓴다 | 전하와 생성물이 자동으로 나온다. [MECHANISM.md](MECHANISM.md) |
| D3 | 확정 | cheminformatics는 OpenChemLib 하나로 한다 | SMILES, substructure, conformer, MMFF94를 JS 1.1MB(데이터 1.4MB 별도)로 제공한다. BSD. RDKit.js는 더 표준적이지만 WASM 7MB대라, 부족한 점이 확인되면 추가한다 |
| D4 | 확정 | Cloudflare Workers + D1 + Access | 배포, API key 보관, 동기화, 로그인을 한 곳에서 해결하고 1인 사용은 무료 범위로 예상한다. 정적 호스팅만으로는 key를 숨길 수 없다 |
| D5 | 확정 | local-first. IndexedDB가 원본, 서버는 동기화용 | 오프라인에서도 즉시 반응한다 |
| D6 | 확정 | MO 계산은 `occjs`의 GFN2-xTB, 학습용은 자체 Hückel | caffeine 31ms로 충분히 빠르다. STO-3G HF는 같은 분자에 27초가 걸려 기본값으로 부적합하다 ([spike](spikes/2026-12-22-qm-engine.md)) |
| D7 | 확정 | Lucy는 Messages API를 직접 쓰고 도구는 브라우저에서 실행한다. 기본 모델 Claude Opus 5.6, 월 한도 $30 | 도구가 화면의 캔버스를 다루고, 수정에는 사용자 승인이 필요하다. Managed Agents는 서버 작업용이라 맞지 않는다 |
| D8 | 확정 | `occjs`(GPL 또는 LGPL 선택)를 LGPL로 쓰고, `xtb-wasm`(GPL 전용)과 `nmr-processing`(CC-BY-NC-SA)은 넣지 않는다 | 저장소가 public이라 라이선스 선택지를 남겨 둔다 |
| D9 | 확정 | NMR은 공개된 additivity rule로 시작한다 | nmrshiftdb2가 더 정확할 수 있으나 데이터 라이선스가 이용 소프트웨어의 오픈소스화를 요구한다는 안내가 있어, 도입 전에 원문 확인이 필요하다 |
| D10 | 제안 | Retrosynthesis는 `chem`의 규칙 엔진이 만들고, Lucy는 후보 제시와 설명만 한다 | 규칙 엔진은 같은 입력에 같은 답을 주고, 오프라인이며, 비용이 0이고, 틀린 구조를 만들 수 없다(생성물을 valence로 검증). Lucy 단독은 교과서에 없는 반응까지 떠올리지만 환각과 비용·재현성 문제가 있고, 규칙 3("화학적 사실은 chem이 계산한다")에 어긋난다. 둘을 합쳐 Lucy가 후보를 말하면 규칙 엔진이 검증한 것만 보여 준다 |
| D11 | 제안 | 2D 전하 밀도는 어두운 캔버스 위의 그라데이션 glow로 그린다 | 전하의 크기를 색의 넓이와 밝기로 한 번에 읽을 수 있다. 밝은 배경에서는 glow가 뿌옇게 보여 어두운 캔버스를 이 뷰에만 쓴다. 숫자와 부호를 함께 적어 색에만 의존하지 않는다 |

## D10 보충: retro 엔진 구성

1. **규칙 엔진(M5.5, 기본)**: 작용기 패턴 → disconnection 규칙 20~30개(ester·amide 가수분해, Grignard, aldol, Friedel–Crafts, Wittig, Diels–Alder, 환원·산화 FGI 등). 각 규칙은 전구체 SMILES와 조건, 근거 문구를 함께 돌려주고, 생성된 전구체는 구조 검증을 통과해야 화면에 나온다.
2. **Lucy 보조(M4 이후)**: "이 분자 어떻게 만들어?"에 Lucy가 후보 disconnection을 말하면, 규칙 엔진이 같은 변환을 적용해 보고 성공한 것만 카드로 보여 준다. 규칙에 없는 제안은 "규칙 밖 제안, 검증되지 않음"으로 따로 표시한다.
3. **표시**: 모든 경로에 "규칙 기반 제안이며 문헌 검색이 아님"을 붙인다. 수율·실험 조건은 추정하지 않는다.
