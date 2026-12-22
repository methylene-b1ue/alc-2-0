# 구조와 메커니즘 모델

에디터, arrow-pushing, 검증이 공유하는 핵심 모델. 2026-12-22에 프로토타입으로 아래 "기준 사례"를 확인했다.

## 1. 전자 장부

구조의 모든 valence electron은 다음 두 종류의 자리(site) 중 하나에 있다.

- `n(a)`: 원자 a의 nonbonding electron
- `b(a,b)`: 원자 a와 b 사이의 bonding electron. bond order × 2

**화살표 하나는 "전자 n개를 자리에서 자리로 옮기기"이다.** 양쪽 갈고리는 2개, fishhook은 1개다. 한 step의 화살표는 모두 동시에 적용한다.

formal charge와 radical은 저장하지 않고 장부에서 계산한다.

    formal charge = valence electron 수 - n(a) - Σ b(a,·) / 2
    radical       = n(a)가 홀수

전자는 옮겨질 뿐이므로 총 전자 수와 총 전하는 자동으로 보존된다. 생성물은 사용자가 다시 그리지 않아도 장부에서 나온다.

## 2. 저장 형식

    Document  { id, schemaVersion, title, tags, updatedAt, scenes[] }
    Scene     { id, kind: "molecule" | "mechanism", initial: Structure, steps: Step[] }
    Structure { atoms: { id, element, isotope?, n, x, y, implicitH }[],
                bonds: { a, b, order, stereo? }[] }
    Step      { id, arrows: Arrow[], conditions?, layout?, stereoNote?, note? }
    Arrow     { id, from: Site, to: Site, electrons: 1 | 2, curve }

- step의 결과 구조는 저장하지 않는다. `initial`과 `steps`로 계산한다. 진실은 한 곳에만 있다.
- 원자 id는 메커니즘 전체에서 유지된다. 따라서 atom mapping이 공짜로 생기고, 한 원자를 누르면 모든 step에서 강조할 수 있다.
- `layout`은 사용자가 생성물의 원자를 옮겼을 때 그 좌표만 담는다.

## 3. 이어서 편집하기

앞 step을 고치면 뒤 step을 순서대로 다시 계산한다. 자리가 사라져 적용할 수 없는 화살표는 지우지 않고 "끊김"으로 표시하며, 사용자가 다시 연결하거나 지운다. 사용자의 작업을 조용히 없애지 않는다.

## 4. 화살표 입력에서 반드시 처리할 것

- **어느 원자가 새 결합을 만드는가**: π bond에서 새 원자로 화살표를 그으면 두 탄소 중 어느 쪽이 결합하는지 모호하다. 화살표가 시작점에서 더 가까이 지나간 원자를 고르고, 새 결합을 점선으로 미리 보여 주며 탭 한 번으로 반대쪽으로 바꾼다. Markovnikov 학습의 핵심이므로 숨기지 않는다.
- **implicit H**: 화살표가 H나 C-H bond를 가리키면 그 H를 explicit으로 바꾼다.
- **stereochemistry**: 전자 장부는 입체를 모른다. SN2의 inversion처럼 규칙이 분명한 것은 제안하고, 확정할 수 없으면 undefined로 남긴 뒤 알린다. 임의로 정하지 않는다.
- **resonance**: 같은 엔진을 쓴다. σ 골격과 원자 위치를 바꾸는 화살표는 거부한다.

## 5. 검증 단계

| 등급 | 내용 | 표시 | 근거 |
|---|---|---|---|
| 오류 | 2주기 octet 초과, 음수 전자, bond에 남은 홀수 전자, H의 결합 2개 | 빨강 | 전자 장부 |
| 경고 | pKa상 불리한 proton transfer, sp2 탄소의 SN2, 3차 탄소의 SN2, 강염기 조건의 강산 생성물 | 주황 | 규칙, 출처 명시 |
| 참고 | incomplete octet(carbocation, BR3), radical, 불안정하지만 가능한 중간체 | 회색 | 전자 장부 |

- 검증은 **막지 않는다.** 그리는 도중의 상태는 원래 불완전하기 때문이다. 대상 원자에 표시하고, 누르면 이유를 설명한다.
- 3주기 이상(P, S, Cl 등)은 octet 대신 원소별 허용 valence 표를 쓴다.
- 구조 편집마다 동기적으로 실행한다. 목표는 원자 100개에서 16ms 이내이다.
- Lucy의 의견은 별도 영역에 "AI 의견"으로 표시하고 위 등급과 섞지 않는다.

## 6. 기준 사례 (golden cases)

M2에서 자동 테스트로 옮긴다. 아래 결과는 프로토타입에서 확인했다.

| 사례 | 화살표 | 기대 결과 |
|---|---|---|
| SN2: HO⁻ + CH3Br | n(O)→b(O,C), b(C,Br)→n(Br) | CH3OH + Br⁻ |
| SN2에서 두 번째 화살표 누락 | n(O)→b(O,C) | 오류: C에 전자 10개 |
| HO⁻ + CH2O | n(O)→b(O,C), b(C,O)→n(O) | alkoxide, 전하는 carbonyl O에 -1 |
| E2: HO⁻ + CH3CH2Br | n(O)→b(O,H), b(C,H)→b(C,C), b(C,Br)→n(Br) | ethene + H2O + Br⁻ |
| HBr + propene, C1에 H | b(C1,C2)→b(C1,H), b(H,Br)→n(Br) | 2차 carbocation(C2 +1) + Br⁻ |
| HBr + propene, C2에 H | b(C1,C2)→b(C2,H), b(H,Br)→n(Br) | 1차 carbocation(C1 +1) + Br⁻ |
| Br2 homolysis | b→n(A) 1개, b→n(B) 1개 | Br• 두 개 |
| fishhook 하나만 | b→n(A) 1개 | 오류: bond에 홀수 전자 |
