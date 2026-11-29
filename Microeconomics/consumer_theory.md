# Consumer Theory

Duality, Compensation, and the Slutsky Equation

## 전체 구조도 (Overall Structure)

소비자 쌍대성은 효용극대화와 지출최소화를 연결한다. 가격변화에 따른 소득 보상과 보상수요를 도출하고, 가격효과를 대체효과와 소득효과로 분해한다. 아래 구조도는 이 논리적 연결을 정리한다.

| 선호에서 출발 | 효용극대화 | 지출최소화 |
| --- | --- | --- |
| 고정하는 변수 | 소득 $m$ | 목표 효용 $u$ |
| 최적값 | 간접효용 $v(p,m)$ | 지출 $e(p,u)$ |
| 최적 소비묶음 | 마셜 수요 $x(p,m)$ | 힉스 수요 $h(p,u)$ |
| 최적값에서 수요를 구하는 방법 | Roy의 항등식 | Shephard의 보조정리 |

가격을 고정하면 간접효용함수와 지출함수는 서로 역함수이다. 두 문제의 소득과 효용을 일치시키면 같은 소비묶음을 선택한다.

| 가격변화 이후 | Hicks | Slutsky |
| --- | --- | --- |
| 보상 후 소득 | $m^H=e(p^1,u^0)$ | $m^S=(p^1)^\top x^0$ |
| 보상수요 | $x^H=h(p^1,u^0)$ | $x^S=x(p^1,m^S)$ |
| 대체효과 | $x^H-x^0$ | $x^S-x^0$ |
| 소득효과 | $x^1-x^H$ | $x^1-x^S$ |
| 총가격효과 | $x^1-x^0$ | $x^1-x^0$ |

미소 가격변화에서 이 분해는 Slutsky 방정식으로 이어진다. 모든 재화의 보상 가격반응을 모은 Slutsky 행렬로 대칭성, 음의 준정부호성, 동차성과 수요의 적분가능성을 분석한다.

## Consumer Duality (소비자 쌍대성)

동일한 선호관계를 두 가지 최적화 문제로 표현한다. 이하에서는 양의 가격, 국소적 비포화성 및 필요한 해의 존재·유일성·미분 가능성을 전제로 한다.

### Utility Maximization

```math
v(p,m)=\max_{x\geq0}\{u(x):p^\top x\leq m\}.
```

최댓값은 간접효용함수 $v(p,m)$이며, 최적해는 Marshallian Demand $x(p,m)$이다. Roy's Identity로 수요를 복원한다.

```math
\boxed{x_i(p,m)=-\frac{v_{p_i}(p,m)}{v_m(p,m)}}
```

### Expenditure Minimization

```math
e(p,\bar u)=\min_{x\geq0}\{p^\top x:u(x)\geq\bar u\}.
```

최솟값은 지출함수 $e(p,\bar u)$이며, 최적해는 Hicksian Demand $h(p,\bar u)$이다. Shephard's Lemma에 의해

```math
\boxed{h_i(p,\bar u)=\frac{\partial e(p,\bar u)}{\partial p_i}}
```

### Inverse Relationship (역함수 관계)

가격 $p$를 고정하면 간접효용함수와 지출함수는 서로 역함수이다. $v_p(m):=v(p,m)$, $e_p(u):=e(p,u)$라고 하면 $e_p=v_p^{-1}$이다.

```math
m\xrightarrow{v(p,\cdot)}u\xrightarrow{e(p,\cdot)}m,\qquad u\xrightarrow{e(p,\cdot)}m\xrightarrow{v(p,\cdot)}u.
```

```math
\boxed{e(p,v(p,m))=m}\qquad\boxed{v(p,e(p,u))=u}
```

### Demand Identities

소득과 효용을 일치시키면 두 수요함수는 동일한 최적 소비묶음을 산출한다.

```math
\boxed{x(p,m)=h(p,v(p,m))}\qquad\boxed{h(p,u)=x(p,e(p,u))}
```

| 구분 | Marshallian Demand | Hicksian Demand |
| --- | --- | --- |
| 최적화 | 효용극대화 | 지출최소화 |
| 독립변수 | $(p,m)$ | $(p,u)$ |
| 고정 대상 | 명목소득 | 효용 |
| 가격반응 | 대체효과와 소득효과 | 대체효과 |
| 도출 방법 | Roy's Identity | Shephard's Lemma |

## Compensation and Compensated Demand

### 보상과 보상수요의 차이

**보상(Compensation)은 소득의 조정이고, 보상수요(Compensated Demand)는 조정된 소득에서 선택하는 최적 소비묶음이다.** 보상은 화폐 단위, 보상수요는 재화의 수량 단위로 측정한다.

```math
p^0\longrightarrow p^1\quad\longrightarrow\quad \Delta m^c=m^c-m^0\quad\longrightarrow\quad x^c=x(p^1,m^c).
```

### Hicks와 Slutsky의 그래프 비교

재화 1의 가격만 하락한다($p_1^1<p_1^0$). 재화 2의 가격과 실제 명목소득은 일정하다. 새로운 예산선은 완만해진다.

![힉스 보상 예산선은 최초 무차별곡선에 접한다](figures/consumer-theory-hicks.svg)

![슬러츠키 보상 예산선은 최초 소비점 A를 지난다](figures/consumer-theory-slutsky.svg)

회색은 최초 상태, 파랑과 주황은 각각 힉스와 슬러츠키 보상 상태, 녹색은 최종 상태이다. 점선은 보상 예산선이다.

$A$는 최초 소비점, $H$와 $S$는 각각 힉스 및 슬러츠키 보상수요, $C$는 최종 소비점이다. 두 보상 예산선의 기울기는 동일하지만 위치가 다르다.

## Compensation (보상)

최초 상태를 $x^0=x(p^0,m^0)$, $u^0=v(p^0,m^0)=u(x^0)$라 하자.

### Hicksian Compensation

새로운 가격에서 기존 효용을 유지하는 데 필요한 최소 소득을 구한다.

```math
\boxed{m^H=e(p^1,u^0)}\qquad\boxed{\Delta m^H=e(p^1,u^0)-m^0}
```

재화 1의 가격이 하락하면 기존 효용을 달성하는 최소 지출은 감소하거나 일정하게 유지된다. 따라서 소득 일부를 회수할 수 있다.

### Slutsky Compensation

새로운 가격에서 기존 소비묶음을 구입할 수 있도록 소득을 조정한다.

```math
\boxed{m^S=(p^1)^\top x^0}
```

최초 예산소진 $m^0=(p^0)^\top x^0$에 의해,

```math
\boxed{\Delta m^S=(p^1-p^0)^\top x^0=(\Delta p)^\top x^0}
```

재화 1의 가격만 변하면 $\Delta m^S=x_1^0\Delta p_1$이다. 효용함수 없이 기존 소비묶음과 가격변화만으로 보상액을 계산할 수 있다.

### 두 보상의 크기

```math
\boxed{m^H=e(p^1,u^0)\leq (p^1)^\top x^0=m^S}
```

기존 소비묶음은 목표 효용을 달성하는 하나의 가능한 묶음이지만 새로운 가격에서 지출을 최소화하는 묶음일 필요는 없기 때문이다.

## Compensated Demand (보상수요)

### Hicksian Compensated Demand

힉스 보상 후 소득을 Marshallian Demand에 대입하면 쌍대성에 의해

```math
\boxed{x^H=x(p^1,e(p^1,u^0))=h(p^1,u^0)}
```

이며 $u(x^H)=u(x^0)$이다. 따라서 힉스 보상수요는 지출최소화 문제에서 도출한 Hicksian Demand와 같다.

### Slutsky Compensated Demand

```math
\boxed{x^S=x(p^1,(p^1)^\top x^0)}
```

기존 묶음은 구매 가능하지만 반드시 선택되지는 않는다. 새로운 상대가격에서 다시 효용을 극대화하므로 $u(x^S)\geq u(x^0)$이다. 일반적으로 보상수요는 Hicksian Demand를 뜻하지만 유한한 가격변화에서는 두 보상수요를 구분한다.

## Substitution Effect and Income Effect

가격효과는 상대가격의 변화에 따른 대체효과와 구매력 변화에 따른 소득효과로 분해된다. 실제 최종 수요를 $x^1=x(p^1,m^0)$라 하자.

### Hicksian Decomposition

![힉스 보상 예산선은 최초 무차별곡선에 접한다](figures/consumer-theory-hicks.svg)

$A\to H$는 대체효과, $H\to C$는 소득효과이다.

```math
SE^H=x^H-x^0,\qquad IE^H=x^1-x^H.
```

```math
\boxed{x^1-x^0=(x^H-x^0)+(x^1-x^H)}
```

힉스 대체효과는 동일한 무차별곡선 위의 이동이다. 소득효과는 새로운 가격에서의 소득확장경로(ICC)를 따른다.

### Slutsky Decomposition

![슬러츠키 보상 예산선은 최초 소비점 A를 지난다](figures/consumer-theory-slutsky.svg)

$A\to S$는 대체효과, $S\to C$는 소득효과이다.

```math
SE^S=x^S-x^0,\qquad IE^S=x^1-x^S.
```

```math
\boxed{x^1-x^0=(x^S-x^0)+(x^1-x^S)}
```

보상 방식에 따라 각 효과의 크기는 다르지만 총가격효과는 같다.

```math
\boxed{TE=SE^H+IE^H=SE^S+IE^S}
```

## Slutsky Equation

### 두 보상 방식의 일차적 동등성

유한한 가격변화에서는 두 방식이 다르지만 최초 가격에서의 일계미분은 같다. Shephard's Lemma 및 쌍대성에 의해

```math
\mathrm{d} m^H=D_pe\,\mathrm{d} p=h^\top\mathrm{d} p=x^\top\mathrm{d} p=\mathrm{d} m^S.
```

이는 최초 최적점 주변에서 두 보상 방식이 일차적으로 일치한다는 의미이다.

### Slutsky Equation의 도출

쌍대성 항등식 $h_i(p,u)=x_i(p,e(p,u))$를 효용을 고정하여 가격 $p_j$에 대해 미분한다.

```math
\frac{\partial h_i}{\partial p_j}=\frac{\partial x_i}{\partial p_j}+\frac{\partial x_i}{\partial m}\frac{\partial e}{\partial p_j}.
```

Shephard's Lemma와 $u=v(p,m)$에서의 쌍대성에 의해 $e_{p_j}=h_j=x_j$이므로,

```math
\boxed{\underbrace{\frac{\partial x_i}{\partial p_j}}_{\text{Price Effect}}=\underbrace{\frac{\partial h_i}{\partial p_j}}_{\text{Substitution Effect}}-\underbrace{x_j\frac{\partial x_i}{\partial m}}_{\text{Income Effect Term}}}
```

### Own-Price Effect

$i=j$이면 보상 자기 가격효과는 비양수이다. 소득효과 항의 부호는 재화의 성격에 따라 달라진다.

| 재화 | 대체효과 | 소득효과 항 | 총 가격미분 |
| --- | --- | --- | --- |
| Normal | $\leq 0$ | $\leq 0$ | $\leq 0$ |
| Inferior | $\leq 0$ | $\geq 0$ | 불확정 |
| Giffen | $\leq 0$ | $\geq 0$ | $>0$ |

기펜재는 소득효과가 대체효과를 압도하는 열등재이다. 위 표는 가격에 대한 미분의 부호이며 가격 하락에 따른 소비량 변화 방향은 반대이다.

## Slutsky Matrix

### 정의와 각 원소의 의미

모든 재화의 보상 가격반응을 하나의 행렬에 모은 것이 Slutsky Matrix이다. 행은 수요가 반응하는 재화, 열은 가격이 변화하는 재화이다.

```math
\boxed{S=D_ph=\begin{bmatrix}h_{1,p_1}&h_{1,p_2}\\h_{2,p_1}&h_{2,p_2}\end{bmatrix}}
```

| 보상수요 | 가격 $p_1$ | 가격 $p_2$ |
| --- | --- | --- |
| $h_1$ | $S_{11}$ | $S_{12}$ |
| $h_2$ | $S_{21}$ | $S_{22}$ |

대각원소 $S_{11},S_{22}$는 자기 가격 대체효과, 비대각원소 $S_{12},S_{21}$은 교차 가격 대체효과이다. 예컨대 $S_{21}$은 재화 1의 가격이 변할 때 재화 2의 보상수요가 얼마나 변하는지 나타낸다. 일반적으로 $n$개 재화에서는 $S$가 $n\times n$ 행렬이다.

### Marshallian Demand를 이용한 표현

효용을 직접 관찰하기 어렵지만 Marshallian Demand를 추정하면 보상 가격반응을 계산할 수 있다.

```math
\boxed{S_{ij}=\frac{\partial x_i}{\partial p_j}+x_j\frac{\partial x_i}{\partial m}}
```

```math
\boxed{S=D_px+D_mx\,x^\top}
```

두 재화의 경우

```math
S=\begin{bmatrix}x_{1,p_1}&x_{1,p_2}\\x_{2,p_1}&x_{2,p_2}\end{bmatrix}+\begin{bmatrix}x_{1,m}\\x_{2,m}\end{bmatrix}\begin{bmatrix}x_1&x_2\end{bmatrix}.
```

첫 항은 대체효과와 소득효과를 포함하는 가격반응 행렬이며, 두 번째 항은 소득효과를 제거하기 위한 보정항이다.

### Rank-One Income Effect Correction

$D_mx$는 $n\times1$ 벡터이며 $x^\top$은 $1\times n$ 벡터이다. 외적의 계수는 최대 1이다.

```math
\operatorname{rank}(D_mx\,x^\top)\leq1,\qquad (D_mx\,x^\top)\mathrm{d} p=D_mx(x^\top\mathrm{d} p).
```

여러 가격변화가 하나의 소득 보상액 $x^\top\mathrm{d} p$로 집약되고, 여기에 소득반응 벡터를 곱하면 모든 재화의 보정항을 구한다.

### Expenditure Function과의 관계

```math
e(p,u)\xrightarrow{\text{Shephard}}h_i=\frac{\partial e}{\partial p_i}\xrightarrow{\text{Differentiation}}S_{ij}=\frac{\partial^2e}{\partial p_j\partial p_i}.
```

```math
\boxed{S=D_ph=D^2_{pp}e}
```

즉 Slutsky Matrix는 지출함수의 가격에 대한 Hessian이다.

## Properties of the Slutsky Matrix

### Symmetry (대칭성)

지출함수가 가격에 대해 두 번 연속 미분 가능하면 Young's Theorem에 의해 혼합편미분의 순서를 교환할 수 있다.

```math
S_{ij}=\frac{\partial^2e}{\partial p_j\partial p_i}=\frac{\partial^2e}{\partial p_i\partial p_j}=S_{ji}.
```

```math
\boxed{S=S^\top}
```

이는 교차 보상 가격반응이 동일하다는 의미이다. Marshallian 가격반응 자체는 대칭일 필요가 없다.

### Negative Semidefiniteness (음의 준정부호성)

효용을 고정하면 지출함수는 각 소비묶음의 선형 구매비용 $p^\top x$의 점별 최솟값이다. 선형함수들의 하위포락선은 오목하다.

```math
e(\theta p^a+(1-\theta)p^b,u)\geq\theta e(p^a,u)+(1-\theta)e(p^b,u).
```

![점선으로 표시한 선형 구매비용들의 하위포락선이 지출함수이다](figures/consumer-theory-envelope.svg)

따라서 두 번 미분 가능한 경우 Hessian은 음의 준정부호이다.

```math
\boxed{z^\top Sz\leq0\quad\forall z\in\mathbb{R}^n}
```

경제학적으로 가격변화와 보상수요 변화의 내적이 비양수라는 뜻이다. $\mathrm{d} h=S\mathrm{d} p$이므로

```math
\boxed{(\mathrm{d} p)^\top\mathrm{d} h=(\mathrm{d} p)^\top S\mathrm{d} p\leq0}.
```

모든 행렬 원소가 음수라는 뜻은 아니다. 일반적으로 교차 가격 대체효과는 양수 또는 음수일 수 있다.

### Nonpositive Own-Price Effect

재화 1의 가격만 변화하는 방향 $z=(a,0)^\top$을 선택하면 $z^\top Sz=S_{11}a^2\leq0$이다. 따라서

```math
\boxed{S_{ii}=\frac{\partial h_i}{\partial p_i}\leq0}.
```

힉스 수요곡선은 자기 가격에 대해 우상향할 수 없다.

![가격이 1에서 0.5로 하락하면 재화 1의 힉스 수요는 4에서 약 5.657로 증가한다](figures/consumer-theory-demand.svg)

### Homogeneity and Singularity

모든 가격을 동일 비율로 변화시키면 상대가격이 변하지 않으므로 $h(tp,u)=h(p,u)$ ($t>0$)이다. Euler's Theorem에 의해

```math
\sum_j p_j\frac{\partial h_i}{\partial p_j}=0,\qquad\boxed{Sp=0}.
```

$p\ne0$이므로 $\det S=0$, $\operatorname{rank}(S)\leq n-1$이다. 모든 가격이 비례적으로 변하는 방향에는 대체효과가 없기 때문에 음의 정부호가 아닌 음의 준정부호이다.

### 간단한 행렬 예시

```math
S=\begin{bmatrix}-2&2\\2&-2\end{bmatrix}.
```

대칭이며 대각성분은 $-2$이다. 임의의 $z=(a,b)^\top$에 대해

```math
z^\top Sz=-2a^2+4ab-2b^2=-2(a-b)^2\leq0.
```

$p=(1,1)^\top$이면 $Sp=0$이고 행렬식은 0이다. 고유값은 $0,-4$이므로 음의 준정부호이지만 음의 정부호는 아니다.

## Slutsky Matrix and Integrability

지금까지는 효용함수로부터 수요함수를 도출했다. 적분가능성 문제는 반대로 관찰된 수요함수로부터 그 행동과 일치하는 선호관계를 복원할 수 있는지 묻는다.

```math
u(x)\longrightarrow x(p,m)\qquad\text{vs.}\qquad x(p,m)\longrightarrow u(x).
```

수요의 비음수성, 예산소진, 0차 동차성과 적절한 정칙성 조건에 더해 Slutsky Matrix의 대칭성과 음의 준정부호성이 필요하다. 적절한 조건하에서 다음 편미분방정식을 풀어 지출함수를 복원한다.

```math
\boxed{\frac{\partial e(p,u)}{\partial p_i}=x_i(p,e(p,u))}
```

1. 관찰된 수요 $x(p,m)$에서 $S=D_px+D_mx\,x^\top$를 구성한다.
2. 대칭성과 음의 준정부호성을 확인한다.
3. 적분가능성 방정식을 풀어 지출함수 $e(p,u)$를 구한다.
4. 소득과 효용의 역함수 관계로 $v(p,m)$를 구하고 선호를 복원한다.

## Consumer Duality and Welfare Analysis

수요분석은 가격변화에 따른 소비량의 변화를 측정하고, 후생분석은 효용의 변화를 화폐로 측정한다. $u^0=v(p^0,m^0)$, $u^1=v(p^1,m^0)$로 정의하고 후생 증가가 양수가 되는 부호 관례를 사용한다.

### Compensating Variation (CV)

새로운 가격에서 기존 효용으로 돌아가기 위해 회수할 수 있는 소득이다.

```math
\boxed{CV=e(p^1,u^1)-e(p^1,u^0)=m^0-e(p^1,u^0)}
```

따라서 $CV=-\Delta m^H$이다.

### Equivalent Variation (EV)

기존 가격에서 새로운 효용을 달성하는 데 필요한 추가 소득이다.

```math
\boxed{EV=e(p^0,u^1)-e(p^0,u^0)=e(p^0,u^1)-m^0}
```

CV와 EV는 평가 기준 가격이 다르며, 둘 다 지출함수에 기반한다. EV는 Slutsky Compensation이 아니다.
**Reference:** Varian, H. R. (1992). *Microeconomic Analysis*, 3rd ed. W. W. Norton. Chapters 7--8.
