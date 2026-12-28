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

## 3차원 공간벡터
- **위치벡터**: 시점이 원점 $O$, 종점이 점 $P$ 인 벡터 $\overrightarrow{OP}$
- 축 방향 단위벡터: $\vec{i} = (1, 0, 0)$, $\vec{j} = (0, 1, 0)$, $\vec{k} = (0, 0, 1)$
- 점 $A(a_1, a_2, a_3)$ 의 위치벡터: $\vec{a} = a_1\vec{i} + a_2\vec{j} + a_3\vec{k}$
- 두 점을 잇는 벡터 = **종점 − 시점**: $\overrightarrow{AB} = (b_1 - a_1)\vec{i} + (b_2 - a_2)\vec{j} + (b_3 - a_3)\vec{k}$
  - 예: $A(2, 3, 0)$, $B(-1, 0, 3)$ → $\overrightarrow{AB} = -3\vec{i} - 3\vec{j} + 3\vec{k}$

| 항목 | 식 (성분끼리 계산) |
|---|---|
| 상등 | $\vec{a} = \vec{b}$ ⇔ $a_1 = b_1$, $a_2 = b_2$, $a_3 = b_3$ |
| 크기 | $\lvert \vec{a} \rvert = \sqrt{a_1^2 + a_2^2 + a_3^2}$ |
| 스칼라 곱 | $\alpha\vec{a} = (\alpha a_1, \alpha a_2, \alpha a_3)$ |
| 합·차 | $\vec{a} \pm \vec{b} = (a_1 \pm b_1, a_2 \pm b_2, a_3 \pm b_3)$ |
| 평행 | $\vec{a} = c\vec{b}$ ( $c \neq 0$ ), $c > 0$ : 같은 방향 / $c < 0$ : 반대 방향 |

| 예제 | 답 |
|---|---|
| $\vec{a} = (2, -3, 4)$ 의 크기 | $\sqrt{4 + 9 + 16} = \sqrt{29}$ |
| $(2, -1, 1)$ 과 같은 방향의 단위벡터 | $\frac{1}{\sqrt{6}}(2, -1, 1)$ |
| $\vec{a} = (2, -3, 1)$, $\vec{b} = (1, 0, 3)$ 일 때 $\lvert 4\vec{a} - 3\vec{b} \rvert$ | $\lvert (5, -12, -5) \rvert = \sqrt{194}$ |
| $\vec{a} = (2, 3, -1)$, $\vec{b} = (-4, -6, 2)$ 는 평행? | $\vec{b} = -2\vec{a}$ → 평행 (반대 방향) |

## 벡터의 내적 (Inner product)
- 같은 성분끼리 곱해서 더함 → 결과는 벡터가 아니라 **스칼라**

$$\vec{a} \cdot \vec{b} = a_1 b_1 + a_2 b_2 + a_3 b_3 = \lvert \vec{a} \rvert \lvert \vec{b} \rvert \cos\theta$$

| 성질 | 식 |
|---|---|
| 교환 | $\vec{a} \cdot \vec{b} = \vec{b} \cdot \vec{a}$ |
| 분배 | $\vec{a} \cdot (\vec{b} + \vec{c}) = \vec{a} \cdot \vec{b} + \vec{a} \cdot \vec{c}$ |
| 스칼라 곱 | $(\alpha\vec{a}) \cdot \vec{b} = \alpha(\vec{a} \cdot \vec{b}) = \vec{a} \cdot (\alpha\vec{b})$ |
| 자기 자신 | $\vec{a} \cdot \vec{a} = \lvert \vec{a} \rvert^2$ |

- 내적의 부호로 사잇각 판단 (영벡터가 아닐 때)

| 내적 | 사잇각 $\theta$ |
|---|---|
| $\vec{a} \cdot \vec{b} > 0$ | $0 \le \theta < \pi/2$ |
| $\vec{a} \cdot \vec{b} = 0$ | $\theta = \pi/2$ → **직교** |
| $\vec{a} \cdot \vec{b} < 0$ | $\pi/2 < \theta \le \pi$ |

| 예제 | 답 |
|---|---|
| $(5, -2, 1) \cdot (1, 0, 1)$ | $5 + 0 + 1 = 6$ |
| $(1, 0, 2) \cdot (2, 0, -3)$ | $2 + 0 - 6 = -4$ → $\pi/2 < \theta < \pi$ |
| $(2, -1, 5) \cdot (3, 1, -1)$ | $6 - 1 - 5 = 0$ → 직교 |

## 정사영 & 직교분해
- **정사영벡터**: $\vec{b}$ 를 $\vec{a}$ 위로 수직으로 내린 그림자

$$\mathrm{Proj} _{\vec{a}} \vec{b} = \lvert \vec{b} \rvert \cos\theta \cdot \frac{\vec{a}}{\lvert \vec{a} \rvert} = \frac{\vec{a} \cdot \vec{b}}{\lvert \vec{a} \rvert^2} \vec{a}$$

- **직교분해**: $\vec{b}$ = ( $\vec{a}$ 와 평행한 부분) + ( $\vec{a}$ 와 수직인 부분)

$$\vec{b} = \mathrm{Proj} _{\vec{a}} \vec{b} + (\vec{b} - \mathrm{Proj} _{\vec{a}} \vec{b})$$

| 예제 | $\vec{a} \cdot \vec{b}$ | $\mathrm{Proj} _{\vec{a}} \vec{b}$ | $\mathrm{Proj} _{\vec{b}} \vec{a}$ |
|---|---|---|---|
| $\vec{a} = (3, 2, -2)$, $\vec{b} = (2, 2, 1)$ | $8$ | $\frac{8}{17}\vec{a}$ | $\frac{8}{9}\vec{b}$ |
| $\vec{a} = (-3, -2, 1)$, $\vec{b} = (1, 1, -2)$ | $-7$ | $-\frac{1}{2}\vec{a}$ | $-\frac{7}{6}\vec{b}$ |

## NumPy로 벡터 다루기
| 구분 | 차원 | ML에서의 의미 | 예시 |
|---|---|---|---|
| 스칼라 | 0차원 | 값 하나 | 와인 1병의 알코올 도수 |
| 벡터 | 1차원 | 샘플 1개의 특성 묶음 (표의 한 행) | 와인 1병의 산도·당도·알코올 |
| 행렬 | 2차원 | 샘플 × 특성 표 전체 | 와인 여러 병의 측정표 |

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

a + b                  # [5 7 9]  성분별 덧셈
2 * a                  # [2 4 6]  스칼라 곱
(a + b) * 0.5          # [2.5 3.5 4.5]  두 샘플의 평균
np.dot(a, b)           # 32  내적 (a @ b 도 같음)

v = np.array([3, 4])
np.linalg.norm(v)      # 5.0  크기(노름)
v / np.linalg.norm(v)  # [0.6 0.8]  단위벡터(정규화)
```

## 노름(Norm)의 종류
| 노름 | 계산 | 특징 | $(3, -4)$ | NumPy |
|---|---|---|---|---|
| L1 | 절댓값의 합 | 작은 값들의 누적까지 반영 | $7$ | `np.linalg.norm(v, 1)` |
| L2 (유클리드) | 제곱합의 제곱근 | 큰 성분의 영향이 커짐, 기본값 | $5$ | `np.linalg.norm(v)` |
| L∞ | 절댓값 중 최댓값 | 튀는 항목 찾기 | $4$ | `np.linalg.norm(v, np.inf)` |

## 정규화 vs 표준화
| 구분 | 방향 | 효과 | 코드 |
|---|---|---|---|
| 정규화 (단위벡터) | 행(샘플)별 | 크기를 1로 통일, 방향(성향)만 비교 | `X / np.linalg.norm(X, axis=1, keepdims=True)` |
| 표준화 | 열(특성)별 | 특성마다 다른 값 범위를 맞춤 (평균 0, 표준편차 1) | `StandardScaler().fit_transform(X)` |

## 코사인 유사도
- 내적을 두 벡터의 크기로 나눈 값 → **크기는 무시하고 방향만 비교**

$$\cos\theta = \frac{\vec{a} \cdot \vec{b}}{\lvert \vec{a} \rvert \lvert \vec{b} \rvert}$$

| 값 | 의미 | 구매 데이터로 보면 |
|---|---|---|
| $1$ | 같은 방향 | 구매 비중이 같음 |
| $0$ | 수직 | 겹치는 상품 없음 |
| $-1$ | 반대 방향 | 구매량은 음수가 없어 나타나지 않음 (0~1 범위) |

```python
def cosine(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

from sklearn.metrics.pairwise import cosine_similarity
sim = cosine_similarity(M)  # M: 고객 × 상품 행렬 → 모든 고객 쌍의 유사도
```

| 지표 | 보는 것 | 크기 영향 |
|---|---|---|
| 내적 | 방향 + 크기 | 받음 |
| 코사인 유사도 | 방향 | 안 받음 → 길이가 제각각인 문서 비교에 적합 |
| 유클리드 거리 | 두 점 사이의 거리 | 받음 |

## 내적·유사도가 쓰이는 곳
- **임베딩 검색**: 텍스트·이미지를 벡터로 변환 → 질문 벡터와 코사인 유사도가 높은 문서 찾기 (RAG의 검색 원리)
- **추천**: 가장 비슷한 고객 찾기 → 그 고객이 산 상품 중 내가 안 산 것을 추천
- **딥러닝**: 완전연결층의 가중합(입력 · 가중치), 어텐션의 Query · Key

## 🔥 문제 & 해결
- **문제**: $\lvert \alpha \rvert$ 와 $\lvert \vec{a} \rvert$ 의 기호가 같아서 헷갈림
- **해결**: 안에 스칼라가 있으면 **절댓값**, 벡터가 있으면 **벡터의 크기**

- **문제**: $\lvert \vec{a} \rvert = \sqrt{2}$, $\lvert \vec{b} \rvert = 3$, $\vec{a} \cdot \vec{b} = 1$ 처럼 성분을 모를 때 $\lvert \vec{a} \pm \vec{b} \rvert$ 를 어떻게 구할까?
- **해결**: 제곱해서 내적으로 전개 → $\lvert \vec{a} \pm \vec{b} \rvert^2 = \lvert \vec{a} \rvert^2 \pm 2\vec{a} \cdot \vec{b} + \lvert \vec{b} \rvert^2$
  - 합: $2 + 2 + 9 = 13$ → $\sqrt{13}$ / 차: $2 - 2 + 9 = 9$ → $3$

- **문제**: 내적으로 비슷한 고객을 찾으면 취향보다 **많이 산 고객**이 상위에 오름
  - 예: 나 $(1, 2, 0)$, B $(2, 4, 0)$, C $(10, 1, 10)$ → 내적은 B 10 < C 12
- **해결**: 코사인 유사도로 비교 → B 1.00 > C 0.38, 구매 비중이 같은 B를 찾음

- **문제**: 나이(0~100)와 연봉(0~1억)처럼 범위가 다르면 값이 큰 특성이 거리 계산을 지배함
- **해결**: 열(특성)별로 표준화. 단위벡터 정규화는 한 샘플 안의 특성 비율이 그대로라 이 문제를 해결하지 못함
