---
title: "Isaac Sim 로봇팔 Pick and Place 실습: 내가 만든 grasp로 상자 옮기기"
section: physical-ai
sub: nvidia
ref: isaacsim-cumotion-pick-place
date: 2026-12-08 16:30:00 +0900
description: Isaac Sim의 UR10e 로봇팔로 잡는 법(grasp)을 직접 만들고, RT-DETR로 물체를 알아보고, cuMotion으로 길을 찾아 상자를 통에 옮겼어요. 좌표 행렬을 어디 기준으로 읽는지, 터미널마다 무엇이 도는지처럼 헷갈리기 쉬운 곳을 짚었어요.
spacious: true
---

<style>
.content table { width: 100%; border-collapse: collapse; margin: 14px 0 24px; font-size: 17px; line-height: 1.5; }
.content th, .content td { border-bottom: 1px solid #e6dde0; padding: 8px 10px; text-align: left; vertical-align: top; }
.content thead { background: #fbf1f4; }
.content figure { margin: 18px 0; text-align: center; }
.content figure img { max-width: 100%; height: auto; border: 1px solid #e6dde0; border-radius: 10px; }
.content figure svg { max-width: 100%; height: auto; }
.content figcaption { margin-top: 6px; font-size: 16px; color: #6b5a60; }
.content td, .content th { word-break: keep-all; overflow-wrap: normal; }
.content td code { white-space: nowrap; }
@media (max-width: 560px) { .content th, .content td { padding: 7px 5px; font-size: 16px; } }
</style>

<div class="wc"><p><b>로봇팔이 물건을 집으려면 무엇이 필요할까요?</b><br>
「저기 있는 상자를 집어서 통에 넣어」를 로봇에게 시키려면 네 가지 답이 있어야 해요. <b>어떻게</b> 잡을지, 그게 <b>무엇</b>인지, <b>어디</b> 있는지, 어떤 <b>길</b>로 갈지예요.<br>
NVIDIA <a href="https://docs.isaacsim.omniverse.nvidia.com/5.1.0/index.html">Isaac Sim</a> 시뮬레이터 안에서, 물체 검출 모델 <a href="https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_object_detection/isaac_ros_rtdetr/index.html">RT-DETR</a>과 GPU 경로 계획기 <a href="https://nvidia-isaac-ros.github.io/repositories_and_packages/isaac_ros_cumotion/index.html">cuMotion</a>, 로봇팔 관리 프로그램 <a href="https://moveit.picknik.ai/main/index.html">MoveIt</a>으로 이 네 가지를 하나씩 맞춰 봤어요. (2026년 12월 8일 기준)</p></div>

상자 하나를 집어 통에 넣기까지의 흐름을 따라가면서, 처음 할 때 헷갈리기 쉬운 곳을 짚어 볼게요.

<div class="keyline">어떻게 잡나(grasp) → 무엇인가(RT-DETR) → 어디 있나(TF) → 어떤 길로(cuMotion) → 집어서 옮기기</div>

실습 환경은 Isaac Sim 5.1, Isaac ROS 4.0 Docker 컨테이너, ROS 2 Jazzy(Ubuntu 24.04)예요. 로봇은 UR10e 팔과 Robotiq 2F-140 그리퍼이고, GPU는 노트북용 RTX 5070 Ti(12 GB)예요. GPU 메모리에 맞추느라 카메라로 3D 지도를 만드는 nvblox와 물체 자세를 추정하는 FoundationPose는 끄고, 물체 위치는 시뮬레이터가 알려 주는 정답 값을 썼어요.

## <span class="no">1</span> 장면과 기준점

<figure><img src="/assets/img/isaacsim-cumotion-pick-place/scene-labels.jpg" alt="Isaac Sim 장면. 회색 탁자 위에 UR10e 로봇팔, 세워진 Mac & Cheese 상자, 보라색 KLT 통, 수프 캔이 있고, 로봇 뿌리에 base_link, 그리퍼에 robotiq_base_link 이름표가 붙어 있음" width="1200" height="616"><figcaption>로봇 뿌리(base_link), 집을 상자, 놓을 통(KLT)</figcaption></figure>

할 일은 ② Mac & Cheese 상자를 집어서 ③ 보라색 KLT 통에 넣는 거예요. 여기서 가장 중요한 이름은 ① **base_link**, 로봇 뿌리예요. 이 글에 나오는 위치와 방향은 모두 「로봇 뿌리에서 봤을 때」 값이에요. 카메라에서 본 값도, 그리퍼에서 본 값도 아니에요.

## <span class="no">2</span> Grasp Editor로 잡는 법 만들기

로봇은 상자가 어디 있는지는 알 수 있어도, **어떻게 잡아야 하는지**는 몰라요. 위에서 잡을지, 몇 cm 위에서 손가락을 닫을지는 사람이 정해 줘야 해요. Isaac Sim의 **Grasp Editor**가 그 도구예요.

| 순서 | 하는 일 |
|---|---|
| 기준 정하기 | 그리퍼 기준점 `robotiq_base_link`, 물체 `mac_n_cheese_centered` |
| 손가락 범위 | `finger_joint` 열림 0.03, 닫힘 0.79 rad(약 45°) |
| 자세 맞추기 | 그리퍼를 상자 위에 놓고 높이를 조절 |
| 시험 | SIMULATE를 누르면 실제 물리로 손가락이 닫힘 |
| 저장 | 통과하면 EXPORT로 YAML 파일에 저장 |

`finger_joint` 값은 손가락 첫 마디가 0 위치에서 돌아간 각도예요. 판정 기준은 간단해요. **끝까지(0.79) 닫히면 놓친 것**이고, 그 전에 멈추면 손가락 사이에 상자가 끼어 있다는 뜻이에요.

높이를 조금씩 올려 가며 세 개를 만들었어요.

| | 그리퍼 높이(상자 기준) | 손가락이 멈춘 값 | 기울기 |
|---|---|---|---|
| grasp_0 | 0.199 m | 0.599 | 약 3° |
| grasp_1 | 0.218 m | 0.606 | 약 8° |
| grasp_2 | 0.233 m | 0.621 | 약 17° |

위쪽을 잡을수록 조금씩 비스듬히 저장됐어요. 손가락이 쥐는 순간 상자가 손 안에서 살짝 돌기 때문이에요. Grasp Editor는 사람이 처음 놓은 자세가 아니라, **쥐고 난 뒤 실제로 자리 잡은 자세**를 저장해요.

여기서 두 가지를 기억하면 뒤가 쉬워요.

- grasp는 **상자 기준**으로 저장돼요. 「상자에서 봤을 때 그리퍼가 여기 있으면 잡힌다」예요. 그래서 상자가 탁자 어디로 옮겨져도 다시 만들 필요가 없어요.
- 여러 개를 만드는 이유는 **후보**를 주기 위해서예요. 어떤 grasp는 팔이 안 닿거나 어딘가에 부딪힐 수 있어요. 후보가 여럿이면 그중 갈 수 있는 것을 고르면 돼요.

## <span class="no">3</span> RT-DETR로 물체 알아보기

RT-DETR은 사진 한 장에서 「무엇이, 어디에(네모 칸)」 있는지 찾는 검출 모델이에요. 장면 위쪽 카메라 영상을 넣었더니 Mac & Cheese 상자를 score 0.954로 찾았어요.

<figure><img src="/assets/img/isaacsim-cumotion-pick-place/camera-before.jpg" alt="탁자를 위에서 비스듬히 내려다본 카메라 영상. 아래쪽에 세워진 Mac & Cheese 상자와 빈 보라색 통, 위쪽에 수프 캔과 기어 부품, 오른쪽에 로봇팔이 보임" width="960" height="600"><figcaption>RT-DETR이 받는 장면 카메라 영상 (Isaac Sim 화면과는 다른 카메라)</figcaption></figure>

같은 모델로 사진 한 장을 처리하는 시간을 CPU와 GPU에서 재 봤어요.

| | 한 장 처리 | 1초에 최대 |
|---|---|---|
| CPU | 105.2 ms | 약 9.5장 |
| GPU (TensorRT) | 12.56 ms | 약 80장 |

GPU가 약 8배 빨라요. 30 fps 카메라는 33 ms마다 사진을 보내니까, CPU로는 따라갈 수 없고 GPU로는 넉넉해요.

그런데 실제 검출 속도는 9.9 Hz였어요. GPU로 1초에 80장도 할 수 있는데 10장뿐인 이유는, **카메라가 1초에 약 10장만 보내기 때문**이에요. 처리 속도는 가장 느린 부분이 정해요.

## <span class="no">4</span> 좌표 행렬은 「어디 기준으로 어디를」 보는가

로봇 뿌리에서 본 상자의 위치와 방향은 ROS 2 명령 한 줄로 볼 수 있어요.

```bash
ros2 run tf2_ros tf2_echo base_link mac_n_cheese_centered
```

앞 이름이 **기준**(로봇 뿌리), 뒤 이름이 **보는 대상**(상자)이에요. 결과는 4×4 행렬로 나와요.

```text
        회전(3×3)        위치
    [  1   0   0  |  -0.645 ]
    [  0   0  -1  |  -0.233 ]
    [  0   1   0  |  -0.027 ]
    [  0   0   0  |   1     ]
```

- **오른쪽 열 = 위치:** 로봇 뿌리에서 x로 -0.645 m, y로 -0.233 m 떨어진 곳에 상자가 있어요.
- **왼쪽 3×3 = 방향:** 상자의 축이 로봇 축에 비해 어떻게 돌아가 있는지예요. 이 행렬은 x축으로 90° 돈 모양이에요.

왜 90°일까요? **상자가 세워져 있어서**예요. 상자 모델 파일은 키(세로) 방향을 y축으로 잡아 만들어져 있어요. 그런데 Isaac Sim 세상은 z축이 위예요. 그래서 상자를 탁자에 세워 두려면 x축을 중심으로 90° 돌려야 해요. 행렬의 각 열은 「상자의 x, y, z축이 로봇 기준으로 어느 쪽을 향하나」를 뜻해요. 두 번째 열 (0, 0, 1)은 상자의 y축이 로봇의 위쪽(z)을 향한다는 뜻이에요.

### 잡을 자리 계산하기

이제 2절의 grasp와 이 행렬을 곱하면, 그리퍼가 가야 할 자리가 나와요.

```text
로봇→그리퍼  =  로봇→상자 (위 행렬, 상자가 움직이면 바뀜)  ×  상자→그리퍼 (grasp 파일, 고정)
```

| | 위치 (로봇 뿌리 기준) | 그리퍼가 보는 방향 |
|---|---|---|
| grasp_0 | (-0.647, -0.244, 0.172) | (0.01, 0.06, -1.00) |
| grasp_1 | (-0.644, -0.262, 0.189) | (0.00, 0.14, -0.99) |
| grasp_2 | (-0.643, -0.295, 0.197) | (-0.01, 0.29, -0.96) |

x, y는 상자와 거의 같고, z는 상자보다 약 0.2 m 높아요. 방향은 (0, 0, -1)에 가까워서 그리퍼가 **위에서 아래를 내려다봐요.** 상자가 세워져 생긴 90°와 grasp 쪽 회전이 서로 상쇄된 결과예요. 손으로 곱해 본 값과 실습 스크립트가 계산한 값이 같았어요.

## <span class="no">5</span> 터미널마다 무엇이 도나

실습에는 터미널 세 개를 써요. 역할을 「세상, 가게, 손님」으로 나누면 덜 헷갈려요.

| 터미널 | 역할 | 실행하는 것 |
|---|---|---|
| 1 (호스트) | 세상 | Isaac Sim 장면 (물리, 로봇 몸, 카메라) |
| 2 (컨테이너) | 가게: 켜 두는 것 | launch 하나. 그 안에 드라이버, MoveIt, cuMotion이 함께 들어 있음 |
| 3 (컨테이너) | 손님: 짧은 주문 | 팔 확인, 목표 자세로 이동, 집기 주문 |

터미널 2와 3은 **같은 컨테이너**에 셸을 두 개 연 거예요. 같은 컨테이너 안이고 ROS 도메인 번호도 같아서 서로 메시지를 주고받아요.

가게는 단계마다 커져요. 앞 단계를 안에 품고 있어서, **가게는 한 번에 하나만** 켜 둬야 해요. 앞 가게를 켠 채로 다음 가게를 또 켜면, 드라이버 두 벌이 팔 하나에 서로 다른 명령을 보내서 팔이 덜컥거려요.

```text
팔 드라이버          = 드라이버 + MoveIt
경로 계획            = 드라이버 + MoveIt + cuMotion
Pick and Place      = 드라이버 + MoveIt + cuMotion + 순서 관리자(오케스트레이터)
```

### 토픽과 액션

가게와 손님이 주고받는 방식은 두 가지예요.

| 방식 | 비유 | 예 |
|---|---|---|
| 토픽 | 단톡방 방송: 보내면 끝, 여럿이 들음 | 관절 각도, 좌표(TF), 카메라 영상 |
| 액션 | 1:1 주문: 목표 → 진행 상황 → 결과 | 경로 계획, 경로 실행, 집기 주문 |

액션은 주문받을 가게(액션 서버)가 꺼져 있으면, 손님 쪽 명령이 에러 없이 `Sending goal`에서 조용히 기다려요. 명령이 멈춘 것 같으면 가게가 켜져 있는지부터 봐요.

## <span class="no">6</span> cuMotion과 MoveIt은 무엇이 다른가

둘 다 「팔을 움직이는 것」 같지만 맡은 일이 달라요.

| 이름 | 하는 일 | 비유 |
|---|---|---|
| URDF | 로봇 설계도. 마디와 관절, 길이, 회전축 | 설계도 |
| cuMotion | GPU로 충돌 없는 경로를 계산 | 길 찾는 머리 |
| MoveIt | 장면을 관리하고, 계획 엔진을 끼워 쓰고, 경로 실행을 감독 | 매니저 |
| 컨트롤러 | 경로를 따라 관절을 실제로 돌림 | 손발 |

MoveIt은 계획 엔진을 바꿔 끼울 수 있어요. 기본 엔진은 CPU로 도는 OMPL인데, 이번에는 cuMotion을 끼웠어요. 목표 자세 하나를 보내면 cuMotion이 길을 찾고, MoveIt이 그 길을 컨트롤러에 넘겨 실행해요. 찾은 길은 32개 지점으로 나뉘어 오는데, 각 점이 「그 순간 관절 여섯 개의 각도」예요.

| 목표 (로봇 뿌리 기준) | 결과 | 계획 시간 |
|---|---|---|
| 홈 (-0.25, 0.20, 0.40) | 성공 | 18.37 s (첫 계획) |
| 통 위 (-0.25, -0.35, 0.50) | 성공 | 0.69 s |
| 앞으로 1.5 m (1.5, 0, 0.5) | IK_FAIL | 약 0.37 s |

첫 계획만 오래 걸리는 건 GPU에 계산 준비를 하는 시간이 들어가서예요. 두 번째부터가 진짜 속도예요.

**IK(역기구학)**는 「그리퍼를 여기 두려면 관절을 몇 도씩 돌려야 하나」를 거꾸로 푸는 계산이에요. UR10e는 팔 길이가 약 1.3 m라서 1.5 m 앞에는 답이 없어요(IK_FAIL). 반대로 답이 여러 개인 목표도 많아요. 같은 그리퍼 자리라도 팔꿈치를 위로 들 수도, 아래로 내릴 수도 있어요. cuMotion은 그중 충돌 없고 빠른 것을 고를 뿐, 사람 눈에 자연스러운 자세를 고르는 기준은 없어요. 그래서 팔 모양이 가끔 어색해 보여요.

### 공으로 감싼 팔

cuMotion은 팔의 실제 모양 대신 **공 여러 개**로 팔을 감싸서 충돌을 확인해요. 두 공의 중심 거리가 반지름의 합보다 작으면 부딪힌 거예요. 계산이 아주 단순해서 GPU가 경로 후보 수천 개를 한꺼번에 확인할 수 있어요.

<figure><svg viewBox="30 100 620 210" role="img" aria-label="왼쪽은 빈손 로봇팔을 회색 공 여러 개로 감싼 그림, 오른쪽은 같은 팔 끝에 상자를 뜻하는 분홍 공 네 개가 더 붙은 그림"><rect x="40" y="110" width="290" height="195" rx="12" fill="none" stroke="#e6dde0"/><rect x="350" y="110" width="290" height="195" rx="12" fill="none" stroke="#e6dde0"/><rect x="60" y="290" width="250" height="8" rx="2" fill="#d8cfd2"/><rect x="370" y="290" width="250" height="8" rx="2" fill="#d8cfd2"/><g fill="#ece6e8" stroke="#8a7a80" stroke-width="0.6" opacity="0.9"><circle cx="110" cy="275" r="15"/><circle cx="110" cy="245" r="15"/><circle cx="110" cy="215" r="15"/><circle cx="137" cy="187" r="14"/><circle cx="163" cy="163" r="14"/><circle cx="190" cy="140" r="14"/><circle cx="220" cy="152" r="12"/><circle cx="250" cy="168" r="12"/><circle cx="250" cy="193" r="11"/><circle cx="250" cy="215" r="10"/><circle cx="420" cy="275" r="15"/><circle cx="420" cy="245" r="15"/><circle cx="420" cy="215" r="15"/><circle cx="447" cy="187" r="14"/><circle cx="473" cy="163" r="14"/><circle cx="500" cy="140" r="14"/><circle cx="530" cy="152" r="12"/><circle cx="560" cy="168" r="12"/><circle cx="560" cy="193" r="11"/><circle cx="560" cy="215" r="10"/></g><g fill="#f7c6d6" stroke="#c2457a" stroke-width="0.6" opacity="0.95"><circle cx="548" cy="236" r="12"/><circle cx="572" cy="236" r="12"/><circle cx="548" cy="258" r="12"/><circle cx="572" cy="258" r="12"/></g></svg><figcaption>왼쪽은 빈손 팔(회색 공), 오른쪽은 상자를 쥔 팔이에요<br>쥔 상자만큼 분홍 공이 덧붙어 「몸」이 커져요</figcaption></figure>

장애물은 카메라 지도(nvblox)를 껐기 때문에, 설정 파일에 미리 적어 둔 상자 두 개(탁자 1.6 × 1.6 × 0.4 m, 통 자리 0.2 m)만 피해요. 실제 현장에서는 nvblox를 켜서 카메라로 본 주변을 지도에 넣어요.

## <span class="no">7</span> 집어서 옮기기

마지막 단계에서는 순서 관리자(오케스트레이터)가 지금까지의 부품을 차례로 불러요.

1. 상자 위치 × grasp 세 개로 잡을 자리 계산
2. cuMotion이 세 자리 중 갈 수 있는 곳을 골라 경로 계획(goal set)
3. 접근해서 그리퍼 닫기
4. 상자를 그리퍼에 「붙이기」: 상자 모양 공을 팔에 덧붙임
5. 들어 올려 통 위 (-0.25, -0.35, 0.50)로 이동
6. 그리퍼 열기, 상자 「떼기」

주문은 액션 한 번이에요.

```bash
ros2 action send_goal --feedback /pick_and_place isaac_manipulator_interfaces/action/PickAndPlace \
  '{class_id: "mac_n_cheese", gripper_closed_position: 0.5,
    place_pose: {position: {x: -0.25, y: -0.35, z: 0.50},
                 orientation: {w: 0.017994, x: -0.677772, y: 0.734752, z: 0.020993}}}'
```

<figure><img src="/assets/img/isaacsim-cumotion-pick-place/camera-after.jpg" alt="같은 카메라 영상. 탁자 위에 있던 Mac & Cheese 상자가 사라지고 보라색 통 안에 비스듬히 들어가 있음. 오른쪽 위에 그리퍼가 보임" width="960" height="600"><figcaption>옮긴 뒤: 상자가 보라색 통 안에 들어갔어요 (3절 사진과 같은 카메라)</figcaption></figure>

결과는 `SUCCEEDED`이고, 시뮬레이터가 잰 상자 이동 거리는 **0.436 m**였어요(교재 값 0.44 m). 「성공」은 로봇 쪽 프로그램이 하는 말이라서, 상자가 정말 옮겨졌는지는 시뮬레이터의 물체 위치로 따로 확인해요. GPU 메모리는 최대 약 9.0 GB를 썼어요.

### 놓기가 잡기보다 어려운 이유

교재 PC에서는 잡기 계획에 2.0초, 놓기 계획에 12.0초가 걸렸어요. 놓을 때는 조건이 더 까다롭기 때문이에요.

| | 잡으러 갈 때 | 놓으러 갈 때 |
|---|---|---|
| 몸 | 팔만 | 팔 + 쥔 상자 (공이 늘어남) |
| 목적지 | 탁자 위 열린 공간 | 통 안쪽 (벽이 가까움) |
| 목표 | 세 자리 중 아무거나 | 딱 한 자리 |

## <span class="no">8</span> 로봇이 해 주는 것, 사람이 할 일

실습하면서 「로봇이 스스로 어디까지 계산해 주나」가 궁금했어요. 정리하면 로봇은 **자기 몸**에 관한 계산은 거의 다 해 주고, **바깥 세상과 잇는 일**은 사람 몫이에요.

| 로봇과 라이브러리가 해 줌 | 사람이 정해야 함 |
|---|---|
| 관절 각도 알기 (모터 센서) | 물체가 어디 있나 (실제로는 카메라 인식) |
| 관절 각도 → 그리퍼 위치 (URDF로 계산) | 카메라가 로봇 기준 어디 있나 (캘리브레이션) |
| 그리퍼 위치 → 관절 각도 (IK) | 어떻게 잡나 (grasp) |
| 충돌 없는 경로 (cuMotion, MoveIt) | 주변에 무엇이 있나 (장애물 정보) |
| 경로 따라가기 (컨트롤러) | 순서와 실패했을 때의 대처 |

이번에는 시뮬레이터가 상자 위치를 정답으로 알려 줬지만, 실제 로봇에서는 이 값이 카메라 인식 결과와 캘리브레이션 값의 곱으로 나와요. 4절에서 본 「어디 기준으로 어디를 보나」를 정확히 이어 주는 일이 결국 핵심이에요.

### 내 PC 측정값

| 항목 | 교재 PC | 내 PC (RTX 5070 Ti Laptop 12 GB) |
|---|---|---|
| 검출 속도 · score | 10.6 Hz · 0.95 | 9.9 Hz · 0.954 |
| 검출 중 GPU 메모리 · 사용률 | 7.6 GB · 90 % | 6.1 GB · 83~86 % |
| 한 장 처리 CPU · GPU | 90.6 ms · 13.4 ms | 105.2 ms · 12.56 ms |
| Pick and Place GPU 메모리 최대 | 약 10 GB | 약 9.0 GB |
| 상자가 옮겨진 거리 | 0.44 m | 0.436 m |

Pick and Place만으로 약 9 GB를 쓰니, 여기에 FoundationPose(보통 3~4 GB 이상)까지 올리면 12 GB GPU 한 장에는 들어가지 않아요. 그래서 이번 실습은 물체 자세를 시뮬레이터 정답으로 대신했어요.

<div class="done">🎉 직접 만든 grasp로 로봇팔이 상자를 집어 통에 넣었어요. 어떻게·무엇·어디·어떤 길, 네 조각이 맞물려야 집기 한 번이 돼요.</div>
