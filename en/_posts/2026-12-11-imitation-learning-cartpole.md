---
title: "Imitation Learning Concepts: Comparing It with Reinforcement Learning on the Same CartPole"
section: physical-ai
sub: nvidia
ref: imitation-learning-cartpole
date: 2026-12-11 09:00:00 +0900
description: I took the CartPole I had balanced with reinforcement learning and made it learn from a teacher's demonstrations instead. Where the answer comes from, why a policy with nearly zero training error falls apart in unfamiliar states, and what DAgger fills in, with the focus on concepts.
spacious: true
---

<style>
.content table { width: 100%; border-collapse: collapse; margin: 14px 0 24px; font-size: 17px; line-height: 1.5; }
.content th, .content td { border-bottom: 1px solid #e6dde0; padding: 8px 10px; text-align: left; vertical-align: top; }
.content thead { background: #fbf1f4; }
.content figure { margin: 18px 0; }
.content figure img { width: 100%; height: auto; }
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

<div class="wc"><p><b>Why learn imitation learning?</b><br>
Imitation learning trains a robot policy from demonstrations: pairs of observations and actions recorded while someone skilled does the task.<br>
It is used for jobs like cooking or tidying up, where "doing it well" is hard to write as a score formula. <a href="https://mobile-aloha.github.io/">Mobile ALOHA</a> is a well-known example: people teleoperated the robot to collect 50 demonstrations per task and trained on them.<br>
Knowing how it differs from reinforcement learning helps you pick the right method for a robot task and see where imitation learning breaks. (As of December 11, 2026)</p></div>

In my [Isaac Lab reinforcement learning intro](/2026/11/10/isaaclab-cartpole-rl/) (in Korean), I trained CartPole with rewards. This time the same CartPole learns **from demonstrations**, and I lay out where the two methods diverge, in four concepts.

<div class="keyline">Where the answer comes from → demo data → copying → unfamiliar states → DAgger</div>

## <span class="no">1</span> Same CartPole, different answer key

<figure><img src="/assets/img/imitation-learning-cartpole/isaaclab-cartpole.jpg" alt="The Isaac Lab Cartpole task: blue poles stand on carts on yellow rails, with many environments running side by side" width="960" height="290"><figcaption>Cartpole in Isaac Lab: push the cart left and right to keep the pole up</figcaption></figure>

Reinforcement learning and imitation learning differ in **where the right answer comes from**. Both train a policy that takes an observation (cart position and velocity, pole angle and angular velocity: four numbers) and outputs an action (one pushing force).

| | Reinforcement learning | Imitation learning |
|---|---|---|
| Source of the answer | Reward score | Teacher's demonstrations |
| In CartPole | + for staying up, − for tipping | The force a good policy applied |
| How it learns | Tries things, moves toward higher scores | Matches the actions in the demos |
| What it needs | A reward formula, many trials | Demonstration data |

Reinforcement learning adjusts the policy $$\pi_\theta$$ so the total reward over an episode grows.

$$\max_\theta \; \mathbb{E}\Big[\sum_t \gamma^t r_t\Big]$$

$$r_t$$ is the reward at step $$t$$, and $$\gamma$$ is a discount factor between 0 and 1 that counts far-future rewards a little less.

The most basic form of imitation learning, **Behavior Cloning (BC)**, shrinks the gap between the student's action and the teacher's action over $$N$$ demo samples.

$$\min_\theta \; \frac{1}{N}\sum_{i=1}^{N} \big(\pi_\theta(o_i) - a_i^{*}\big)^2$$

$$o_i$$ is the $$i$$-th observation and $$a_i^{*}$$ is what the teacher did there. There is no reward and no trial and error. It has the same shape as supervised learning, like training an image classifier from photos and labels.

## <span class="no">2</span> Demo data is (observation, action) pairs

Demo data is **a list of the observations and actions recorded at every step while the teacher does the task**. Here are the first three steps of one CartPole episode by the teacher policy.

| Step | 4 observations (student input) | Teacher's force (label) |
|---|---|---|
| 1 | 0.001, 0.045, −2.0°, 2.6°/s | −0.75 N |
| 2 | 0.002, 0.031, −2.0°, 3.2°/s | −0.70 N |
| 3 | 0.003, 0.018, −1.9°, 3.7°/s | −0.64 N |

The observations are cart position (m), cart velocity (m/s), pole angle and angular velocity. The student has to predict the force in the right column from them. In practice the teacher is a person teleoperating the robot, or a policy trained beforehand with reinforcement learning.

To keep the concepts visible, the experiment in this post rebuilds the same task in numpy. It steps the classic CartPole equations of motion every 0.02 s, so the numbers differ from Isaac Lab. The teacher is a simple rule that multiplies the four state numbers by gains and adds them up, and all 5 demo episodes (2,500 steps) start near the center. The code is collapsed at the bottom of the post.

## <span class="no">3</span> Copying: the error is nearly zero

The student is a small neural network: 4 inputs → 16 hidden units → 1 output. Trained with the behavior cloning objective from section 1, its error (MSE) on the demo data drops to **practically zero** (4.4 × 10⁻¹¹). In the situations from the demos it applies the same force as the teacher.

Next I placed the cart at the center, 1.0 m off center, and 1.5 m off center, ran 50 episodes each, and counted how many held for 10 seconds.

| Start position | Center | 1.0 m off | 1.5 m off |
|---|---|---|---|
| Teacher | 50 | 50 | 50 |
| Student (demos only) | 50 | 35 | **0** |

The error is nearly zero, yet the student does not survive a single episode from 1.5 m. If the demos are redrawn with another seed, the 1.0 m score varies between 9 and 35 out of 50, but the 50 at the center and the 0 at 1.5 m stay the same.

## <span class="no">4</span> Unfamiliar states: distribution shift

The student only learned **the situations that appeared in the demos**. In the demos the cart never strayed even 10 cm from the center, so 1.5 m off center is a situation it has never seen. When the data a model trained on and the situations it actually meets come from different distributions, that is called **distribution shift**.

<figure><img src="/assets/img/imitation-learning-cartpole/start-1p5m-en.png" alt="One episode starting with the cart near 1.5 m. The teacher and the student after DAgger bring the cart back near the center by about 4 s and hold for 10 s. The demo-only student pushes the wrong way and crosses the 2.4 m rail end at 2.0 s. The cart positions seen in demos form a narrow band near 0" width="1520" height="700"></figure>

This is one episode starting near 1.5 m. The teacher brings the cart back near the center by about 4 seconds. The demo-only student pushes the opposite way from the teacher from its first step, drifts somewhere even less familiar, and in this episode leaves the rail after 2.0 seconds.

This example puts the cart in an unfamiliar spot from the very start, but in practice a small mistake is enough to end up in one. **A mistake changes the next observation, and the changed observation leads to another mistake.** This is called compounding error. When a classifier gets one photo wrong, the next photo it receives is unaffected, but a policy's own actions produce its next input.

Ross and Bagnell (2010) showed that if the student errs with probability $$\epsilon$$ **in the situations from the demos**, behavior cloning's extra cost relative to the teacher over $$T$$ steps can grow as large as $$T^2\epsilon$$ in the worst case. DAgger in the next section ([Ross et al., 2011](https://arxiv.org/abs/1011.0686)) cuts this to a level proportional to $$T$$.

Reinforcement learning suffers less from this. The policy learns by acting, so the situations it reaches become its training data.

## <span class="no">5</span> DAgger: get labels where the student goes

DAgger (Dataset Aggregation) **lets the student drive while the teacher only writes down the right action for each situation**.

1. Train the student on the demos.
2. Let the student drive and collect the situations it reaches.
3. Label each situation with the teacher's action.
4. Add them to the data, retrain, and go back to step 2.

The original paper sometimes mixes teacher and student driving in the early rounds. Here I use the simple form where only the student drives, collecting 10 episodes per round.

| Method | Center | 1.0 m off | 1.5 m off |
|---|---|---|---|
| DAgger, center starts only (round 3) | 50 | 23 | **0** |
| DAgger, starts within ±1.5 m (round 1) | 50 | 50 | **50** |
| Teacher gives 5 demos starting within ±1.5 m | 50 | 50 | **50** |

With center starts only, even three rounds of DAgger leave 1.5 m at 0. The student does fine near the center, so it never goes anywhere unfamiliar, and the new data also stays near the center. **DAgger only fills in the places the student actually visits.**

With wider starts, a single round is enough to reach 50 out of 50 at every start position. The student left the rail in some episodes, and the unfamiliar states just before leaving went into the data together with the teacher's labels.

<figure><img src="/assets/img/imitation-learning-cartpole/coverage-en.png" alt="Distribution of cart positions in the data. The 2,500 teacher demo samples sit in only two bins near 0, while the 11,243 samples after DAgger spread out close to both rail ends" width="1520" height="600"></figure>

The cart positions in the data went from two bins near 0 to a spread reaching almost both rail ends.

Wide demos from the teacher solve it just as well. In this example the score went up because **labels for unfamiliar states entered the data**, and who did the driving made no difference. CartPole's state is only four numbers, so it is easy to tell where to widen. This example cannot show it, but when the state is a camera image, as with a robot arm, it is hard to know in advance where the student will get lost. In that case DAgger collects data **where the student actually gets lost**. The price is that the teacher has to keep giving answers on the spot, which gets expensive when the teacher is a person.

## <span class="no">6</span> Splitting the work with reinforcement learning

In robotics the two methods are chosen to match the task.

| | Fits reinforcement learning | Fits imitation learning |
|---|---|---|
| Examples | Walking, balancing | Tidying objects, cooking |
| Reward formula | Easy to write (don't fall, speed) | Hard to write |
| Simulation | Many successful sim-to-real transfers (needs domain randomization) | Contact is complex, so sim matches reality poorly |
| Cost | Tens of millions of GPU trials | Demonstrations collected by people |

That is why humanoids are often thought of as split: the lower body (walking) with reinforcement learning, the upper body (hand work) with imitation learning. The line is blurry. [DeepMimic](https://arxiv.org/abs/1804.02717) runs reinforcement learning with a **reward** that includes how well the character tracks a reference motion (usually motion capture). There, the demonstration goes into the reward formula instead of serving as the action label.

<div class="done">🎉 Imitation learning copies demonstrations and is weak in situations the demos never showed. The gaps close only when labels for unfamiliar states go into the data.</div>

<details markdown="1"><summary>Show the experiment code (runs top to bottom with only numpy)</summary>

CartPole physics.

```python
import numpy as np  # numerical arrays

G, MC, MP, L, DT = 9.8, 1.0, 0.1, 0.5, 0.02
FMAX = 10.0  # force limit [N]

def step(s, f):
    # s = [cart pos, cart vel, pole angle, angular vel]
    x, xd, th, thd = s
    f = np.clip(f, -FMAX, FMAX)
    ct, st = np.cos(th), np.sin(th)
    tmp = (f + MP * L * thd**2 * st) / (MC + MP)
    tha = (G * st - ct * tmp) / (
        L * (4 / 3 - MP * ct**2 / (MC + MP)))
    xa = tmp - MP * L * tha * ct / (MC + MP)
    return np.array([x + DT * xd, xd + DT * xa,
                     th + DT * thd, thd + DT * tha])
```

The teacher rule and scoring.

```python
K = np.array([1.0, 2.0, 30.0, 5.0])  # teacher gains

def teacher(s):
    return float(np.clip(K @ s, -FMAX, FMAX))

def run(policy, s, T=500):
    traj = []
    for t in range(T):
        a = policy(s)
        traj.append((s.copy(), a))
        s = step(s, a)
        # fail if off the rail (2.4 m) or tilted over 12°
        if abs(s[0]) > 2.4 or abs(s[2]) > 0.21:
            return traj, False
    return traj, True

def score(policy, x0, n=50, seed=9):
    # start the cart x0 m off center; count successes out of n
    r = np.random.default_rng(seed)
    ok = 0
    for _ in range(n):
        s = r.uniform(-0.05, 0.05, 4)
        s[0] += x0
        ok += run(policy, s)[1]
    return ok

print("teacher:", [score(teacher, x0) for x0 in [0, 1.0, 1.5]])
```

```text
teacher: [50, 50, 50]
```

Collecting demos.

```python
def collect(policy, n, rng, spread=0.0):
    X, Y = [], []
    for _ in range(n):
        s = rng.uniform(-0.05, 0.05, 4)
        s[0] += rng.uniform(-spread, spread)
        for s_t, _ in run(policy, s)[0]:
            X.append(s_t)
            Y.append(teacher(s_t))  # label = teacher action
    return np.array(X), np.array(Y)

rng = np.random.default_rng(1)
X, Y = collect(teacher, 5, rng)
print("demo data:", X.shape, Y.shape)
print("cart position:", X[:, 0].min().round(2),
      "~", X[:, 0].max().round(2), "m")
```

```text
demo data: (2500, 4) (2500,)
cart position: -0.08 ~ 0.04 m
```

Behavior cloning (network 4→16→1, 2,000 Adam steps).

```python
def train(X, Y, H=16, iters=2000, lr=0.01):
    r = np.random.default_rng(0)
    W1 = r.normal(0, 0.5, (4, H)); b1 = np.zeros(H)
    W2 = r.normal(0, 0.5, (H, 1)); b2 = np.zeros(1)
    P = [W1, b1, W2, b2]
    m = [np.zeros_like(p) for p in P]
    v = [np.zeros_like(p) for p in P]
    y = Y[:, None] / FMAX
    for t in range(1, iters + 1):
        h = np.tanh(X @ W1 + b1)
        e = h @ W2 + b2 - y          # prediction - label
        dh = (e @ W2.T) * (1 - h**2)
        grads = [X.T @ dh, dh.sum(0), h.T @ e, e.sum(0)]
        for i, g in enumerate(grads):  # Adam
            g = 2 * g / len(X)
            m[i] = 0.9 * m[i] + 0.1 * g
            v[i] = 0.999 * v[i] + 0.001 * g * g
            mh = m[i] / (1 - 0.9**t)
            vh = v[i] / (1 - 0.999**t)
            P[i] -= lr * mh / (np.sqrt(vh) + 1e-8)
    def student(s):
        out = np.tanh(s @ W1 + b1) @ W2 + b2
        return float(np.clip(out[0] * FMAX, -FMAX, FMAX))
    return student, float((e**2).mean())

student, mse = train(X, Y)
print("MSE:", f"{mse:.1e}")
print("student:", [score(student, x0) for x0 in [0, 1.0, 1.5]])
```

```text
MSE: 4.4e-11
student: [50, 35, 0]
```

DAgger with center starts only.

```python
def dagger(X, Y, student, rounds, spread):
    for r in range(1, rounds + 1):
        # the student drives; the teacher only labels
        Xn, Yn = collect(student, 10, rng, spread)
        X = np.vstack([X, Xn])
        Y = np.concatenate([Y, Yn])
        student, _ = train(X, Y)
        print(f"round {r}, {len(X)} samples:",
              [score(student, x0) for x0 in [0, 1.0, 1.5]])
    return X, Y, student

# start near the center only
_ = dagger(X, Y, student, 3, spread=0.0)
```

```text
round 1, 7500 samples: [50, 22, 0]
round 2, 12500 samples: [50, 31, 0]
round 3, 17500 samples: [50, 23, 0]
```

DAgger with wide starts.

```python
# random starts within ±1.5 m
Xd, Yd, dag = dagger(X, Y, student, 2, spread=1.5)
```

```text
round 1, 6243 samples: [50, 50, 50]
round 2, 11243 samples: [50, 50, 50]
```

The teacher demonstrating with wide starts.

```python
rng2 = np.random.default_rng(1)
Xw, Yw = collect(teacher, 5, rng2, spread=1.5)
wide, _ = train(Xw, Yw)
print("5 wide demos:", len(Xw), "samples",
      [score(wide, x0) for x0 in [0, 1.0, 1.5]])
```

```text
5 wide demos: 2500 samples [50, 50, 50]
```

</details>
