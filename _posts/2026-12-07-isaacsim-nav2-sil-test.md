---
title: "Isaac Sim Nav2 자율주행 실습: 지도부터 SIL 자동 시험까지"
section: physical-ai
sub: nvidia
ref: isaacsim-nav2-sil-test
date: 2026-12-07 15:30:00 +0900
description: Isaac Sim 창고에서 지도를 만들고, 로봇 두 대를 Nav2로 자율주행시키고, ROS 2 명령으로 시뮬레이터를 조종한 뒤, 같은 주행 시험을 자동으로 되풀이해 통과율을 내 봤어요. 따라 하다 막히기 쉬운 곳도 함께 정리했어요.
spacious: true
---

<style>
.content table { width: 100%; border-collapse: collapse; margin: 14px 0 24px; font-size: 17px; line-height: 1.5; }
.content th, .content td { border-bottom: 1px solid #e6dde0; padding: 8px 10px; text-align: left; vertical-align: top; }
.content thead { background: #fbf1f4; }
.content figure { margin: 18px 0; text-align: center; }
.content figure img { max-width: 100%; height: auto; border: 1px solid #e6dde0; border-radius: 10px; }
.content figure.narrow img { max-width: 360px; width: 100%; }
.content figure video { width: 100%; height: auto; border-radius: 10px; display: block; }
.content figcaption { margin-top: 6px; font-size: 16px; color: #6b5a60; }
.content td, .content th { word-break: keep-all; overflow-wrap: normal; }
.content td code { white-space: nowrap; }
@media (max-width: 560px) { .content th, .content td { padding: 7px 5px; font-size: 16px; } }
</style>

<div class="wc"><p><b>Isaac Sim으로 왜 주행 시험을 할까요?</b><br>
<a href="https://docs.isaacsim.omniverse.nvidia.com/5.1.0/index.html">Isaac Sim</a>은 NVIDIA의 로봇 시뮬레이터예요. 로봇과 라이다 같은 센서를 흉내 내고, ROS 2 토픽으로 데이터를 주고받아요.<br>
진짜 로봇에 올릴 ROS 2 소프트웨어(예: 자율주행 <a href="https://docs.nav2.org/">Nav2</a>)를 시뮬레이터에 그대로 붙여 시험하는 방식을 SIL(Software-in-the-Loop)이라고 불러요.<br>
시뮬레이터는 ROS 2 표준 <a href="https://docs.ros.org/en/jazzy/p/simulation_interfaces/">Simulation Interfaces</a>로 조종할 수 있어서, 같은 시험을 사람 손 없이 여러 번 돌리고 통과율로 비교할 수 있어요. (2026년 12월 7일 기준)</p></div>

창고 장면 하나로 지도 만들기, 로봇 두 대 자율주행, 시뮬레이터 조종, 자동 시험까지 네 단계를 따라가고, 중간에 막히기 쉬운 곳도 함께 정리했어요.

<div class="keyline">지도 → Nav2 두 대 → 시뮬레이터 조종 → 자동 시험 순서로 가 볼게요.</div>

실습에는 Isaac Sim 5.1, ROS 2 Jazzy(Ubuntu 24.04), NVIDIA가 공개한 [다중 로봇 실습](https://docs.nvidia.com/learning/physical-ai/going-further-with-robotics/latest/scalable-multi-robot-scene-workflows-using-ros-simulation-interfaces-standard-in-isaac-sim/01-setup.html)의 창고·로봇 에셋을 썼어요. 창고에는 자율이동로봇 Nova Carter 두 대가 있어요.

## <span class="no">1</span> Occupancy Map으로 지도 만들기

Nav2가 쓰는 지도는 시뮬레이터에서 계산으로 바로 만들 수 있어요. 실제 로봇은 돌아다니며 SLAM으로 지도를 그리지만, 시뮬레이터는 장면의 충돌체(collider)를 모두 알고 있기 때문이에요.

Isaac Sim의 **Tools > Robotics > Occupancy Map**을 열고 범위와 칸 크기를 넣은 뒤 CALCULATE, VISUALIZE IMAGE를 누르면 지도가 나와요.

| 칸 | 값 | 뜻 |
|---|---|---|
| Upper Bound | (12, 20.8, 0.6) | +x, +y 끝과 높이 위 끝 |
| Lower Bound | (-12, -18, 0.1) | -x, -y 끝과 높이 아래 끝 |
| Cell Size | 0.05 | 한 칸 = 5 cm |

높이 0.1 m와 0.6 m 사이에 있는 물체만 장애물로 쳐요. 바닥은 빼고 로봇 몸통 높이까지만 보는 거예요. 이 값으로 479 × 776칸 지도와 Nav2가 읽는 YAML(해상도, 원점)이 함께 나와요.

<figure class="narrow"><img src="/assets/img/isaacsim-nav2-sil/omap-result.png" alt="Isaac Sim Occupancy Map 시각화 창. 위에는 resolution 0.05, origin -11.975, -17.975가 적힌 YAML, 아래에는 흰 바탕에 검은 선반이 그려진 창고 지도" width="603" height="723"></figure>

검정은 막힌 곳(벽, 선반), 흰색은 다닐 수 있는 곳, 회색은 알 수 없는 곳(주로 지도 바깥)이에요.

### 움직이는 물체는 빼고 만들기

로봇과 테이블은 Stage에서 우클릭 > **Deactivate**로 잠시 끄고 계산해요. 로봇이 서 있던 자리가 지도에 장애물로 찍히면, 그 로봇은 출발하자마자 「장애물 안에 있다」고 판단해서 움직이지 못해요. 나중에 옮길 테이블도 같은 이유로 빼요. 지도를 만든 뒤에는 Activate로 되살리고, 장면은 저장하지 않아요.

## <span class="no">2</span> Nav2와 RViz는 무엇이 다른가

Nav2는 자율주행 소프트웨어이고, RViz는 ROS 2 데이터를 그림으로 보여 주는 화면이에요. RViz를 끄면 사람만 못 볼 뿐, 로봇은 Nav2만으로 그대로 움직여요.

Nav2 한 벌 안에는 일을 나눠 맡은 노드들이 있어요.

| 노드 | 하는 일 |
|---|---|
| map_server | 1절에서 만든 지도를 들고 있음 |
| AMCL | 라이다로 본 벽 모양을 지도와 맞춰 로봇 위치를 추정 |
| planner | 지금 자리에서 목적지까지 경로를 그림 |
| controller | 그 경로를 따라가도록 속도 명령(`cmd_vel`)을 보냄 |
| bt_navigator | 위 노드들에게 순서대로 일을 시킴 |

RViz는 보기만 하는 화면이 아니라 입력 도구이기도 해요. 도구 모음의 **Nav2 Goal**로 지도를 누르고 끌면, RViz가 Nav2에게 「여기로, 이 방향으로 가」라는 목표를 보내요. 6절의 자동 시험에서는 같은 목표를 Python 스크립트가 보내요.

```text
사람 → RViz (Nav2 Goal) ──┐
                           ├─▶ Nav2 ─▶ cmd_vel ─▶ Isaac Sim 로봇
Python 시험 스크립트 ──────┘
```

<figure><img src="/assets/img/isaacsim-nav2-sil/rviz-carter.png" alt="RViz 창. 위에서 내려다본 창고 지도에 장애물 주변 비용 띠가 분홍과 하늘색으로 그려져 있고, 왼쪽 Navigation 2 패널에 Navigation과 Localization이 active로 표시됨" width="844" height="454"></figure>

왼쪽 패널의 Navigation, Localization이 둘 다 active면 목표를 받을 준비가 된 거예요. 장애물 둘레의 분홍·하늘색 띠는 코스트맵(costmap)이에요. 로봇이 가까이 가지 않도록 비용을 높게 매긴 구역이에요.

## <span class="no">3</span> 네임스페이스로 로봇 두 대 나누기

로봇 두 대가 같은 이름의 토픽을 쓰면 명령과 센서 데이터가 섞여요. 그래서 로봇마다 네임스페이스(namespace)라는 이름표를 붙여요.

```text
/carter1/cmd_vel   /carter1/odom   /carter1/xt_32/point_cloud
/carter2/cmd_vel   /carter2/odom   /carter2/xt_32/point_cloud
```

Nav2도 로봇마다 한 벌씩, 같은 이름표로 띄워요. 그러면 `/carter1/navigate_to_pose`로 보낸 목표는 carter1만 움직여요. RViz 창이 두 개 뜨는데, 창마다 맡은 로봇이 정해져 있어요. 한 창에서 목표를 찍으면 그 창의 로봇만 움직이고, 두 창에서 따로 찍으면 두 대가 동시에 각자 움직여요.

창 제목에는 로봇 이름 대신 임시 설정 파일 이름이 나와요. 어느 창이 어느 로봇인지는 지도 위 로봇 위치로 구별하면 돼요.

<figure><video src="/assets/img/isaacsim-nav2-sil/two-robots-nav2.mp4" poster="/assets/img/isaacsim-nav2-sil/two-robots-nav2.jpg" autoplay loop muted playsinline width="960" height="518" aria-label="창고를 비스듬히 내려다본 장면. 왼쪽의 carter1과 오른쪽의 carter2가 각자 출발해 창고 안쪽의 서로 다른 목적지까지 동시에 자율주행함"></video><figcaption>carter1(왼쪽)과 carter2(오른쪽)가 각자의 Nav2로 동시에 목적지까지 가요 (2배속)</figcaption></figure>

## <span class="no">4</span> ROS 2 명령으로 시뮬레이터 조종하기

Simulation Interfaces는 ROS 2에서 시뮬레이터를 다루는 표준 서비스 모음이에요. Isaac Sim은 Simulation Control 확장으로 이 표준을 지원하고, 실행할 때 `--/isaac/startup/ros_sim_control_extension=True`를 붙이면 켜져요.

| 서비스 | 하는 일 |
|---|---|
| `/load_world` · `/unload_world` | 장면(USD 파일) 열기 · 닫기 |
| `/set_simulation_state` | 0 정지 · 1 재생 · 2 일시정지 |
| `/spawn_entity` · `/delete_entity` | 물체 소환 · 지우기 |
| `/get_entity_state` · `/set_entity_state` | 위치와 속도 읽기 · 쓰기 |
| `/reset_simulation` | 처음 상태로 |
| `/simulate_steps` (액션) | 정한 프레임 수만큼만 진행 |

예를 들어 아래 명령은 (3, 2) 위치, 높이 2 m에 큐브를 만들어요. 재생 중이면 큐브가 바닥으로 떨어져요.

```bash
ros2 service call /spawn_entity simulation_interfaces/srv/SpawnEntity \
  "{name: '/my_cube', allow_renaming: true,
    uri: '<에셋 폴더>/nvidia_cube/nvidia_cube.usd',
    initial_pose: {pose: {position: {x: 3.0, y: 2.0, z: 2.0},
                          orientation: {w: 1.0}}}}"
```

위치를 로봇 상자 위로 주면 큐브가 상자 안으로 떨어져요. 6절의 자동 시험이 「조건 만들기」에서 하는 일이 바로 이거예요.

<figure><video src="/assets/img/isaacsim-nav2-sil/cube-spawn-bin.mp4" poster="/assets/img/isaacsim-nav2-sil/cube-spawn-bin.jpg" autoplay loop muted playsinline width="960" height="518" aria-label="Nova Carter 앞의 분홍 상자 위 공중에 큐브가 나타나 상자 안으로 떨어짐"></video><figcaption>/spawn_entity 한 번으로 상자 위에 나타난 큐브</figcaption></figure>

로봇을 소환할 때 `entity_namespace: 'limo1'`을 넣으면 소환과 동시에 이름표가 붙어서 `/limo1/cmd_vel` 같은 토픽이 생겨요.

카메라도 엔티티라서 `/set_entity_state`로 옮길 수 있어요. 이 글의 영상은 장면에 있는 카메라를 이 서비스로 로봇 뒤에 계속 옮겨 가며 찍었어요.

### 로봇이 마지막 명령을 계속 기억해요

`/limo1/cmd_vel`에 「0.3 m/s로 앞으로」를 30번 보내고 끝내도, 로봇은 벽에 박힌 채 바퀴를 계속 굴려요. 로봇의 속도 그래프가 마지막으로 받은 값을 계속 바퀴에 주기 때문이에요. 멈추려면 속도 0을 한 번 보내야 해요.

```bash
ros2 topic pub --once /limo1/cmd_vel geometry_msgs/msg/Twist '{linear: {x: 0.0}}'
```

## <span class="no">5</span> 리셋하면 시계가 0이 되는 문제

`/reset_simulation`은 소환한 물체를 지우고 시뮬레이션 시계를 0으로 되돌려요. 그런데 Nav2가 켜져 있으면 시계가 거꾸로 가는 일이 생겨요.

센서 정보와 좌표 변환에는 시뮬레이션 시각이 찍혀서 오고, Nav2는 이를 시각 순서로 모아 두고 가장 최근 정보로 위치를 계산해요. 시계가 120초에서 0초로 돌아가면 새로 오는 정보가 모아 둔 정보보다 옛날 것처럼 보여요. 그래서 노드들이 `Detected jump back in time`을 남기고 모아 둔 좌표 변환(TF) 정보를 버린 뒤, 위치를 다시 잡느라 헤매요.

그래서 시험을 되풀이할 때는 리셋 대신 이렇게 해요.

- 로봇은 `/set_entity_state`로 출발점에 순간이동시켜요. 관절이 있는 로봇은 맨 위 묶음이 아니라 물리 몸통(`chassis_link`)을 옮겨야 실제로 움직여요.
- 큐브는 `/delete_entity`로 지워요.
- Nav2에게 새 위치를 알려 주고(`initialpose`), 코스트맵에 남은 지난 시험의 장애물 흔적을 지워요.

## <span class="no">6</span> SIL 자동 시험과 통과율 읽기

자동 시험은 4절의 서비스와 Nav2 목표를 Python 스크립트가 순서대로 부르는 거예요. 시험 한 번은 다섯 단계예요.

1. **처음 상태로:** 로봇을 출발점에 순간이동시키고 지난 큐브를 지움
2. **Nav2 맞추기:** 새 위치를 알려 주고 코스트맵을 비움
3. **조건 만들기:** 로봇 앞 상자 위에서 큐브를 떨어뜨림
4. **실행:** Nav2로 목적지까지 자율주행
5. **판정:** 도착했고 큐브가 상자 안(중심에서 0.25 m 안)에 남아 있으면 PASS

<figure><video src="/assets/img/isaacsim-nav2-sil/sil-test-carter2.mp4" poster="/assets/img/isaacsim-nav2-sil/sil-test-carter2.jpg" autoplay loop muted playsinline width="960" height="518" aria-label="carter2 뒤를 따라가는 카메라 장면. 출발점으로 순간이동한 로봇이 상자에 큐브를 싣고 테이블 옆을 지나 창고 벽 쪽 목적지까지 감"></video><figcaption>carter2 시험 한 번: 순간이동 → 큐브 싣기 → (7, 10)까지 57.6초, 큐브-상자 0.04 m로 PASS (3배속)</figcaption></figure>

carter1로 목적지 세 곳을 한 번씩 돌린 결과예요.

| 목적지 | Nav2 | 시간 | 큐브 거리 | 판정 |
|---|---|---|---|---|
| ① (-4, 8) | 중단(6) | 36.2초 | 0.07 m | FAIL |
| ② (-1.5, -8) | 성공(4) | 14.8초 | 0.03 m | PASS |
| ③ (4, 12) | 중단(6) | 13.7초 | 0.01 m | FAIL |

괄호 안 숫자는 status, 큐브 거리는 큐브와 상자 중심 사이 거리예요.

status는 ROS 2 액션의 결과 번호예요. 4는 SUCCEEDED(성공), 6은 ABORTED(Nav2가 목표를 끝내지 못하고 스스로 중단)예요.

큐브는 세 번 모두 상자 안에 남았어요. 실패는 모두 주행 쪽이에요. ①은 로봇이 선반 쪽에 붙어 빠져나올 궤적을 못 찾았고, ③ (4, 12)는 상자 줄 옆의 좁은 통로를 지나야 하는 길이에요.

RViz로 한두 번 해 보면 「잘 가네」 하고 넘어갈 길을, 자동 시험은 「세 목적지 중 한 곳만 성공」이라는 숫자로 보여 줘요. 같은 목적지도 돌릴 때마다 결과가 달라질 수 있어서, 목적지마다 여러 번 돌리면 목적지별 통과율도 낼 수 있어요. 이 숫자를 보고 Nav2 설정을 고친 뒤 다시 돌려 통과율이 올랐는지 비교하는 것이 SIL 시험의 쓸모예요.

## <span class="no">7</span> 자주 막히는 곳

### 시뮬레이터 서비스가 대답하지 않을 때

`ros2 service list`에는 `/get_simulator_features`가 보이는데(목록 도우미가 예전 실행의 흔적을 기억하고 있는 것일 수 있어요), 부르면 `waiting for service to become available...`에서 멈추는 경우예요. Isaac Sim을 켠 터미널에서 시스템 ROS 2(`/opt/ros/jazzy/setup.bash`)가 불려 있으면 이렇게 돼요. `~/.bashrc`에 source 줄이 있으면 새 터미널마다 자동으로 불려요.

Isaac Sim 5.1은 Python 3.11을 쓰고, Ubuntu 24.04의 ROS 2 Jazzy는 Python 3.12를 써요. 두 환경이 섞이면 Isaac Sim 로그에 `Could not import rclpy`가 남아요. 라이다와 `cmd_vel` 같은 토픽은 C++ 부분이 처리해서 잘 오가는데, Simulation Control 서비스는 Python(rclpy)으로 돌아서 대답을 못 해요. Isaac Sim을 켜는 터미널에서만 시스템 ROS 2 설정을 비우고 켜면 로그에 `rclpy loaded`가 찍혀요.

```bash
ISAAC_SIM=$HOME/isaacsim   # Isaac Sim을 푼 폴더로 바꾸세요
unset PYTHONPATH AMENT_PREFIX_PATH
export ROS_DISTRO=jazzy RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export LD_LIBRARY_PATH=$ISAAC_SIM/exts/isaacsim.ros2.bridge/jazzy/lib
$ISAAC_SIM/isaac-sim.sh --/isaac/startup/ros_sim_control_extension=True
```

`LD_LIBRARY_PATH`는 앞에 이어 붙이지 않고 새로 써요. 시스템 ROS 2 라이브러리 경로가 남지 않게 하려는 거예요.

### Nav2가 로봇 위치를 못 잡을 때

라이다 토픽 이름부터 봐요. Nav2 설정은 `/carter1/xt_32/point_cloud`를 기다리는데, 라이다 prim에 `xt_32` 이름표가 없으면 토픽이 `/carter1/point_cloud`로 나가요. 그러면 점구름을 2D 스캔(`/carter1/scan`)으로 바꿔 주는 노드가 입력을 못 받아서, AMCL에도 스캔이 가지 않아요. `ros2 topic list | grep point_cloud`로 실제 이름을 확인해요.

### 명령을 복사했는데 줄이 잘릴 때

PDF에서 긴 명령을 복사하면 화면에서 꺾인 자리의 줄바꿈까지 들어가요. 터미널은 이걸 명령 두 개로 받아서 `command not found`가 나요. 긴 줄은 스크립트 파일로 만들어 한 줄로 실행하는 편이 안전해요.

### Isaac Sim 단축키가 안 먹을 때

한글 입력기가 켜져 있으면 F(선택한 물체로 화면 이동), W(이동 도구) 같은 단축키가 Isaac Sim에 전달되지 않아요. 입력기를 영어로 바꾸면 돼요. 화면은 Alt + 왼쪽 드래그로 돌리고, 휠 버튼 드래그로 밀고, 휠로 가까이 가요.

<div class="done">🎉 시뮬레이터가 만든 지도 위에서 로봇 두 대를 자율주행시키고, 같은 시험을 자동으로 되풀이해 통과율을 냈어요.</div>
