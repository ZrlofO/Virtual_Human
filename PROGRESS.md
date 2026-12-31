# Virtual Humans 학습 진도

**다음 수업은 Part 1-2 · Lecture 04 · Inverse Kinematics & Articulated Jacobian**이다. [Lecture 2-2 원본 PDF](Lecture_02_2_Rotation_KinematicChains.pdf#page=51) 51쪽에서 시작한다. 50쪽까지 PoE 설명을 마쳤고 51쪽은 예고 그림만 보았다.

## 새 PC에서 바로 이어가기

이 폴더를 프로젝트로 열고 다음처럼 요청하면 된다.

> AGENTS.md와 PROGRESS.md, QUESTIONS.md를 읽고 LECTURE_NOTES.md의 팔 예제를 이어서 수업해 줘. 2-2의 51쪽 그림부터 시작하자. 다음 섹션 ㄱㄱ

- [수업 원칙과 6개 Part 커리큘럼](AGENTS.md)
- [강의별 개념과 유도, 수치 예제](LECTURE_NOTES.md)
- [질문과 복습 포인트](QUESTIONS.md)
- [직접 조작하는 손목 좌표계](assets/wrist-frame.html) · 파일을 브라우저에서 열면 된다.

## 설명한 범위

| 구간 | 자료 | 현재 상태 |
|---|---|---|
| 1-1 강의 01~02 | 2-2, 1~19쪽 | 회전행렬, SO(3), Euler, Gimbal Lock과 각속도 Jacobian 설명 |
| 1-1 강의 03~04 | 33~41쪽 | Axis-Angle, Rodrigues, Lie Group과 최적화 설명 |
| 1-1 강의 05~06 | 27~32쪽과 Zhou 외 논문 | Quaternion, SLERP, 6D 설명 |
| 1-2 강의 01 | 42~44쪽 | SE(3), 동차좌표, Twist 설명 |
| 1-2 강의 02 | 45~49쪽, 59쪽 일부 | Local/Global, FK, 관절과 스키닝 변환 구분 |
| 1-2 강의 03 | 49~50쪽 | PoE로 같은 손목 위치 계산, 미분 맛보기 |
| 1-2 강의 04 | 51~58쪽 | **다음 수업** |
| 1-2 강의 05 | 59쪽 | SMPL 로컬 회전 구조 정리 예정 |

20~26쪽은 계획대로 생략했다. 손목 좌표계와 행렬 합성은 학습자가 이해했다고 직접 표현했다. 다른 단원의 점검 문제는 대부분 풀이를 확인하지 않았다. Part 1 전체는 진행 중이다.

## 다음 수업의 출발점

![Lecture 2-2, 51쪽. 현재 손 위치와 목표 위치](assets/slides/Lecture_02_2_p51.png)

1. 그림에서 손의 현재 위치와 목표를 짚는다. “지금까지는 각도를 넣어 손목 위치를 얻었지. 이번에는 손을 목표점으로 옮기려면 각도를 얼마나 바꿔야 할까?”로 시작한다.
2. [52쪽](assets/slides/Lecture_02_2_p52.png)에서 관측값, 미지수와 잔차의 부호를 정한다. FK가 비선형인 이유를 보이고 작은 변화에 대해 선형화한다.
3. [54쪽](assets/slides/Lecture_02_2_p54.png)의 두 변위 화살표를 각 관절만 움직였을 때의 변화로 설명한다. 6차원 Twist Jacobian과 3차원 위치 Jacobian의 차원을 구분한다. [58쪽](assets/slides/Lecture_02_2_p58.png)에서 루트와 관절별 열을 연결한다.
4. 기존 팔 예제에서 시작한다. 어깨 (1,1), 현재 팔꿈치 (1,3), 손목 (2,3), 로컬 각도 (+90°, −90°). 두 회전축은 +Z다. 손목 XY 위치 Jacobian의 열은 각각 (−2,1), (0,1)이다. 작은 목표 변위 (−0.1,0)에 대한 1차 해는 (+0.05,−0.05) rad이다. 실제 FK로 대입해서 근사 오차를 확인한다.
5. 팔을 완전히 편 자세의 특이점, 도달 불가능한 목표, 여러 해가 가능한 경우를 비교한다. 이후 59쪽을 정리하고 Part 1-3 Camera Geometry, 1-4 Surface Representations로 이어 간다.

이 문서와 노트는 다른 환경에서 수업을 재개하기 위한 요약이다. 채팅 원문 전체나 자동 동기화 기록은 포함하지 않는다.
