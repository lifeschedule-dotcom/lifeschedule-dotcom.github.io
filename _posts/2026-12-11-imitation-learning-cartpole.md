---
title: "모방학습 입문: CartPole로 본 행동 복제와 DAgger"
section: physical-ai
sub: nvidia
ref: imitation-learning-cartpole
date: 2026-12-11 09:00:00 +0900
description: 강화학습과 모방학습은 정답을 어디서 가져오는지가 달라요. 카트 위 막대 세우기(CartPole)에서 선생님 시범을 따라 배우는 학생 정책을 직접 만들어 보고, 학습 오차가 거의 0인데도 처음 보는 상황에서 무너지는 이유와 DAgger로 고치는 법을 정리했어요.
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
@media (max-width: 560px) { .content th, .content td { padding: 7px 5px; font-size: 16px; } }
</style>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.css">
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/katex.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.11/dist/contrib/auto-render.min.js" onload="renderMathInElement(document.querySelector('.content')||document.body,{delimiters:[{left:'\\[',right:'\\]',display:true},{left:'\\(',right:'\\)',display:false}]})"></script>

<div class="wc"><p><b>모방학습은 왜 알아야 할까요?</b><br>
모방학습(Imitation Learning)은 잘하는 쪽의 시범(관측과 행동의 짝)을 보고 로봇 정책을 학습하는 방법이에요.<br>
요리·정리처럼 「잘했다」를 점수 식으로 쓰기 어려운 일에 쓰여요. 사람이 로봇을 원격 조종해 과제마다 시범 50개를 모아 학습한 <a href="https://mobile-aloha.github.io/">Mobile ALOHA</a>가 대표 예예요.<br>
강화학습과 무엇이 같고 다른지 알면, 로봇 과제마다 어느 쪽을 쓸지, 모방학습이 어디서 무너지는지 판단할 수 있어요. (2026년 12월 11일 기준)</p></div>

강화학습과 모방학습의 차이, 행동 복제(Behavior Cloning), 처음 보는 상황에서 무너지는 이유, DAgger까지 네 가지를 CartPole 예제 하나로 정리했어요.

<div class="keyline">정답은 어디서 오나 → 시범 모으기 → 따라 배우기 → 처음 보는 상황 → DAgger</div>

## <span class="no">1</span> 정답을 어디서 가져오나

강화학습과 모방학습은 **정답을 어디서 가져오는지**가 달라요. 정책(관측을 넣으면 행동을 내는 함수)을 학습한다는 점은 같아요.

| | 강화학습 | 모방학습 |
|---|---|---|
| 정답의 출처 | 보상 점수 | 선생님의 시범 |
| 배우는 방식 | 직접 해 보고 점수가 오르는 쪽으로 | 시범의 행동과 같아지도록 |
| 필요한 것 | 보상 식, 많은 시행 | 시범 데이터 |

강화학습은 한 판 동안 받은 보상의 합이 커지도록 정책 $$\pi_\theta$$를 고쳐요.

$$\max_\theta \; \mathbb{E}\Big[\sum_t \gamma^t r_t\Big]$$

$$r_t$$는 $$t$$번째 걸음의 보상, $$\gamma$$는 먼 미래 보상을 조금 덜 치는 할인율(0과 1 사이)이에요.

가장 기본적인 모방학습인 **행동 복제(Behavior Cloning, BC)** 는 시범 데이터 $$N$$개에서 학생의 행동과 선생님의 행동 차이를 줄여요.

$$\min_\theta \; \frac{1}{N}\sum_{i=1}^{N} \big(\pi_\theta(o_i) - a_i^{*}\big)^2$$

$$o_i$$는 $$i$$번째 관측, $$a_i^{*}$$는 그때 선생님이 한 행동이에요. 보상도 시행착오도 없이, 사진과 정답 이름표로 분류기를 학습하는 지도학습과 같은 모양이에요.

## <span class="no">2</span> CartPole 과제와 선생님

<figure><img src="/assets/img/imitation-learning-cartpole/isaaclab-cartpole.jpg" alt="Isaac Lab Cartpole 과제. 노란 레일 위 카트에 파란 막대가 서 있고 여러 환경이 나란히 돌아감" width="960" height="290"><figcaption>Isaac Lab의 Cartpole 과제: 카트를 좌우로 밀어 막대를 세워요</figcaption></figure>

CartPole은 레일 위 카트를 좌우로 밀어 막대가 쓰러지지 않게 하는 과제예요. 관측은 네 숫자(카트 위치·속도, 막대 각도·각속도), 행동은 미는 힘 하나예요. [Isaac Lab에서 강화학습으로 푸는 법](/2026/11/10/isaaclab-cartpole-rl/)은 따로 정리했어요.

여기서는 개념만 또렷하게 보려고 **같은 과제를 numpy 파이썬 코드로** 만들었어요. 물리는 고전 CartPole 운동방정식을 0.02초 간격으로 계산하고, Isaac Lab 시뮬레이터와 숫자는 달라요. `pip install numpy` 하나면 아래 코드를 위에서부터 그대로 실행할 수 있어요.

```python
import numpy as np  # 숫자 계산 도구

G, MC, MP, L, DT = 9.8, 1.0, 0.1, 0.5, 0.02
FMAX = 10.0  # 미는 힘 한계 [N]

def step(s, f):
    # s = [카트 위치, 카트 속도, 막대 각도, 각속도]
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

선생님은 상태 네 숫자에 계수를 곱해 더한 간단한 규칙이에요. 실제 로봇에서는 이 자리에 원격 조종하는 사람이나, 강화학습으로 미리 학습한 정책이 들어가요. 카트를 가운데(0 m)와 옆(1.0 m, 1.5 m)에 두고 50판씩, 10초(500걸음)를 버티는지 세어 봤어요.

```python
K = np.array([1.0, 2.0, 30.0, 5.0])  # 선생님 계수

def teacher(s):
    return float(np.clip(K @ s, -FMAX, FMAX))

def run(policy, s, T=500):
    traj = []
    for t in range(T):
        a = policy(s)
        traj.append((s.copy(), a))
        s = step(s, a)
        # 레일 밖(2.4 m) 또는 12° 넘게 기울면 실패
        if abs(s[0]) > 2.4 or abs(s[2]) > 0.21:
            return traj, False
    return traj, True

def score(policy, x0, n=50, seed=9):
    # 카트를 x0 m 옆에 두고 n판 중 몇 판 버텼나
    r = np.random.default_rng(seed)
    ok = 0
    for _ in range(n):
        s = r.uniform(-0.05, 0.05, 4)
        s[0] += x0
        ok += run(policy, s)[1]
    return ok

print("선생님:", [score(teacher, x0) for x0 in [0, 1.0, 1.5]])
```

```text
선생님: [50, 50, 50]
```

선생님은 세 위치 모두 50판을 다 버텨요. 막대를 세우면서 카트를 가운데로 데려오거든요.

## <span class="no">3</span> 시범 모으기

시범 데이터는 **(관측, 선생님 행동) 짝의 목록**이에요. 선생님이 5판을 하는 동안 걸음마다 관측과 행동을 적어요. 5판은 모두 가운데 근처에서 시작해요.

```python
def collect(policy, n, rng, spread=0.0):
    X, Y = [], []
    for _ in range(n):
        s = rng.uniform(-0.05, 0.05, 4)
        s[0] += rng.uniform(-spread, spread)
        for s_t, _ in run(policy, s)[0]:
            X.append(s_t)
            Y.append(teacher(s_t))  # 정답 = 선생님 행동
    return np.array(X), np.array(Y)

rng = np.random.default_rng(1)
X, Y = collect(teacher, 5, rng)
print("시범 데이터:", X.shape, Y.shape)
print("카트 위치:", X[:, 0].min().round(2),
      "~", X[:, 0].max().round(2), "m")
```

```text
시범 데이터: (2500, 4) (2500,)
카트 위치: -0.08 ~ 0.04 m
```

5판 × 500걸음 = 2,500쌍이에요. 눈여겨볼 숫자는 카트 위치예요. 시범 속 카트는 **가운데에서 10 cm도 벗어난 적이 없어요.**

## <span class="no">4</span> 행동 복제로 따라 배우기

학생은 입력 4개 → 숨은 칸 16개 → 출력 1개인 작은 신경망이에요. 1절의 식대로 학생 행동과 선생님 행동의 차이 제곱 평균(MSE)을 Adam으로 2,000번 줄여요.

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
        e = h @ W2 + b2 - y          # 예측 - 정답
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
print("학생:", [score(student, x0) for x0 in [0, 1.0, 1.5]])
```

```text
MSE: 4.4e-11
학생: [50, 35, 0]
```

학습 오차는 거의 0이에요. 시범 속 상황에서는 선생님과 같은 행동을 내요. 그런데 성적은 가운데 50/50, 1.0 m 옆 35/50, **1.5 m 옆 0/50**이에요. 시범을 다른 시드로 다시 뽑으면 1.0 m 성적은 9~35판 사이로 달라지지만, 가운데 50판과 1.5 m 0판은 그대로예요.

## <span class="no">5</span> 처음 보는 상황에서 무너지는 이유

학생은 **시범에 나온 상황만** 배웠어요. 카트가 1.5 m 옆에 있는 상황은 시범에 한 번도 없었어요. 이렇게 학습 데이터와 실제로 만나는 상황의 분포가 어긋나는 것을 **분포 이동(distribution shift)** 이라고 해요.

<figure><img src="/assets/img/imitation-learning-cartpole/start-1p5m.png" alt="카트를 1.5 m 근처에서 출발시킨 한 판. 선생님과 DAgger 뒤 학생은 4초쯤 가운데 근처로 돌아와 10초를 버티고, 시범만 본 학생은 반대로 밀려 2.0초에 레일 끝 2.4 m를 넘음. 시범에 나온 카트 위치는 0 근처의 좁은 띠" width="1520" height="700"></figure>

1.5 m 근처에서 출발한 한 판이에요. 선생님은 4초쯤 카트를 가운데 근처로 데려와요. 시범만 본 학생은 첫 걸음부터 선생님과 반대 방향으로 밀고, 더 낯선 곳으로 가서 이 판에서는 2.0초 만에 레일 밖으로 나가요.

이 예제는 처음부터 낯선 곳에 놓았지만, 실제로는 작은 실수만으로도 낯선 곳에 들어설 수 있어요. **실수가 다음 관측을 바꾸고, 바뀐 관측에서 또 실수하는 것**을 오차 누적(compounding error)이라고 해요. 분류기는 한 번 틀려도 다음 사진이 그대로 오지만, 정책은 자기 행동이 다음 입력을 만들어요.

Ross와 Bagnell(2010)은 학생이 **시범에 나온 상황에서** $$\epsilon$$ 확률로 틀릴 때, 행동 복제의 손해가 $$T$$걸음 동안 최악의 경우 $$T^2\epsilon$$까지 커질 수 있다고 보였어요. 다음 절의 DAgger([Ross 등, 2011](https://arxiv.org/abs/1011.0686))는 이 손해를 $$T$$에 비례하는 수준으로 줄여요.

## <span class="no">6</span> DAgger: 학생이 간 곳에서 정답 받기

DAgger(Dataset Aggregation)는 **학생이 직접 운전하고, 선생님은 그 상황마다 정답만 적어 주는** 방법이에요. 학생이 실제로 가는 낯선 상황이 데이터에 들어가요.

1. 시범으로 학생을 학습해요.
2. 학생이 운전하며 상황을 모아요.
3. 그 상황마다 선생님 행동을 정답으로 적어요.
4. 데이터에 합쳐 다시 학습하고, 2번으로 돌아가요.

원 논문은 처음 몇 회차에 선생님과 학생의 운전을 섞기도 해요. 여기서는 학생만 운전하는 단순한 형태로 해요.

3절의 `collect`가 정답을 늘 `teacher(s_t)`로 적기 때문에, 운전자만 `student`로 바꾸면 DAgger가 돼요. 회차마다 학생이 10판을 운전해요. 먼저 시범처럼 가운데에서만 출발시켜요.

```python
def dagger(X, Y, student, rounds, spread):
    for r in range(1, rounds + 1):
        # 학생이 운전하고, 선생님은 정답만 적음
        Xn, Yn = collect(student, 10, rng, spread)
        X = np.vstack([X, Xn])
        Y = np.concatenate([Y, Yn])
        student, _ = train(X, Y)
        print(f"{r}회차 데이터 {len(X)}개:",
              [score(student, x0) for x0 in [0, 1.0, 1.5]])
    return X, Y, student

# 가운데에서만 출발
_ = dagger(X, Y, student, 3, spread=0.0)
```

```text
1회차 데이터 7500개: [50, 22, 0]
2회차 데이터 12500개: [50, 31, 0]
3회차 데이터 17500개: [50, 23, 0]
```

3회차를 돌려도 1.5 m는 0/50이에요. 가운데에서 출발한 학생은 잘 버티니 낯선 곳에 갈 일이 없고, 새 데이터도 가운데 근처뿐이에요. **DAgger는 학생이 실제로 간 곳만 채워요.** 이번에는 출발 위치를 ±1.5 m 안에서 무작위로 넓혀요.

```python
# ±1.5 m 안에서 무작위 출발
Xd, Yd, dag = dagger(X, Y, student, 2, spread=1.5)
```

```text
1회차 데이터 6243개: [50, 50, 50]
2회차 데이터 11243개: [50, 50, 50]
```

한 회차 만에 세 위치 모두 50/50이 됐어요. 1회차에 새로 모인 상황이 5,000개가 아니라 3,743개인 이유는, 학생이 몇 판에서 중간에 실패해 판이 일찍 끝났기 때문이에요. 실패하기 직전의 낯선 상황도 선생님 정답과 함께 데이터에 들어갔어요.

<figure><img src="/assets/img/imitation-learning-cartpole/coverage.png" alt="데이터 속 카트 위치 분포. 선생님 시범 2500개는 0 근처 두 칸에만 몰려 있고, DAgger 뒤 11243개는 레일 양 끝 근처까지 넓게 퍼져 있음" width="1520" height="600"></figure>

데이터 속 카트 위치가 0 근처 두 칸에서 레일 양 끝 근처까지 넓게 퍼졌어요.

선생님이 처음부터 넓은 곳에서 시범을 보여도 이 과제는 풀려요.

```python
rng2 = np.random.default_rng(1)
Xw, Yw = collect(teacher, 5, rng2, spread=1.5)
wide, _ = train(Xw, Yw)
print("넓게 시범 5판:", len(Xw), "개",
      [score(wide, x0) for x0 in [0, 1.0, 1.5]])
```

```text
넓게 시범 5판: 2500 개 [50, 50, 50]
```

이 예제에서 성적을 올린 것은 **낯선 상황의 정답을 데이터에 넣은 것**이고, 누가 운전했는지는 차이가 없었어요. CartPole은 상태가 네 숫자뿐이라 「어디를 넓혀야 하는지」 알기 쉬워요. 이 예제로 보이진 못했지만, 로봇팔처럼 상태가 카메라 영상이면 학생이 어디서 헤맬지 미리 알기 어려워요. 그때 DAgger는 **학생이 실제로 헤매는 곳**을 골라 모아요. 대신 선생님이 그 자리에서 정답을 계속 알려 줘야 해서, 사람이 선생님이면 비용이 커요.

## <span class="no">7</span> 강화학습과 나눠 쓰는 자리

로봇에서는 두 방법을 과제의 성격에 맞춰 골라요.

| | 강화학습이 맞는 곳 | 모방학습이 맞는 곳 |
|---|---|---|
| 예 | 걷기, 균형 잡기 | 옷 개기, 물건 정리 |
| 보상 식 | 쓰기 쉬움(넘어지지 않기, 속도) | 쓰기 어려움 |
| 시뮬레이션 | 실물로 옮긴 사례가 많음(도메인 랜덤화 필요) | 접촉이 복잡해 잘 안 맞음 |
| 비용 | GPU 시행 수천만 번 | 사람이 모은 시범 |

그래서 휴머노이드 하체(걷기)는 강화학습, 상체(손 작업)는 모방학습으로 나누어 생각하는 경우가 많아요. 경계는 섞여 있어요. [DeepMimic](https://arxiv.org/abs/1804.02717)은 참조 동작(주로 모션 캡처)을 얼마나 잘 따라 하는지를 **보상**에 넣어 강화학습을 해요. 시범이 행동의 정답이 아니라 보상 식 자리에 들어가요.

<div class="done">🎉 모방학습은 시범을 따라 배우고, 시범에 없던 상황에서 약해요. 낯선 상황의 정답을 데이터에 넣어야 빈틈이 메워져요.</div>
