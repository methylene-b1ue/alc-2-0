# 제품 요구사항

사용자가 제공한 `프로젝트_문서`를 정리한 것. 요구사항의 기준 문서이며, 사용자의 결정 없이 바꾸지 않는다.

## 개요

- **목표**: 웹앱 "Alc. - AI powered organic chemistry workbench" 개발
- **배경**: 개발자 본인의 유기화학 학습, 이후 학부연구생이나 대학원생으로서의 연구에 쓸 도구
- **사용자**: 개발자 본인 (1인 개발, 유기화학 학습자)
- **환경**: iPad와 iPhone의 Chrome이 기준. 추후 컴퓨터에서도 잘 호환되도록 업데이트
- **예산**: Claude Pro 구독과 Anthropic API 결제를 각각 보유
- **언어**: 기본은 한국어, 화학 도메인 용어는 영어

## 필수 기능

| ID | 요구사항 | 마일스톤 |
|---|---|---|
| R1 | 분자 작도와 편집, arrow-pushing을 포함한 메커니즘으로 이어서 편집 | M1, M2 |
| R2 | 분자 라이브러리 | M3 |
| R3 | 작업 저장 및 보관 | M1, M3 |
| R4 | 실시간 화학적 타당성 검증 | M1, M2 |
| R5 | AI "Lucy"와의 상호작용 (Anthropic API) | M4 |
| R6 | LCAO를 사용한 MO 계산 | M6 |
| R7a | 3D viewer, conformation | M5 |
| R7b | 작용기 표시, acidity | M5 |
| R7c | HOMO, LUMO visualization, electrostatic potential map | M6 |
| R7d | 2D 전하 밀도 표시 (electron-rich, electron-deficient) | M6 |
| R8 | IR, NMR | M7 |

## 작업 방식

- UX와 maintainability가 최우선이다.
- 루트의 노트(`HANDOFF.md`)로 세션끼리 인수인계한다.
- 채팅 보고는 간결하게 한다.
- `CLAUDE.md`는 규칙과 목차만 담고 짧게 유지한다.
