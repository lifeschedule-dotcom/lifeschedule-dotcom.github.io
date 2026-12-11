---
title: "Sim-to-Real Concepts: System Identification and Domain Randomization on CartPole"
section: physical-ai
sub: nvidia
ref: sim-to-real-cartpole
date: 2026-12-11 16:00:00 +0900
description: I added command delay to the stock Isaac Lab CartPole to open a gap between simulation and the "real" robot on purpose, then used experiment numbers to show a policy falling apart, system identification measuring the delay and carrying it into the sim, and domain randomization widening it into a range.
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

<div class="wc"><p><b>Why learn Sim-to-Real?</b><br>
Sim-to-Real means taking a policy trained in simulation and running it on a real robot. The difference between the two worlds is called the reality gap.<br>
Controllers built with reinforcement learning, such as those for legged robots, are mostly trained in simulation, so closing this gap is a key step before deployment. The two main tools are system identification, which measures the real robot and copies the values into the sim, and domain randomization, which trains on a range of values (the name comes from <a href="https://arxiv.org/abs/1703.06907">Tobin et al., 2017</a>; an example applied to physics values is <a href="https://arxiv.org/abs/1710.06537">Peng et al., 2018</a>).<br>
Once you know both, you can read why Isaac Lab's deployment-oriented task settings (motor models, mass randomization, observation noise) look the way they do. (As of December 11, 2026)</p></div>

I retrained the CartPole task from my [Isaac Lab reinforcement learning intro](/2026/11/10/isaaclab-cartpole-rl/) (in Korean) on Isaac Lab 2.3.2 with command delay added, opening a reality gap on purpose, and laid out three steps with experiment numbers: falling apart, measuring, and widening.

<div class="keyline">Reality gap → a policy broken by delay → system identification → domain randomization → real robot settings</div>

## <span class="no">1</span> Reality gap: sim versus real

The reality gap is the difference in physics between the world a policy was trained in (simulation) and the world it will run in (the real robot). Reinforcement learning maximizes the total reward in the world it trains in.

$$\pi^{*} = \arg\max_{\pi} \; \mathbb{E}_{p_{\text{sim}}}\Big[\sum_t \gamma^t r_t\Big]$$

$$p_{\text{sim}}$$ is the simulator's physics (the rule that moves one state to the next), and $$\gamma$$ is a discount factor between 0 and 1 that counts far-future rewards a little less. If the real physics $$p_{\text{real}}$$ differs from $$p_{\text{sim}}$$, the $$\pi^{*}$$ that was best in simulation may not be best on the real robot.

Gaps usually show up in four places.

| Where | Sim | Real |
|---|---|---|
| Command delay | Arrives at once | Tens of ms late (comms, compute) |
| Motor | Exact force | Weaker or lagging |
| Friction, mass | Design values | Differ per part |
| Sensor | True values | Quantized and noisy |

This post changes only the first one, **command delay**. Instead of a real robot, a "sim with 33 ms of delay" plays the **role of the real robot**. Narrowing the gap to one factor lets the numbers show what breaks the policy.

## <span class="no">2</span> Adding delay to CartPole: DelayedPDActuatorCfg

Isaac Lab ships a motor setting, `DelayedPDActuatorCfg`, that applies commands a few physics steps late. Swapping the cart motor of the stock CartPole (`Isaac-Cartpole-v0`) for this setting adds delay.

```py
# make_cfg from the experiment script
from isaaclab.actuators import (
    DelayedPDActuatorCfg)
from isaaclab_tasks.manager_based.classic \
    .cartpole.cartpole_env_cfg import (
    CartpoleEnvCfg)

cfg = CartpoleEnvCfg()  # stock CartPole
acts = dict(cfg.scene.robot.actuators)
# same force limit and damping as stock
acts["cart_actuator"] = DelayedPDActuatorCfg(
    joint_names_expr=["slider_to_cart"],
    effort_limit=400.0,
    stiffness=0.0, damping=10.0,
    # 4 steps x 1/120 s = 33 ms
    min_delay=4, max_delay=4,
)
cfg.scene.robot = cfg.scene.robot.replace(
    actuators=acts)
```

- **Delay is counted in physics steps.** This task runs physics every 1/120 s, so one step is about 8.3 ms.
- **If `min_delay` equals `max_delay` the delay is fixed; otherwise a random value between them is drawn at every reset.** These two numbers become the domain randomization in section 5.
- The stock cart motor is an `ImplicitActuatorCfg` (computed by the physics engine). I swapped it for a `DelayedPDActuatorCfg` with the same force limit and damping, and trained all four policies with this motor. The only difference between them is the delay.

The experiment setup:

| Item | Value |
|---|---|
| Training | rsl_rl PPO defaults with 300 iterations, 4,096 envs, seed 1 |
| Evaluation | 13 delays from 0 to 100 ms × 64 envs |
| Start state | Same as training (cart ±1 m, pole ±45°, random velocities) |
| Success | Cart within ±3 m for 5 s and pole within ±11.5° for the last 1 s |

## <span class="no">3</span> A policy trained without delay breaks at 33 ms

The policy trained with zero delay holds up to 25 ms, but from 33 ms on it almost never balances (0 to 2%).

```text
Delay(ms)    0   8  17  25
Success(%) 100 100 100  92
Delay(ms)   33  42  50
Success(%)   0   2   0
```

<figure><video src="/assets/img/sim-to-real-cartpole/en/delay-33ms-side-by-side.mp4" poster="/assets/img/sim-to-real-cartpole/en/delay-33ms-poster.png" autoplay loop muted playsinline width="960" height="650" aria-label="Two CartPoles starting from the same pose in a world with 33 ms delay. The top policy, trained with no delay, keeps swinging the pole and never settles; the bottom policy, trained with 33 ms, soon balances it"></video><figcaption>Isaac Sim view · 5 seconds in the same 33 ms world</figcaption></figure>

<figure><img src="/assets/img/sim-to-real-cartpole/en/trace-33ms.png" alt="Pole angle from the same start in a world with 33 ms of delay. The policy trained without delay swings about ±30 degrees for all 5 seconds, while the policy trained with 33 ms enters the ±11.5 degree band within 0.2 seconds and stays there" width="1483" height="482"></figure>

The video is the same experiment rendered in Isaac Sim, and the plot below shows its pole angle. From the same start (pole at 28°), the policy trained without delay (orange) keeps swinging between about ±30° for all 5 seconds. It passes through the band but never stays. With delay, the command issued now lands a few steps later.

$$x_{t+1} = f(x_t, \, a_{t-d})$$

$$x_t$$ is the current state and $$a_{t-d}$$ is the command issued $$d$$ ticks earlier (Isaac Lab delays it in physics steps). The policy looks at the current state, but the cart receives a command meant for an earlier state. When the cart should push toward the side the pole is falling, the opposite command arrives late and the swing grows. However high its sim score, this policy is tuned only to a world with zero delay.

## <span class="no">4</span> System identification: run candidates, keep the closest

System identification finds the simulator values that move most like a recording from the real robot. It is one branch of Real-to-Sim, carrying the real robot into the sim.

The method is simple. The "real" CartPole gets the command "rest 0.1 s, right 0.2 s, left 0.2 s, rest 0.2 s" and its cart position is recorded (with 2 mm of measurement noise added). The same command goes to 13 sims at once, each with one delay candidate (0, 8, … 100 ms), and each is compared with the recording.

$$\text{RMS}(d) = \sqrt{\frac{1}{T}\sum_{t=1}^{T}\big(x^{\text{real}}_t - x^{\text{sim}}_t(d)\big)^2}, \qquad d^{*} = \arg\min_d \text{RMS}(d)$$

$$x_t$$ is the cart position at time $$t$$, and $$T$$ is the number of samples (42 at 1/60 s, 0.7 s). Square the difference at each moment, average, take the square root, and keep the candidate $$d^{*}$$ with the smallest value.

<figure><img src="/assets/img/sim-to-real-cartpole/en/sysid.png" alt="Left: cart position of the 'real' robot (pink dots) with sim candidates at 0, 33 and 67 ms; only the 33 ms candidate sits on the dots. Right: RMS of all 13 candidates, smallest at 33 ms with 1.9 mm" width="1482" height="523"></figure>

```text
Cand.(ms)    0    8   17   25
RMS(mm)   69.8 52.4 34.9 17.5
Cand.(ms)   33   42   50
RMS(mm)    1.9 17.5 34.7
```

Only the 33 ms candidate sits on the pink dots, and its RMS of 1.9 mm is the smallest. The 0 ms candidate starts moving before the real one, and the 67 ms candidate starts after it. Retrained with the measured 33 ms, the policy brings the pole into the band within 0.2 seconds and balances it, as the blue line in section 3 shows.

Here the "real" recording is the same sim as the 33 ms candidate plus noise, so that candidate's 1.9 mm is exactly the noise I added. On a real robot the model never fits perfectly, and several candidates can end up with similar RMS. Trusting only the winner is then hard, which leads to the next method.

## <span class="no">5</span> Domain randomization: train on a range, not one value

Domain randomization trains on values drawn from a range each time, instead of fixing an unknown value. The goal changes from "reward in one world" to "average reward over many worlds".

$$\max_{\pi} \; \mathbb{E}_{d \sim U(a,\,b)}\Big[\mathbb{E}_{p_d}\big[\textstyle\sum_t \gamma^t r_t\big]\Big]$$

$$d \sim U(a, b)$$ means the delay $$d$$ is drawn evenly between $$a$$ and $$b$$. In Isaac Lab you only write two different numbers, like `min_delay=0, max_delay=6` in the section 2 code. At every reset, each of the 4,096 envs draws its own integer between 0 and 6 steps.

<figure><img src="/assets/img/sim-to-real-cartpole/en/robust.png" alt="Success rate versus delay at test time. The policy trained without delay drops to 0% at 33 ms, the 33 ms policy holds to 67 ms, and the 0-50 ms policy holds to 75 ms. The 0-83 ms policy still succeeds 81% of the time at 100 ms. Bars at the bottom show the delays seen in training" width="1483" height="583"></figure>

<figure><video src="/assets/img/sim-to-real-cartpole/en/delay-grid.mp4" poster="/assets/img/sim-to-real-cartpole/en/delay-grid-poster.png" autoplay loop muted playsinline width="960" height="390" aria-label="Two policies in worlds with 0, 33 and 67 ms delay. The policy trained with no delay balances only at 0 ms, swings at 33 ms and drops the pole at 67 ms. The policy trained on 0-83 ms balances in all three"></video><figcaption>Isaac Sim view · top: trained with no delay, bottom: trained on 0-83 ms</figcaption></figure>

| Trained delay | Holds near 100% | At 100 ms |
|---|---|---|
| 0 ms | 0 to 17 ms | 0% |
| 33 ms (measured) | 0 to 67 ms | 0% |
| 0 to 50 ms | 0 to 75 ms | 0% |
| 0 to 83 ms | 0 to 92 ms (about 94%+) | 81% |

The bars under the plot are the delays seen in training. **A policy holds up near the delays it saw in training.** Here each held up to about 10 to 35 ms beyond the largest delay it saw. These are results from one seed, one training run per variant, and 64 envs per delay.

- The policy trained only at 33 ms also balanced at 0 and 17 ms. In this task, a policy that learned with delay also worked when the delay was smaller.
- The policy trained on 0 to 83 ms reached 94% at 67 ms, a little below the narrower policies (98%). That is a gap of 2 or 3 envs out of 64, so this experiment alone does not show that a wider range has a cost.

In practice the two methods are often used together: measure to pick the center, then set the width of the range by how much you trust the measurement. The ranges in this experiment start at 0, so the measured 33 ms is not their center.

## <span class="no">6</span> Sim-to-Real settings in a real robot task

Isaac Lab's quadruped task for ANYmal-C (`Isaac-Velocity-Flat-Anymal-C-v0`) contains the tools used for real-robot deployment.

| Tool | CartPole experiment | ANYmal-C setting |
|---|---|---|
| Motor model | Measure one delay | LSTM network trained as the motor model |
| Mass range | None | Add −5 to +5 kg to base mass |
| Pushes | None | ±0.5 m/s to base velocity every 10 to 15 s |
| Observation noise | None | Joint position ±0.01, joint velocity ±1.5 |

The first row is system identification scaled up with a neural network. An actuator network learns the motor model itself from recordings of commands sent to the real motor and the measured response. [Hwangbo et al., 2019](https://arxiv.org/abs/1901.08652) used an MLP for this, and Isaac Lab's ANYmal-C setting is an LSTM version following [Rudin et al., 2022](https://arxiv.org/abs/2109.11978). It is a single motor setting.

```py
# excerpt: isaaclab_assets/robots/anymal.py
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

The other three rows are domain randomization in the broad sense (mass range, external pushes, observation noise). Mass and pushes are `EventTerm`s, and observation noise is `noise=Unoise(...)` on the observation terms (`velocity_env_cfg.py`). It is the same idea as `min_delay` and `max_delay` in this post, extended to mass, external force and sensors. The `-Play-` task used for playback turns off pushes and observation noise (mass randomization stays on).

<div class="done">🎉 One differing delay breaks a policy, measuring and copying it fixes the policy, and training on a range keeps it standing in a wider set of worlds.</div>

<details markdown="1"><summary>Show the experiment script (Isaac Lab 2.3.2 · rsl_rl 3.1.2)</summary>

Run it like `./isaaclab.sh -p s2r_cartpole.py --headless --mode train --variant fixed --out logs/fixed`. `--mode eval --ckpt logs/fixed --out eval.json` evaluates 13 delays, and `--mode sysid --out sysid.json` runs the candidate comparison from section 4. The script comments are in Korean.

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
