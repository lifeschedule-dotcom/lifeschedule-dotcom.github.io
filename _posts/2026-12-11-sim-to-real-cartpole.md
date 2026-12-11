---
title: "Sim-to-Real 개념 정리: CartPole로 보는 시스템 식별과 도메인 랜덤화"
section: physical-ai
sub: nvidia
ref: sim-to-real-cartpole
date: 2026-12-11 16:00:00 +0900
description: Isaac Lab 기본 CartPole에 명령 지연을 넣어 시뮬레이션과 실물의 차이를 일부러 만들고, 정책이 무너지는 모습, 지연을 재서 옮기는 시스템 식별, 범위로 넓히는 도메인 랜덤화를 실험 숫자로 정리했어요.
spacious: true
---

<style>
.content table { width: 100%; border-collapse: collapse; margin: 14px 0 24px; font-size: 17px; line-height: 1.5; }
.content th, .content td { border-bottom: 1px solid #e6dde0; padding: 8px 10px; text-align: left; vertical-align: top; }
.content thead { background: #fbf1f4; }
.content figure { margin: 18px 0; }
.content figure img, .content figure video { width: 100%; height: auto; }
.content figcaption { margin-top: 6px; font-size: 16px; text-align: center; }
.content td, .content th { word-break: keep-all; overflow-wrap: normal; }
.content .katex-display { overflow-x: auto; overflow-y: hidden; padding: 4px 0; }
.content td code { white-space: nowrap; }
.content pre .nb { padding: 0; border: 0; border-radius: 0; background: none; }
.content details { margin: 18px 0; }
.content details summary { cursor: pointer; font-weight: 700; }
@media (max-width: 560px) { .content th, .content td { padding: 7px 5px; font-size: 16px; } }
</style>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js" onload="renderMathInElement(document.querySelector('.content')||document.body,{delimiters:[{left:'\\[',right:'\\]',display:true},{left:'\\(',right:'\\)',display:false}]})"></script>

<div class="wc"><p><b>Sim-to-Real은 왜 알아야 할까요?</b><br>
Sim-to-Real은 시뮬레이션에서 학습한 정책을 실제 로봇에 옮겨 쓰는 일이고, 둘 사이의 차이를 Reality gap이라고 불러요.<br>
보행 로봇처럼 강화학습으로 만든 제어기는 대부분 시뮬레이션에서 학습하기 때문에, 이 차이를 줄이는 일이 실물 배치의 핵심 단계예요. 대표 방법이 실물을 재서 시뮬에 옮기는 시스템 식별과, 값을 범위로 흔들어 학습하는 도메인 랜덤화예요(이름은 <a href="https://arxiv.org/abs/1703.06907">Tobin et al., 2017</a>, 물리 값에 쓴 예는 <a href="https://arxiv.org/abs/1710.06537">Peng et al., 2018</a>).<br>
두 방법을 알면 Isaac Lab의 실물 배치용 과제 설정(모터 모델, 무게 랜덤화, 관측 잡음)이 왜 그렇게 짜여 있는지 읽을 수 있어요. (2026년 12월 11일 기준)</p></div>

[Isaac Lab 강화학습 입문](/2026/11/10/isaaclab-cartpole-rl/)에서 다룬 CartPole 과제를 Isaac Lab 2.3.2에서 새로 학습하며 명령 지연을 넣어 Reality gap을 일부러 만들고, 무너지기·재기·넓히기 세 단계를 실험 숫자로 정리했어요.

<div class="keyline">Reality gap → 지연에 무너지는 정책 → 시스템 식별 → 도메인 랜덤화 → 실제 로봇 설정</div>

## <span class="no">1</span> Reality gap: 시뮬과 실물의 차이

Reality gap은 정책이 학습한 세상(시뮬레이션)과 정책이 쓰일 세상(실물)의 물리가 다른 것이에요. 강화학습은 학습한 세상에서 받는 보상의 합을 키워요.

$$\pi^{*} = \arg\max_{\pi} \; \mathbb{E}_{p_{\text{sim}}}\Big[\sum_t \gamma^t r_t\Big]$$

$$p_{\text{sim}}$$은 시뮬레이션의 물리(상태가 다음 상태로 넘어가는 규칙)이고, $$\gamma$$는 먼 미래 보상을 조금 덜 치는 0과 1 사이의 할인율이에요. 실물의 물리 $$p_{\text{real}}$$이 $$p_{\text{sim}}$$과 다르면, 시뮬에서 최고였던 $$\pi^{*}$$가 실물에서는 최고가 아닐 수 있어요.

차이가 생기는 곳은 대개 네 군데예요.

| 어디서 | 시뮬 | 실물 |
|---|---|---|
| 명령 지연 | 명령이 바로 닿음 | 통신·계산으로 몇십 ms 늦게 닿음 |
| 모터 | 명령한 만큼 힘을 냄 | 더 약하거나 늦게 따라옴 |
| 마찰·무게 | 설계값 | 부품마다 다름 |
| 센서 | 참값 | 눈금·잡음이 섞인 값 |

이 글에서는 첫째인 **명령 지연** 하나만 바꿔요. 실물 로봇 대신 「지연 33 ms가 들어간 시뮬」을 **실물 역할**로 두고 비교해요. 차이를 하나로 좁히면 무엇이 정책을 무너뜨리는지 숫자로 볼 수 있어요.

## <span class="no">2</span> CartPole에 지연 넣기: DelayedPDActuatorCfg

Isaac Lab에는 명령을 몇 physics step 늦게 적용하는 모터 설정 `DelayedPDActuatorCfg`가 들어 있어요. 기본 CartPole(`Isaac-Cartpole-v0`)의 카트 모터를 이 설정으로 바꾸면 지연이 생겨요.

```py
# 실험 스크립트의 make_cfg 발췌
from isaaclab.actuators import (
    DelayedPDActuatorCfg)
from isaaclab_tasks.manager_based.classic \
    .cartpole.cartpole_env_cfg import (
    CartpoleEnvCfg)

cfg = CartpoleEnvCfg()  # 기본 CartPole
acts = dict(cfg.scene.robot.actuators)
# 힘 한계·감쇠는 기본값과 같게 둠
acts["cart_actuator"] = DelayedPDActuatorCfg(
    joint_names_expr=["slider_to_cart"],
    effort_limit=400.0,
    stiffness=0.0, damping=10.0,
    # 4 step × 1/120초 = 33 ms
    min_delay=4, max_delay=4,
)
cfg.scene.robot = cfg.scene.robot.replace(
    actuators=acts)
```

- **지연 단위는 physics step이에요.** 이 과제의 물리 계산 간격이 1/120초라서 1 step은 약 8.3 ms예요.
- **`min_delay`와 `max_delay`가 같으면 고정 지연, 다르면 리셋 때마다 그 사이에서 무작위로 뽑아요.** 이 두 숫자가 5절의 도메인 랜덤화가 돼요.
- 기본 과제의 카트 모터는 `ImplicitActuatorCfg`(물리 엔진이 직접 계산)예요. 같은 힘 한계·감쇠의 `DelayedPDActuatorCfg`로 바꿨고, 정책 네 개를 모두 이 모터로 학습했어요. 차이는 지연 값뿐이에요.

실험 조건은 다음과 같아요.

| 항목 | 값 |
|---|---|
| 학습 | rsl_rl PPO 기본 설정에서 회차만 300회로, 4,096대, 씨앗 1 |
| 평가 | 지연 0과 100 ms 사이 13가지 × 64대 |
| 출발 자세 | 학습과 같음 (카트 ±1 m, 막대 ±45°, 속도도 무작위) |
| 성공 | 5초 동안 카트가 ±3 m 안 + 마지막 1초 막대 ±11.5° 안 |

## <span class="no">3</span> 지연 없이 학습한 정책은 33 ms에서 무너져요

지연 0으로 학습한 정책은 25 ms까지는 버티지만 33 ms부터는 거의 서지 못해요(0~2%).

```text
지연(ms)   0   8  17  25
선 비율  100 100 100  92
지연(ms)  33  42  50
선 비율    0   2   0
```

<figure><video src="/assets/img/sim-to-real-cartpole/delay-33ms-side-by-side.mp4" poster="/assets/img/sim-to-real-cartpole/delay-33ms-poster.png" autoplay loop muted playsinline width="960" height="650" aria-label="지연 33 ms 세상에서 같은 자세로 출발한 두 CartPole. 위의 지연 없이 학습한 정책은 막대를 좌우로 크게 흔들며 끝까지 세우지 못하고, 아래의 33 ms로 학습한 정책은 곧 막대를 세워 멈춰요"></video><figcaption>Isaac Sim 화면 · 같은 지연 33 ms 세상에서 5초</figcaption></figure>

<figure><img src="/assets/img/sim-to-real-cartpole/trace-33ms.png" alt="지연 33 ms 세상에서 같은 자세로 출발했을 때 막대 각도. 지연 없이 학습한 정책은 5초 내내 약 ±30도로 흔들리고, 33 ms로 학습한 정책은 0.2초 안에 ±11.5도 띠 안으로 들어와 머물러요" width="1483" height="482"></figure>

영상은 같은 실험을 Isaac Sim 화면으로 찍은 거예요. 아래 그래프는 그 막대 각도예요. 같은 자세(막대 28°)에서 출발해도 지연 없이 학습한 정책(주황)은 5초 내내 약 ±30° 사이를 오가요. 띠를 잠깐 지나가기는 해도 머물지 못해요. 지연이 있으면 지금 내린 명령이 몇 step 뒤에 닿아요.

$$x_{t+1} = f(x_t, \, a_{t-d})$$

$$x_t$$는 지금 상태, $$a_{t-d}$$는 $$d$$ 칸 전에 낸 명령이에요(Isaac Lab에서는 physics step 단위로 늦춰요). 정책은 지금 상태를 보고 명령을 내지만, 카트는 이미 지난 상태에 맞춘 명령을 받아요. 막대가 넘어가는 쪽으로 밀어야 할 때 반대쪽 명령이 늦게 도착해 흔들림이 커지는 거예요. 시뮬 점수가 아무리 높아도 이 정책은 「지연 0인 세상」에만 맞춰져 있어요.

## <span class="no">4</span> 시스템 식별: 후보를 돌려 가장 닮은 값 고르기

시스템 식별(System Identification)은 실물에서 잰 기록과 가장 닮게 움직이는 시뮬 값을 찾는 일이에요. 실물을 시뮬로 옮기는 Real-to-Sim의 한 갈래예요.

방법은 단순해요. 실물 역할 CartPole에 「0.1초 쉬고, 0.2초 오른쪽, 0.2초 왼쪽, 0.2초 쉬기」 명령을 주고 카트 위치를 기록해요(측정 잡음 2 mm를 더했어요). 같은 명령을 지연 후보 13개(0, 8, … 100 ms)를 넣은 시뮬 13대에 한꺼번에 주고, 기록과의 차이를 재요.

$$\text{RMS}(d) = \sqrt{\frac{1}{T}\sum_{t=1}^{T}\big(x^{\text{real}}_t - x^{\text{sim}}_t(d)\big)^2}, \qquad d^{*} = \arg\min_d \text{RMS}(d)$$

$$x_t$$는 시각 $$t$$의 카트 위치, $$T$$는 기록한 개수(1/60초 간격 42개, 0.7초)예요. 순간마다의 차이를 제곱해 평균 내고 루트를 씌운 값이 가장 작은 후보 $$d^{*}$$를 골라요.

<figure><img src="/assets/img/sim-to-real-cartpole/sysid.png" alt="왼쪽은 실물 역할의 카트 위치(분홍 점)와 후보 0, 33, 67 ms의 시뮬. 33 ms 후보만 점 위에 겹쳐요. 오른쪽은 후보 13개의 RMS로, 33 ms에서 1.9 mm로 가장 작아요" width="1482" height="523"></figure>

```text
후보(ms)    0    8   17   25
RMS(mm)  69.8 52.4 34.9 17.5
후보(ms)   33   42   50
RMS(mm)   1.9 17.5 34.7
```

33 ms 후보만 분홍 점 위에 겹치고, RMS도 1.9 mm로 가장 작아요. 0 ms 후보는 실물보다 먼저 출발하고, 67 ms 후보는 늦게 출발해요. 잰 값 33 ms를 시뮬에 넣어 다시 학습하면, 3절 그림의 파란 선처럼 0.2초 안에 막대를 띠 안으로 데려와 세워요.

이 실험의 실물 역할은 33 ms 후보와 같은 시뮬에 잡음만 더한 기록이라, 33 ms 후보의 1.9 mm는 일부러 더한 잡음 크기예요. 실물에서는 모델이 딱 맞지 않아 여러 후보의 RMS가 비슷하게 나오기도 해요. 그럴 때 1등 값 하나만 믿기 어렵다는 점이 다음 방법으로 이어져요.

## <span class="no">5</span> 도메인 랜덤화: 값 하나 대신 범위로 학습

도메인 랜덤화(Domain Randomization)는 모르는 값을 하나로 정하지 않고, 범위에서 매번 뽑아 학습하는 방법이에요. 목표가 「한 세상의 보상」에서 「여러 세상의 평균 보상」으로 바뀌어요.

$$\max_{\pi} \; \mathbb{E}_{d \sim U(a,\,b)}\Big[\mathbb{E}_{p_d}\big[\textstyle\sum_t \gamma^t r_t\big]\Big]$$

$$d \sim U(a, b)$$는 지연 $$d$$를 $$a$$와 $$b$$ 사이에서 고르게 뽑는다는 뜻이에요. Isaac Lab에서는 2절 코드의 `min_delay=0, max_delay=6`처럼 두 숫자만 다르게 쓰면 돼요. 리셋할 때마다 4,096대가 0과 6 step 사이 정수 중 하나를 각자 따로 뽑아요.

<figure><img src="/assets/img/sim-to-real-cartpole/robust.png" alt="평가 지연에 따른 선 비율. 지연 없이 학습한 정책은 33 ms에서 0%로 떨어지고, 33 ms로 학습한 정책은 67 ms까지, 0~50 ms 범위 정책은 75 ms까지 버텨요. 0~83 ms 범위 정책은 100 ms에서도 81%예요. 아래 막대는 학습 때 겪은 지연 범위예요" width="1483" height="583"></figure>

<figure><video src="/assets/img/sim-to-real-cartpole/delay-grid.mp4" poster="/assets/img/sim-to-real-cartpole/delay-grid-poster.png" autoplay loop muted playsinline width="960" height="390" aria-label="지연 0, 33, 67 ms 세상에서 두 정책. 지연 없이 학습한 정책은 0 ms에서만 서고 33 ms에서는 흔들리며 67 ms에서는 막대가 쓰러져요. 0~83 ms 범위로 학습한 정책은 세 세상 모두에서 서요"></video><figcaption>Isaac Sim 화면 · 위는 지연 없이 학습, 아래는 0~83 ms 범위로 학습</figcaption></figure>

| 학습한 지연 | 100% 근처로 버틴 범위 | 100 ms에서 |
|---|---|---|
| 0 ms | 0과 17 ms 사이 | 0% |
| 33 ms (잰 값) | 0과 67 ms 사이 | 0% |
| 0과 50 ms 사이 | 0과 75 ms 사이 | 0% |
| 0과 83 ms 사이 | 0과 92 ms 사이 (약 94% 이상) | 81% |

그림 아래 막대는 학습 때 겪은 지연이에요. **정책은 학습 때 겪은 지연 근처에서 버텨요.** 이 실험에서는 학습 때 겪은 가장 큰 지연보다 약 10~35 ms 위까지 버텼어요. 씨앗 하나, 변형마다 학습 한 번, 지연마다 64대로 잰 결과예요.

- 33 ms 하나로 학습한 정책이 지연 0과 17 ms에서도 섰어요. 이 과제에서는 지연이 있는 세상에서 배운 정책이 지연이 작은 세상에도 통했어요.
- 0과 83 ms 사이로 학습한 정책은 67 ms에서 94%로, 좁은 범위 정책들(98%)보다 조금 낮았어요. 64대 중 2~3대 차이라 이 실험만으로 넓은 범위의 대가가 있다고 단정하기는 어려워요.

실제로는 두 방법을 함께 쓰는 경우가 많아요. 재서 가운데 값을 정하고, 잰 값을 얼마나 믿을 수 있는지에 맞춰 범위 폭을 정하는 식이에요. 이 글의 범위 실험은 0에서 시작하게 잡아서, 잰 값 33 ms가 가운데는 아니에요.

## <span class="no">6</span> 실제 로봇 과제의 Sim-to-Real 설정

Isaac Lab의 4족 보행 로봇 ANYmal-C 과제(`Isaac-Velocity-Flat-Anymal-C-v0`)에는 실물 배치에 쓰는 장치들이 들어 있어요.

| 장치 | CartPole 실험 | ANYmal-C 설정 |
|---|---|---|
| 모터 옮기기 | 지연 하나를 잼 | 모터 모델을 학습한 LSTM 신경망 |
| 무게 범위 | 없음 | 몸통 질량에 −5와 +5 kg 사이를 더함 |
| 밀기 | 없음 | 10초와 15초 사이마다 몸통 속도에 ±0.5 m/s |
| 관측 잡음 | 없음 | 관절 각도 ±0.01, 관절 속도 ±1.5 |

첫 줄이 시스템 식별을 신경망으로 키운 모습이에요. 실제 모터에 명령을 주고 측정한 기록으로 모터 모델 자체를 학습하는 액추에이터 네트워크는 [Hwangbo et al., 2019](https://arxiv.org/abs/1901.08652)에서 MLP로 쓰였고, Isaac Lab의 ANYmal-C 설정은 [Rudin et al., 2022](https://arxiv.org/abs/2109.11978)를 따른 LSTM 버전이에요. 모터 설정 하나로 들어가 있어요.

```py
# isaaclab_assets/robots/anymal.py 발췌
ANYDRIVE_3_LSTM_ACTUATOR_CFG = (
  ActuatorNetLSTMCfg(
    joint_names_expr=[
        ".*HAA", ".*HFE", ".*KFE"],
    network_file=f"{ISAACLAB_NUCLEUS_DIR}"
      "/ActuatorNets/ANYbotics"
      "/anydrive_3_lstm_jit.pt",
    saturation_effort=120.0,
    effort_limit=80.0,
    velocity_limit=7.5,
  ))
```

나머지 세 줄은 넓은 뜻의 도메인 랜덤화예요(무게 범위, 외력, 관측 잡음). 무게와 밀기는 `EventTerm`, 관측 잡음은 관측 항의 `noise=Unoise(...)`로 들어가 있어요(`velocity_env_cfg.py`). 이 글의 `min_delay`, `max_delay`와 같은 생각을 무게·외력·센서로 넓힌 거예요. 재생용 `-Play-` 과제는 밀기와 관측 잡음을 꺼 둬요(무게 랜덤화는 그대로예요).

<div class="done">🎉 지연 하나만 달라도 정책은 무너지고, 재서 옮기면 서고, 범위로 넓히면 더 넓은 세상에서 서요.</div>

<details markdown="1"><summary>실험 스크립트 보기 (Isaac Lab 2.3.2 · rsl_rl 3.1.2)</summary>

`./isaaclab.sh -p s2r_cartpole.py --headless --mode train --variant fixed --out logs/fixed`처럼 실행해요. `--mode eval --ckpt logs/fixed --out eval.json`은 지연 13가지 평가, `--mode sysid --out sysid.json`은 4절의 후보 비교예요.

```py
"""Isaac Lab 기본 Cartpole(Isaac-Cartpole-v0)로 Sim-to-Real 갭과 도메인 랜덤화를 실험함.

cart 모터를 Isaac Lab의 DelayedPDActuatorCfg로 바꿔 명령 지연(physics step 단위, 1 step = 1/120 s)을 넣는다.

학습:      ./isaaclab.sh -p s2r_cartpole.py --headless --mode train --variant nominal|fixed|dr|wide --out <폴더>
평가:      ./isaaclab.sh -p s2r_cartpole.py --headless --mode eval --ckpt <폴더 또는 model.pt> --out <결과.json>
지연 찾기: ./isaaclab.sh -p s2r_cartpole.py --headless --mode sysid --out <결과.json>
"""
import argparse
import glob
import json
import os
import time

from isaaclab.app import AppLauncher

parser = argparse.ArgumentParser()
parser.add_argument("--mode", choices=["train", "eval", "sysid"], required=True)
parser.add_argument("--variant", choices=["nominal", "fixed", "dr", "wide"], default="nominal")
parser.add_argument("--iters", type=int, default=300)
parser.add_argument("--seed", type=int, default=1)
parser.add_argument("--ckpt", default=None)
parser.add_argument("--out", required=True)
parser.add_argument("--per_lag", type=int, default=64, help="평가: 지연 값마다 cartpole 수")
AppLauncher.add_app_launcher_args(parser)
args = parser.parse_args()
app = AppLauncher(args).app

import torch  # noqa: E402
from isaaclab.actuators import DelayedPDActuatorCfg  # noqa: E402
from isaaclab.actuators.actuator_pd import DelayedPDActuator  # noqa: E402
from isaaclab.envs import ManagerBasedRLEnv  # noqa: E402
from isaaclab_rl.rsl_rl import RslRlVecEnvWrapper  # noqa: E402
from rsl_rl.runners import OnPolicyRunner  # noqa: E402

from isaaclab_tasks.manager_based.classic.cartpole.agents.rsl_rl_ppo_cfg import CartpolePPORunnerCfg  # noqa: E402
from isaaclab_tasks.manager_based.classic.cartpole.cartpole_env_cfg import CartpoleEnvCfg  # noqa: E402

LAGS = list(range(13))  # 0 ~ 12 physics step = 0 ~ 100 ms
DELAY = {"nominal": (0, 0), "fixed": (4, 4), "dr": (0, 6), "wide": (0, 10)}


def make_cfg(min_delay, max_delay, num_envs):
    cfg = CartpoleEnvCfg()
    cfg.seed = args.seed
    cfg.scene.num_envs = num_envs
    acts = dict(cfg.scene.robot.actuators)
    acts["cart_actuator"] = DelayedPDActuatorCfg(
        joint_names_expr=["slider_to_cart"], effort_limit=400.0, stiffness=0.0, damping=10.0,
        min_delay=min_delay, max_delay=max_delay)
    cfg.scene.robot = cfg.scene.robot.replace(actuators=acts)
    return cfg


agent_cfg = CartpolePPORunnerCfg()
agent_cfg.seed = args.seed

if args.mode == "train":
    lo, hi = DELAY[args.variant]
    print(f"[train] {args.variant}: delay {lo}~{hi} step ({lo / 120 * 1000:.0f}~{hi / 120 * 1000:.0f} ms)", flush=True)
    env = RslRlVecEnvWrapper(ManagerBasedRLEnv(make_cfg(lo, hi, 4096)))
    agent_cfg.max_iterations = args.iters
    os.makedirs(args.out, exist_ok=True)
    runner = OnPolicyRunner(env, agent_cfg.to_dict(), log_dir=args.out, device=agent_cfg.device)
    t0 = time.time()
    runner.learn(num_learning_iterations=args.iters, init_at_random_ep_len=True)
    print(f"[train] {time.time() - t0:.0f}s -> {args.out}", flush=True)
elif args.mode == "sysid":
    # 지연 후보 13개를 cartpole 13대에 하나씩 넣고 같은 명령을 줌. 지연 4 step 짜리를 '실물 역할'로 둠.
    n = len(LAGS)
    fixed = torch.tensor(LAGS, dtype=torch.int)
    orig_reset = DelayedPDActuator.reset

    def reset_fixed(self, env_ids):
        orig_reset(self, env_ids)
        ids = self._ALL_INDICES if env_ids is None or env_ids == slice(None) else torch.as_tensor(env_ids, device=self._device)
        lag = fixed.to(self._device)[ids]
        for buf in (self.positions_delay_buffer, self.velocities_delay_buffer, self.efforts_delay_buffer):
            buf.set_time_lag(lag, ids)
            buf.reset(ids)

    DelayedPDActuator.reset = reset_fixed
    cfg = make_cfg(0, max(LAGS), n)
    for term in (cfg.events.reset_cart_position, cfg.events.reset_pole_position):
        term.params["position_range"] = (0.0, 0.0)
        term.params["velocity_range"] = (0.0, 0.0)
    base = ManagerBasedRLEnv(cfg)
    env = base
    base.reset()
    robot = base.scene["robot"]
    cart = robot.find_joints("slider_to_cart")[0][0]
    cmd = [0.0] * 6 + [0.5] * 12 + [-0.5] * 12 + [0.0] * 12  # 0.7 s
    xs = []
    with torch.inference_mode():
        for a in cmd:
            base.step(torch.full((n, 1), a, device=base.device))
            xs.append([float(v) for v in robot.data.joint_pos[:, cart]])
    xs = torch.tensor(xs)  # [steps, 13]
    g = torch.Generator().manual_seed(0)
    real = xs[:, 4] + 0.002 * torch.randn(len(cmd), generator=g)  # 측정 잡음 2 mm
    rms = ((xs - real[:, None]) ** 2).mean(0).sqrt()
    res = {"lag_ms": [round(l / 120 * 1000, 1) for l in LAGS], "cmd": cmd, "dt": 1 / 60,
           "real": [round(float(v), 5) for v in real], "cand": [[round(float(v), 5) for v in xs[:, j]] for j in range(n)],
           "rms_mm": [round(float(r) * 1000, 2) for r in rms]}
    json.dump(res, open(args.out, "w"))
    print("[sysid] rms mm", res["rms_mm"], "best", res["lag_ms"][int(rms.argmin())], "ms", flush=True)
else:
    n = len(LAGS) * args.per_lag
    fixed = torch.tensor([LAGS[i % len(LAGS)] for i in range(n)], dtype=torch.int)
    orig_reset = DelayedPDActuator.reset

    def reset_fixed(self, env_ids):  # 평가: cartpole마다 지연을 고정함 (i % 13 step)
        orig_reset(self, env_ids)
        ids = self._ALL_INDICES if env_ids is None or env_ids == slice(None) else torch.as_tensor(env_ids, device=self._device)
        lag = fixed.to(self._device)[ids]
        for buf in (self.positions_delay_buffer, self.velocities_delay_buffer, self.efforts_delay_buffer):
            buf.set_time_lag(lag, ids)
            buf.reset(ids)

    DelayedPDActuator.reset = reset_fixed
    base = ManagerBasedRLEnv(make_cfg(0, max(LAGS), n))
    env = RslRlVecEnvWrapper(base)
    runner = OnPolicyRunner(env, agent_cfg.to_dict(), log_dir=None, device=agent_cfg.device)
    ckpt = args.ckpt
    if os.path.isdir(ckpt):
        ckpt = max(glob.glob(os.path.join(ckpt, "model_*.pt")), key=lambda p: int(p.split("_")[-1][:-3]))
    runner.load(ckpt)
    policy = runner.get_inference_policy(device=base.device)
    robot = base.scene["robot"]
    pole = robot.find_joints("cart_to_pole")[0][0]
    cart = robot.find_joints("slider_to_cart")[0][0]
    obs = env.get_observations()
    if isinstance(obs, tuple):
        obs = obs[0]
    steps = int(base.max_episode_length)  # 300 = 5 s
    failed = torch.zeros(n, dtype=torch.bool, device=base.device)
    upright_end = torch.ones(n, dtype=torch.bool, device=base.device)
    trace = []
    with torch.inference_mode():
        for k in range(steps - 1):
            obs, _, dones, extras = env.step(policy(obs))
            to = extras.get("time_outs", torch.zeros_like(dones)).bool()
            failed |= dones.bool() & ~to
            ang = robot.data.joint_pos[:, pole]
            if k >= steps - 61:
                upright_end &= ang.abs() < 0.2
            trace.append([round(float(ang[i]), 4) for i in range(len(LAGS))] + [round(float(robot.data.joint_pos[i, cart]), 4) for i in range(len(LAGS))])
    ok = (~failed) & upright_end
    res = {"ckpt": ckpt, "lag_steps": LAGS, "lag_ms": [round(l / 120 * 1000, 1) for l in LAGS],
           "success": [float(ok[fixed.to(base.device) == l].float().mean()) for l in LAGS],
           "out_of_bounds": [float(failed[fixed.to(base.device) == l].float().mean()) for l in LAGS],
           "per_lag": args.per_lag, "dt": 1 / 60, "trace_pole_then_cart_envs0to6": trace}
    json.dump(res, open(args.out, "w"))
    print("[eval]", os.path.basename(ckpt), "success", [round(s, 2) for s in res["success"]], flush=True)

env.close()
app.close()
```

</details>
