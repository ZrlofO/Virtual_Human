# Part 1 · 회전 표현에서 순기구학까지

[다음 학습 위치](PROGRESS.md) · [질문과 복습](QUESTIONS.md) · [Lecture 2-2 PDF](Lecture_02_2_Rotation_KinematicChains.pdf)

Virtual Humans 2023/24의 Lecture 2-2를 바탕으로 수업에서 보충한 유도와 검산 예제를 정리했다. 그림은 해당 PDF의 원본 슬라이드다. 오른손 좌표계, 열벡터, 능동 회전을 기본으로 한다. 각도 예시는 도 단위이고 미분과 계산에서는 라디안을 쓴다.

## 1-1 · 회전 표현

### 01 · Rotation Matrix와 SO(3) · 1~12쪽

![10쪽. 한 좌표계의 축을 다른 좌표계에서 표현한 행렬](assets/slides/Lecture_02_2_p10.png)

$Re_i$는 R의 i번째 열이다. 세 열을 차례로 보면 회전된 기저가 어느 방향인지 알 수 있다. 거리 보존으로부터 모든 v에 대해 $v^T(R^TR-I)v=0$을 얻는다. 괄호 안이 대칭행렬이므로 $R^TR=I$다. 반사를 제외하려면 $\det R=1$도 필요하다.

$$
SO(3)=\{R\in\mathbb R^{3\times3}\mid R^TR=I,\ \det R=1\}.
$$

첫 열은 단위구 위에서 2자유도, 둘째 열은 첫 열에 수직인 단위원 위에서 1자유도다. 셋째 열은 외적으로 정해진다. 역회전은 $R^T$다. 물체를 능동적으로 R만큼 돌리면 $Rp$, 축을 같은 방향으로 돌린 뒤 고정된 벡터를 새 축으로 읽으면 $R^Tp$다. [11쪽 그림](assets/slides/Lecture_02_2_p11.png)에서 무엇이 고정됐는지 확인한다.

### 02 · Euler Angles와 Gimbal Lock · 13~19쪽

14쪽의 기본 행렬은 17쪽과 사인 부호가 반대다. 수업에서는 17쪽을 따른다. 움직이는 축 기준 XYZ는 $R_xR_yR_z$, 고정축 기준 XYZ는 $R_zR_yR_x$다. 현재 방향 Q에서 로컬 회전 A의 월드 작용은 $QAQ^T$이므로 현재 방향에 적용하면 $QAQ^TQ=QA$가 된다.

Intrinsic XYZ에서 앞선 회전이 다음 축을 바꾼다. 월드 각속도는 각 축의 순간 회전 기여를 더해 구한다.

$$
\omega_s=J_\omega\dot\theta,\quad
J_\omega=[e_x\;\;R_xe_y\;\;R_xR_ye_z],\quad
\det J_\omega=\cos\theta_y.
$$

$\theta_y=\pi/2$에서 첫째와 셋째 축이 일치한다. 이때 행렬은 나머지 두 각의 합에만 의존한다. (30°,90°,20°)와 (10°,90°,40°)가 같은 이유다. [19쪽](assets/slides/Lecture_02_2_p19.png)의 오른쪽 그림에서 겹친 축을 찾는다. SO(3)는 여전히 3차원이며 이 자세에서 Euler 속도 매핑의 랭크가 2가 된다.

### 03 · Axis-Angle과 Rodrigues 공식 · 33, 35~41쪽

단위축 u와 각도 $\theta$를 $\phi=\theta u$로 묶는다. 예를 들어 (0.3,0.4,0)은 (0.6,0.8,0)축으로 0.5 rad 회전이다. $K=[u]_\times$는 $Kp=u\times p$인 반대칭행렬이다.

![40쪽. 회전축에 수직인 평면의 원운동](assets/slides/Lecture_02_2_p40.png)

축에 평행한 $uu^Tp$는 유지하고 수직 성분은 평면에서 회전시킨다. 삼중곱으로 $K^2=uu^T-I$, $K^3=-K$다. 지수 급수의 홀수 항과 짝수 항을 각각 모아도 같은 결과가 나온다.

$$
R=\exp([\phi]_\times)=I+\sin\theta K+(1-\cos\theta)K^2.
$$

[41쪽](assets/slides/Lecture_02_2_p41.png)의 exp는 행렬 지수다. 영벡터일 때는 I를 반환한다. 검산으로 Z축 90°는 X축을 Y축으로 보내고, (1,1,1) 방향으로 120° 회전하면 X → Y → Z → X가 된다.

### 04 · Lie Group과 최적화 · 34~41쪽 심화

$R^TR=I$를 미분하면 $R^T\dot R$가 반대칭이다. 항등원에서의 접공간이 $\mathfrak{so}(3)$이며, Hat은 벡터를 반대칭행렬로, Vee는 반대로 옮긴다. 일정한 공간 각속도라면 $\dot R=[\omega_s]_\times R$의 해는 $R(t)=\exp(t[\omega_s]_\times)R(0)$이다.

- 월드 변화량을 왼쪽에 곱하면 $R'=\exp([\delta\phi_s]_\times)R$이고, 점 $Rp$의 영 변화량에서의 Jacobian은 $-[Rp]_\times$다.
- 로컬 변화량은 오른쪽에 곱한다. $R'=R\exp([\delta\phi_b]_\times)$이며 Jacobian은 $-R[p]_\times$다.
- 작은 회전의 합성은 BCH 근사로 $a+b+\tfrac12 a\times b$까지 쓸 수 있다. 순서를 바꾸면 외적의 부호가 바뀐다.

상대 회전 $D=R_1^TR_2$의 최소 각도는 $\theta=\arccos((\mathrm{tr}(D)-1)/2)$다. 고윳값이 $1,e^{i\theta},e^{-i\theta}$인 점을 이용한다. $0<\theta<\pi$에서 $\log D=\theta(D-D^T)/(2\sin\theta)$다. 0 근처는 급수 근사, π 근처는 축 복원과 부호 처리가 필요하다.

### 05 · Quaternion과 SLERP · 27~32쪽

단위 Quaternion은 스칼라를 앞에 놓고 $q=(w,v)=(\cos(\theta/2),u\sin(\theta/2))$로 쓴다. 곱은 Hamilton Product다.

$$
(w,v)(s,a)=(ws-v^Ta,\;wa+sv+v\times a).
$$

점의 회전은 $q(0,p)\bar q$의 벡터부다. 전개하면 $(w^2-v^Tv)p+2v(v^Tp)+2w(v\times p)$가 된다. 삼각함수 배각식 때문에 반각을 사용한다. $q$와 $-q$는 같은 회전이므로 최소 각도는 $2\arccos(|q_0^Tq_1|)$다.

[31쪽 SLERP 그림](assets/slides/Lecture_02_2_p31.png)처럼 내적이 음수라면 한쪽 부호를 바꾼 뒤 $q(t)=q_0(q_0^{-1}q_1)^t$로 보간한다. 강체가 회전하면 Gaussian의 중심은 $R\mu+t$, 공분산은 $R\Sigma R^T$가 된다. 등방적인 공분산만으로 회전 방향을 알아낼 수 없다.

### 06 · 6D Rotation과 딥러닝 · 논문 보충

[Zhou 외, CVPR 2019](https://arxiv.org/pdf/1812.07035)의 핵심 질문은 SO(3) 전체에서 정답 표현을 연속적으로 선택할 수 있는가이다. 단위 Quaternion에서 회전으로 가는 함수는 매끄럽지만 역방향의 전역 연속 부호 선택은 불가능하다. 6D는 R의 첫 두 열을 저장한다.

$$
b_1=N(a_1),\quad b_2=N(a_2-(b_1^Ta_2)b_1),\quad
b_3=b_1\times b_2,\quad R=[b_1\ b_2\ b_3].
$$

$N(x)=x/\|x\|$다. 두 벡터가 평행하거나 영벡터면 복원할 수 없다. 거의 평행하면 정규화의 미분이 불안정해진다. 구현이 행과 열 중 무엇을 쌓는지도 확인한다. 24개 관절의 6D 출력은 (B,24,6)에서 (B,24,3,3)으로 바뀐다. 관절 하나의 회전 자유도는 여전히 3이다.

## 1-2 · Kinematics

### 01 · SE(3)와 Twist · 42~44쪽

동차좌표에서 점은 마지막 성분 1, 방향벡터는 0이다. 그래서 점에만 이동이 더해진다.

$$
T=\begin{bmatrix}R&t\\0&1\end{bmatrix},\qquad
T^{-1}=\begin{bmatrix}R^T&-R^Tt\\0&1\end{bmatrix}.
$$

$T_2T_1$의 이동은 $R_2t_1+t_2$다. 처음 이동한 위치도 두 번째 회전의 영향을 받는다.

![42쪽. 이동 성분을 먼저 쓰는 Twist](assets/slides/Lecture_02_2_p42.png)

공간 Twist는 $\hat\xi_s=\dot T T^{-1}$이며 순서는 $(v,\omega)$다. $v=\dot t-\omega\times t$이므로 프레임 원점의 속도와 다를 수 있다. 점의 속도는 $\dot p=\omega\times p+v$다.

단위축 $\omega$가 점 c를 지나는 순수 회전에서는 $v=-\omega\times c$다. 따라서 축 위의 점은 속도가 0이다. 유한한 회전은 $p'=R(p-c)+c=Rp+(I-R)c$이고, 이때의 이동항은 $(I-R)c$다. [43쪽](assets/slides/Lecture_02_2_p43.png)에서 일반 강체 운동의 닫힌 식을 볼 수 있다.

### 02 · 로컬과 월드, Forward Kinematics · 45~49쪽과 59쪽 일부

![48쪽. 어깨와 팔꿈치 회전이 누적된 팔](assets/slides/Lecture_02_2_p48.png)

$T_{AB}$는 B → A 변환이다. 자식의 로컬 변환 $L_i$를 부모의 글로벌 변환에 오른쪽으로 곱한다. 부모를 p로 쓰면

$$
G_i=G_pL_i,\quad R_i^g=R_p^gR_i^l,\quad
t_i^g=t_p^g+R_p^gd_i.
$$

$d_i$는 부모 프레임에서 표현한 고정 오프셋이다. 기준 자세 축이 정렬된 SMPL 예제에서는 $J_i-J_p$다. 역방향은 $L_i=G_p^{-1}G_i$다. 자신의 회전은 자기 원점에 영향을 주지 않아 말단 관절의 회전은 관절 위치만으로 결정하기 어렵다.

**계산 예제** · 모든 z 성분은 0이다. 어깨 S=(1,1), 팔꿈치 E=(3,1), 손목 H=(4,1)에서 시작한다. 뼈 길이는 2와 1이다. 어깨 +90°, 팔꿈치 −90°, 손목 0°를 로컬 Z축 기준으로 적용한다.

| 관절 | 누적 회전 | 최종 위치 |
|---|---|---|
| S | +90° | (1,1) |
| E | 0° | (1,1) + (0,2) = (1,3) |
| H | 0° | (1,3) + (1,0) = (2,3) |

$G_i(\theta)$는 관절 로컬 점을 현재 월드로 보낸다. 기준 자세의 월드 정점에 적용할 스키닝 행렬은 $G_i(\theta)G_i(0)^{-1}$이다. 모든 회전이 0이면 이 행렬이 I인지 확인한다.

### 03 · Product of Exponentials · 49~50쪽

![50쪽. 관절 운동과 좌표계 변환의 구분](assets/slides/Lecture_02_2_p50.png)

기준 자세의 월드 관절축에 대해 $A_i=\exp(\theta_i\hat\xi_i)$라 두면

$$
G_H(\theta)=A_1A_2G_H(0).
$$

$A_i$는 기준 축 주위의 운동이고 $L_i$는 자식에서 부모로의 좌표 변환이다. 0°에서 $A_i=I$지만 $L_i$에는 보통 뼈의 오프셋이 남는다. 어깨를 먼저 돌리면 이동한 팔꿈치의 운동은 $A_1A_2A_1^{-1}$이다. 여기에 어깨 운동을 합성하면 다시 $A_1A_2$가 된다.

같은 팔 예제의 두 기준 Twist는 $(1,-1,0,0,0,1)$과 $(1,-3,0,0,0,1)$이다. 각도 적용 후 이동항은 각각 (2,0), (2,4)다. 합성 회전은 I이고 합성 이동은 $R_z(90^\circ)(2,4)^T+(2,0)^T=(-2,2)^T$다. 기준 손목 (4,1)을 옮기면 (2,3)으로 FK 결과와 같다.

**다음 수업과 연결** · 현재 손목 동차좌표를 $\bar p=A_1A_2\bar p_0$라고 하면 각도 미분은 $\hat\xi_1\bar p$와 $(A_1\hat\xi_2A_1^{-1})\bar p$다. 각 결과의 위 세 성분을 열로 모으면 손목의 위치 Jacobian이다. [51쪽](assets/slides/Lecture_02_2_p51.png)부터 이 행렬로 목표 위치에 다가가는 문제를 푼다.
