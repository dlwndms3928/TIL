# 벡터 (Vector)

## 기본 개념
| 용어 | 의미 | 표기 |
|---|---|---|
| 벡터 | 크기와 방향을 가진 양 (화살표 길이 = 크기, 화살표 방향 = 방향) | $\overrightarrow{AB}$ (시점 A → 종점 B), $\vec{a}$ |
| 스칼라 | 방향 없이 크기만 있는 실수 | $\alpha$ |
| 벡터의 크기 | 화살표의 길이 | $\lvert \vec{a} \rvert$ |
| 단위벡터 (Unit vector) | 크기가 1인 벡터 | $\lvert \vec{a} \rvert = 1$ |
| 영벡터 | 크기가 0인 벡터 | $\vec{0}$ |

- 시점이 원점이면 종점 좌표가 곧 벡터: $\vec{a} = (x_1, y_1)$
- **벡터의 상등**: 위치와 관계없이 크기와 방향이 같으면 같은 벡터 (평행이동해서 겹치면 같음)

## 크기 & 단위벡터
- 크기 (피타고라스): $\lvert \vec{a} \rvert = \sqrt{x_1^2 + y_1^2}$
- 영벡터가 아닌 벡터를 자기 크기로 나누면 **같은 방향의 단위벡터**

$$\frac{\vec{a}}{\lvert \vec{a} \rvert} = \left( \frac{x_1}{\sqrt{x_1^2 + y_1^2}}, \frac{y_1}{\sqrt{x_1^2 + y_1^2}} \right)$$

- 예: $\vec{a} = (3, 4)$ → 크기 5 → 단위벡터 $(3/5, 4/5)$

## 벡터의 연산
| 연산 | 방법 |
|---|---|
| 스칼라 곱 $\alpha\vec{a}$ | $\alpha > 0$ : 같은 방향 / $\alpha < 0$ : 반대 방향, 크기는 $\lvert \alpha \rvert \lvert \vec{a} \rvert$ |
| 합 $\vec{a} + \vec{b}$ | $\vec{a}$ 의 종점에 $\vec{b}$ 의 시점을 맞추고, $\vec{a}$ 의 시점 → $\vec{b}$ 의 종점 연결 |
| 차 $\vec{a} - \vec{b}$ | $\vec{a} + (-1)\vec{b}$ 로 계산, 시점을 맞추면 $\vec{b}$ 의 종점 → $\vec{a}$ 의 종점 |

- 합의 크기 ( $\theta$ = 두 벡터의 시점을 맞췄을 때 사잇각)

$$\lvert \vec{a} + \vec{b} \rvert^2 = \lvert \vec{a} \rvert^2 + \lvert \vec{b} \rvert^2 + 2 \lvert \vec{a} \rvert \lvert \vec{b} \rvert \cos\theta$$

## 연산 법칙
| 법칙 | 식 |
|---|---|
| 교환 | $\vec{a} + \vec{b} = \vec{b} + \vec{a}$ |
| 결합 | $(\vec{a} + \vec{b}) + \vec{c} = \vec{a} + (\vec{b} + \vec{c})$, $\alpha(\beta\vec{a}) = (\alpha\beta)\vec{a}$ |
| 분배 | $\alpha(\vec{a} + \vec{b}) = \alpha\vec{a} + \alpha\vec{b}$, $(\alpha + \beta)\vec{a} = \alpha\vec{a} + \beta\vec{a}$ |
| 항등·역원 | $\vec{a} + \vec{0} = \vec{a}$, $\vec{a} - \vec{a} = \vec{0}$ |
| 1배·0배 | $1\vec{a} = \vec{a}$, $0\vec{a} = \vec{0}$ |

- 문자식처럼 같은 벡터끼리 묶어서 계산

| 예제 | 답 |
|---|---|
| $2\vec{a} + 3\vec{b} - 5\vec{a} + \vec{b}$ | $-3\vec{a} + 4\vec{b}$ |
| $3(\vec{a} - 2\vec{b}) - 4(\vec{a} - 3\vec{b})$ | $-\vec{a} + 6\vec{b}$ |
| $2(\vec{a} + 2\vec{b}) + \vec{c} + 3\vec{a} - (2\vec{a} - 4\vec{c})$ | $3\vec{a} + 4\vec{b} + 5\vec{c}$ |

## 🔥 문제 & 해결
- **문제**: $\lvert \alpha \rvert$ 와 $\lvert \vec{a} \rvert$ 의 기호가 같아서 헷갈림
- **해결**: 안에 스칼라가 있으면 **절댓값**, 벡터가 있으면 **벡터의 크기**
