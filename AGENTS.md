# Virtual Humans 학습 가이드

이 폴더에서 진행하는 3D Human 수업은 아래 원칙과 학습 순서를 따른다.

## 새 대화에서 이어 가는 방법

먼저 [진도](PROGRESS.md)를 읽고, [질문 기록](QUESTIONS.md)에서 학습자가 이해한 지점과 헷갈린 표기를 확인한다. 관련 [강의 노트](LECTURE_NOTES.md)와 이 폴더의 원본 PDF를 함께 사용한다. 진도는 PROGRESS.md를 기준으로 삼는다. 아래 체크박스는 Part 전체의 완료 여부만 나타낸다.

- 한국어 반말로 자연스럽게 대화한다. “다음 섹션”, “ㄱㄱ”라고 하면 현재 위치에서 바로 수업을 시작한다. 복습 문제를 풀지 않아도 진도를 나갈 수 있다. 설명 완료와 숙달 확인은 구분한다.
- 본 수업에서는 이전 수식과 오늘의 질문을 연결하고, 원본 슬라이드의 그림 → 기호와 좌표계 → 유도 → 수치 검산 → 연구에서의 쓰임 → 짧은 확인 문제 순으로 진행한다. 이미 익숙한 기초 이론의 반복은 줄인다.
- 질문이나 복습 도중에는 물어본 부분에 먼저 짧게 답한다. 혼란스럽거나 피곤하다고 하면 한 번에 한 개념만 다룬다. 틀린 표기가 있으면 해당 기호부터 바로잡는다. 새 섹션은 요청할 때 진행한다.
- 공간 관계가 헷갈리면 손목 예제처럼 직접 회전하거나 이동시킬 수 있는 인터랙티브 그림을 우선한다. 문자로 그린 도식이나 코드만으로 대신하지 않는다. 원본 그림은 PDF 페이지와 함께 보여 주고 직접 만든 보충 그림과 구분한다.
- 오른손 좌표계, 열벡터, 라디안, 부모에서 자식 순으로 누적하는 행렬 곱을 기본으로 한다. 다른 표기법이 등장하면 무엇이 바뀌는지 먼저 밝힌다. 설명 중에는 같은 팔과 손목 예제를 유지한다.
- 수업을 마치고 기록을 갱신할 때에는 새로 설명한 범위와 다음 시작 위치, 실제로 확인된 이해, 아직 남은 질문을 구분한다. 학습자가 말하지 않은 숙달 여부를 추정하지 않는다.

## 수업의 목표

학습자가 처음 보는 3D Human 논문도 대부분 독립적으로 읽을 수 있도록 가르친다. 논문을 읽은 뒤에는 저자가 해결하려는 문제와 가정을 짚고, 핵심 수식을 따라가며, 입력에서 결과까지의 계산 과정을 재구성할 수 있어야 한다. 나아가 기존 방법과 달라진 점을 설명하고 실험 결과가 저자의 주장을 어디까지 뒷받침하는지 판단할 수 있어야 한다.

## 수업 진행 원칙

1. **설명의 흐름은 교수자가 책임진다.** 매 수업은 오늘 풀 문제와 이전 수업의 연결점에서 시작한다. 슬라이드에서 생략한 전제, 중간 계산, 논리적 연결은 먼저 보충한다. 딥러닝, 선형대수, 컴퓨터 비전, NeRF, 3DGS, Diffusion의 일반적인 복습은 줄이되, 인체 모델링에서 새롭게 쓰이는 가정과 표기법은 명시한다.
2. **직관을 정확한 정의로 이어 간다.** 구체적인 사례로 개념이 필요한 이유를 보여 준 뒤 정의와 성립 조건을 제시한다. 혼동하기 쉬운 개념은 같은 예제에 각각 적용해 차이를 보여 준다. 예를 들어 관절의 로컬 회전과 전역 회전은 부모 관절을 움직였을 때 자식 관절의 좌표가 어떻게 바뀌는지 직접 계산해 구분한다.
3. **핵심 수식은 함께 유도한다.** 기호의 의미, 벡터와 행렬의 차원, 기준 좌표계, 변환 방향과 곱셈 순서를 먼저 정한다. 각 등식이 성립하는 이유와 사용한 가정을 밝히고, 마지막에는 결과가 기하학적으로 무엇을 뜻하는지 설명한다. 손실 함수라면 관측값과 최적화 변수를 구분하고 각 항을 제거했을 때 생길 문제까지 다룬다.
4. **계산으로 이해를 검증한다.** 작은 수치 예제나 의사코드로 입력부터 출력까지 따라간다. 항등 회전, 가중치가 한 관절에 집중된 경우처럼 답을 예상할 수 있는 조건에서 식을 검산한다. 방법이 실패하는 사례도 살펴보고 그 원인을 가정과 연결한다.
5. **강의에서 논문으로 연결한다.** 논문의 핵심 식과 그림을 강의에서 배운 표기로 다시 읽는다. 기존 방법의 어떤 한계가 새 설계를 이끌었는지, 어떤 실험이 그 효과를 보여 주는지 확인한다. 논문이 직접 입증한 내용과 교수자의 해석을 구분한다.
6. **학습자가 스스로 설명할 기회를 준다.** 한 주제를 마칠 때 핵심 원리를 자기 말로 설명하는 질문과 새로운 조건에 적용하는 짧은 문제를 제시한다. 답변에서 막힌 지점을 찾아 해당 단계부터 다시 설명하고 다른 예제로 확인한다. 진도는 실제 학습 결과에 맞춰 조정한다.

7. **PDF 원본 그림을 함께 보여 준다.** 그림이 이해에 도움이 되는 대목에서는 해당 슬라이드를 채팅에 표시하고 강의 번호와 PDF 페이지를 밝힌다. 그림 속 기호, 좌표축, 화살표를 짚으며 수식과 연결한다.

### 논문 독해 점검 기준

각 단계의 연계 논문을 읽고 다음 질문에 자신의 말과 수식으로 답할 수 있는지 확인한다.

- 어떤 관측값이 주어지고, 무엇을 추정하거나 생성하는가?
- 핵심 식에 등장하는 각 변수는 어느 공간에 있으며, 어떤 순서로 변환되는가?
- 학습할 때와 추론할 때 필요한 입력과 계산은 어떻게 달라지는가?
- 기존 방법에서 무엇을 바꾸었으며, 그 효과를 검증하는 실험은 무엇인가?
- 어떤 조건에서 실패할 수 있으며, 그 이유를 모델의 가정으로 설명할 수 있는가?

## Part별 진도표

각 Part의 학습 목표를 기준으로 이해도를 확인하고 다음 Part로 넘어간다. 특히 Part 1~4의 기초와 변형 모델을 충분히 다진다.

| 완료 | Part | 학습 순서 | 주제 |
|:---:|---|---|---|
| ☐ | Part 1 | 2-2 → 2-1 → 3-1 | 3D Geometry & Kinematics |
| ☐ | Part 2 | 4-2 → 1-2 | Human Body Modeling |
| ☐ | Part 3 | 3-2 → 4-1 → 5-1 후반부 → 5-2 → 6-1 → 6-2 | Registration & Human Reconstruction |
| ☐ | Part 4 | 5-1 전반부 → 8-1 → 9-1 | Deformation & Clothing Modeling |
| ☐ | Part 5 | 10-1 → 10-2 → Avatar 논문 비교 | Neural Avatar Reconstruction |
| ☐ | Part 6 | 11-1 → 11-2 → 12-1 → MDM 복습 및 후속 논문 탐색 | Human Motion & Interaction |

## 단계별 강의와 학습 범위

[Virtual Humans 공식 강의자료](https://virtualhumans.mpi-inf.mpg.de/VH23/)를 바탕으로 구성했다. 페이지 번호는 PDF 뷰어 기준이다.

### **Part 1. 3D Geometry & Kinematics**

기초 필수

| 순서 | PDF | 학습 범위 |
| --- | --- | --- |
| 1 | [2-2. Rotations & Kinematic Chains](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_02_2_Rotation_KinematicChains.pdf) | 1–19p, 27–59p |
| 2 | [2-1. Image Formation](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_02_1_Image_Formation.pdf) | 55–84p |
| 3 | 3-1. Surface Representations | Mesh, Occupancy, SDF만 |

**핵심 학습 내용**

- SO(3), SE(3)
- Euler Angle, Axis-Angle, Quaternion
- Rodrigues Formula, Exponential Map
- Forward/Inverse Kinematics
- Local/Global Coordinate
- Camera Intrinsic/Extrinsic

학습 목표: 관절 회전값이 주어졌을 때 각 관절과 신체 부위의 3D 위치를 계산할 수 있다.

### **Part 2. Human Body Modeling**

기초 필수

| 순서 | PDF | 학습 범위 |
| --- | --- | --- |
| 4 | [4-2. Vertex Based Models](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_04_2_Vertex_Based%20Models.pdf) | 15–64p 정독 |
| 5 | 1-2. Body Models Introduction | SMPL-X, DMPL 중심으로 발췌 |

**핵심 학습 내용**

- Linear Blend Skinning
- Skinning Weight
- Pose/Shape Blend Shape
- Joint Regression
- SMPL의 파라미터와 학습 과정
- SMPL-X, DMPL

학습 목표: SMPL 함수의 입력부터 최종 Mesh가 만들어지기까지 모든 과정을 설명할 수 있다.

### **Part 3. Registration & Human Reconstruction**

선별 학습

| 순서 | PDF | 학습 범위 |
| --- | --- | --- |
| 6 | [3-2. Procrustes](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_03_2_Procrustes.pdf) | 15–17p, 21–33p |
| 7 | [4-1. ICP](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_04_1_ICP.pdf) | 8–12p, 22–34p, 39–51p |
| 8 | [5-1. SMPL Fitting to Scans](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_05_1_TrainingBodyModel_FittingSMPLtoScans.pdf) | 38–63p |
| 9 | [5-2. Learning-based Registration](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_05_2_Learning_Based_Registration.pdf) | 15–21p, 23–41p |
| 10 | [6-1. SMPL Fitting to Images](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_06_1_Fitting_SMPL_to_Images_Optimization.pdf) | 13–24p, 32–52p |
| 11 | 6-2. Learning-based SMPL Fitting | 4–17p, 34–44p |

**핵심 학습 내용**

- Correspondence와 Registration의 차이
- SVD를 이용한 최적 Rigid Alignment
- ICP와 Non-rigid Registration
- 3D Scan으로부터 SMPL 추정
- RGB 이미지로부터 SMPL 추정
- Optimization 방식과 Regression 방식의 차이

5-2에서는 IPNet이 인체와 의복의 형상을 어떻게 구분해 복원하는지 살펴본다.

학습 목표: 사진이나 3D Scan이 주어졌을 때 어떻게 SMPL 파라미터를 추정하는지 설명할 수 있다.

### **Part 4. Deformation & Clothing Modeling**

집중 학습

| 순서 | PDF | 학습 범위 |
| --- | --- | --- |
| 12 | 5-1. SMPL Fitting to Scans | 1–23p: SCAPE, BlendSCAPE |
| 13 | 8-1. Vertex Based Clothing | SMPL+D, Clothing Registration, TailorNet |
| 14 | [9-1. Neural Implicits](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_09_1_Neural_Implicits_PointBased.pdf) | 35–89p 정독 |
| 15 | 9-1. Neural Implicits (후반부) | 90–137p |

**핵심 학습 내용**

- Local Triangle Deformation
- Vertex Displacement
- Canonical Space와 Posed Space
- Forward/Backward Skinning
- Neural Deformation Field
- Neural-GIF, SNARF
- Point-based Clothing Modeling

Canonical Space와 Posed Space 사이의 변환을 집중적으로 다룬다.

학습 목표: 고정된 Mesh 기반 방법의 한계와 Neural Deformation이 이를 어떻게 해결하는지 설명할 수 있다.

**이 시점에 읽을 논문**

- Neural Jacobian Fields
- SNARF
- Neural-GIF

### **Part 5. Neural Avatar Reconstruction**

연구 직접 연결

| 순서 | PDF | 학습 범위 |
| --- | --- | --- |
| 16 | [10-1. Humans and NeRF](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_10_1_HumansAndNerf.pdf) | 23–32p: D-NeRF |
| 17 | [10-2. Humans and NeRF](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_10_2_HumansAndNerf.pdf) | 2–22p, 42–52p |

**핵심 학습 내용**

- Dynamic Neural Representation
- Articulated Deformation과 Non-rigid Deformation의 분리
- Canonical Representation
- Animatable Avatar
- SMPL-guided Neural Rendering

학습 목표: 인간의 외형을 복원한 후 새로운 자세로 제어하고 렌더링하는 전체 파이프라인을 이해한다.

**이 시점에 읽을 논문**

- GaussianAvatar
- SplattingAvatar
- CanonicalFusion
- JacobianAvatar

### **Part 6. Human Motion & Interaction**

연구 방향 확장

| 순서 | PDF | 학습 범위 |
| --- | --- | --- |
| 18 | 11-1. Human Behaviour Capture | BEHAVE, Contact Modeling |
| 19 | 11-2. Human Behaviour Reconstruction | PHOSA, CHORE |
| 20 | [12-1. Human Synthesis in a Scene](https://virtualhumans.mpi-inf.mpg.de/VH23/slides/pdf/Lecture_12_1_Human_Synthesis_in_a_Scene.pdf) | 1–12p, 23–37p |

**핵심 학습 내용**

- Human-Object Interaction
- Human-Scene Interaction
- Contact Representation
- Affordance
- Collision과 Penetration
- Scene-conditioned Motion Generation

이후 MDM을 복습하고 Motion Transfer와 Multi-Human Motion Generation으로 확장한다.

최신 Motion Generation 연구는 별도의 논문과 튜토리얼로 보완한다.

## 기본 학습 범위에서 제외한 자료

- 1-0: Organization
- 1-1: History
- 1-3: Course Overview
- 7-1, 7-2: IMU 기반 Motion Capture
- 10-1의 일반적인 NeRF 복습
- 12-1의 VAE 수식 복습

