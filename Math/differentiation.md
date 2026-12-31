# 미분 (Differentiation)

## 기본 개념
| 용어 | 의미 | 식 |
|---|---|---|
| 평균변화율 | 두 점을 잇는 직선의 기울기 | $\frac{f(a+h) - f(a)}{h}$ |
| 미분계수 (순간변화율) | $h \to 0$ 일 때 평균변화율의 극한 = **접선의 기울기** | $f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h}$ |
| 도함수 | 각 $x$ 에 미분계수를 대응시킨 함수, 구하는 것을 "미분한다"고 함 | $f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$ |
| 2계 도함수 | 도함수를 한 번 더 미분 | $f''(x)$, $\frac{d^2y}{dx^2}$ |

- 도함수 표기는 모두 같은 뜻: $y'$, $f'(x)$, $\frac{dy}{dx}$, $\frac{df}{dx}$, $\frac{d}{dx}f(x)$
- 점 $(a, b)$ 를 지나고 기울기가 $m$ 인 직선: $y - b = m(x - a)$
  - 예: $f(x) = x^2 + 1$ 위의 점 $(2, 5)$ → $f'(2) = 4$ → 접선 $y - 5 = 4(x - 2)$

## 미분가능 & 연속
- 좌미분계수와 우미분계수가 둘 다 존재하고 **같아야** 미분가능
- 미분가능하면 연속이지만, **연속이라고 미분가능한 것은 아님**
  - 예: $f(x) = \lvert x \rvert$ 는 $x = 0$ 에서 연속이지만 왼쪽 기울기 $-1$, 오른쪽 기울기 $1$ → 미분 불가능

## 미분 공식
| 규칙 | 식 |
|---|---|
| 상수 | $(k)' = 0$ |
| 거듭제곱 ( $n$ 은 유리수까지 가능) | $(x^n)' = nx^{n-1}$ |
| 상수배 | $(kf)' = kf'$ |
| 합·차 | $(f \pm g)' = f' \pm g'$ |
| 곱 | $(fg)' = f'g + fg'$ |
| 몫 | $\left(\frac{f}{g}\right)' = \frac{f'g - fg'}{g^2}$ |

| 예제 | 답 |
|---|---|
| $5x^4 - 2x^3$ | $20x^3 - 6x^2$ |
| $\frac{1}{x^4} = x^{-4}$ | $-4x^{-5} = -\frac{4}{x^5}$ |
| $\sqrt{x} = x^{1/2}$ | $\frac{1}{2\sqrt{x}}$ |
| $(4x^3 - 1)(x^2 + 3x)$ | $12x^2(x^2 + 3x) + (4x^3 - 1)(2x + 3)$ |
| $\frac{x^2 + 1}{3x - 2}$ | $\frac{2x(3x - 2) - 3(x^2 + 1)}{(3x - 2)^2}$ |

## 연쇄법칙 (Chain rule)
- 합성함수의 미분 = **겉 미분 × 속 미분** ( $y = f(u)$, $u = g(x)$ )

$$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$$

| 예제 | 속함수 $u$ | 답 |
|---|---|---|
| $(x^2 - 5x + 10)^{30}$ | $x^2 - 5x + 10$ | $30(x^2 - 5x + 10)^{29}(2x - 5)$ |
| $\frac{1}{3x^4 + x^2 - 4}$ | $3x^4 + x^2 - 4$ | $-\frac{12x^3 + 2x}{(3x^4 + x^2 - 4)^2}$ |
| $\sqrt{x^2 - x + 4}$ | $x^2 - x + 4$ | $\frac{2x - 1}{2\sqrt{x^2 - x + 4}}$ |

- 딥러닝의 역전파가 이 연쇄법칙을 층마다 반복해서 적용하는 것

## 여러 가지 함수의 미분
| 함수 | 방법 | 예제 |
|---|---|---|
| 음함수 $F(x, y) = 0$ | $y$ 를 $x$ 의 함수로 보고 양변을 미분한 뒤 $\frac{dy}{dx}$ 로 정리 | $x^2 + y^2 = 25$ → $\frac{dy}{dx} = -\frac{x}{y}$, 점 $(3, 4)$ 에서 $-\frac{3}{4}$ |
| 역함수 | $(f^{-1})'(y) = \frac{1}{f'(x)}$ (단, $y = f(x)$, $f'(x) \neq 0$ ) | $y = x^3 - 2$ → $\frac{dx}{dy} = \frac{1}{3x^2}$ |
| 매개변수 $x = f(t)$, $y = g(t)$ | $\frac{dy}{dx} = \frac{g'(t)}{f'(t)}$ (단, $f'(t) \neq 0$ ) | $x = \sqrt{t+1}$, $y = t^2 - 3t + 2$ → $2(2t - 3)\sqrt{t+1}$, $t = 3$ 에서 $12$ |

## 코드로 미분하기
| 방법 | 설명 |
|---|---|
| 해석적 | 공식으로 도함수를 직접 구함 → 정확 |
| 수치적 (중앙 차분) | 아주 작은 $h$ 로 근사: $\frac{f(x+h) - f(x-h)}{2h}$ → 공식을 몰라도 계산 가능 |

```python
def f(x):
    return x**2

def analytic_diff(x):
    return 2 * x

def numerical_diff(function, x, h=1e-5):
    return (function(x + h) - function(x - h)) / (2 * h)

# 두 결과를 비교해 도함수를 맞게 구했는지 확인
assert abs(numerical_diff(f, 2) - analytic_diff(2)) < 1e-9  # 둘 다 약 4
```

## Gradient
- 변수가 여러 개일 때 **변수별로 미분한 값을 모은 벡터**. 함수값이 가장 빠르게 **증가**하는 방향
- 그래서 함수값을 줄이려면 **반대 방향(−)** 으로 이동 → 경사하강법

$$\text{새 위치} = \text{현재 위치} - \text{학습률} \times \text{gradient}$$

```python
import numpy as np

def f(vector):
    x, y = vector
    return x**2 + 2 * y**2

def grad_f(vector):
    x, y = vector
    return np.array([2 * x, 4 * y])  # x로 미분, y로 미분

point = np.array([3.0, 2.0])
lr = 0.001                           # 학습률(learning rate)
new_point = point - lr * grad_f(point)

grad_f(point)  # [6. 8.]
new_point      # [2.994 1.992]
f(point)       # 17.0
f(new_point)   # 약 16.9  → 함수값이 줄어듦
```

## Matplotlib으로 그래프 그리기
| 코드 | 역할 |
|---|---|
| `plt.figure(figsize=(7, 3))` | 그래프 크기 (가로, 세로) |
| `plt.plot(x, y, c="r", marker="o", alpha=0.5)` | 선 그래프 (색, 점 모양, 투명도) |
| `plt.title()` / `plt.xlabel()` / `plt.ylabel()` | 제목 / 축 이름 |
| `plt.legend()` | 범례 표시 (`plot` 에 `label` 을 넣어야 보임) |
| `plt.grid(ls=":")` | 점선 격자 |

```python
import matplotlib.pyplot as plt

x = np.linspace(0, 10, 100)  # 0~10을 100개 점으로 나눔
plt.figure(figsize=(7, 3))
plt.plot(x, np.sin(x), label="sin(x)")
plt.plot(x, np.cos(x), c="r", label="cos(x)")
plt.legend()
plt.grid(ls=":")
plt.show()
```

- `plt.plot([1, 4, 9])` 처럼 값을 하나만 넣으면 $y$ 로 보고, $x$ 는 0, 1, 2로 자동 지정

## 🔥 문제 & 해결
- **문제**: $\sqrt{x}$ 를 정의로 미분하면 $h \to 0$ 에서 $\frac{0}{0}$ 꼴이 됨
- **해결**: 분자·분모에 $\sqrt{x+h} + \sqrt{x}$ 를 곱해 유리화 → $h$ 가 약분되어 $\frac{1}{2\sqrt{x}}$

- **문제**: $f(x) = x^2 + 3x + 1$ 에서 $(f^{-1})'(5)$ 를 구할 때 5를 $f'(x)$ 에 바로 넣으면 틀림
- **해결**: 5는 $y$ 값이므로 먼저 $f(x) = 5$ 를 풀어 $x$ 를 찾음 → $x = 1$ 또는 $-4$
  - $x = 1$ 이면 $\frac{1}{f'(1)} = \frac{1}{5}$, $x = -4$ 이면 $\frac{1}{f'(-4)} = -\frac{1}{5}$
  - 답이 두 개인 이유: 이차함수는 구간을 나눠야 역함수가 존재함 (꼭짓점 $x = -\frac{3}{2}$ 의 오른쪽 / 왼쪽)
