---
title: "obtuse almost-equiangular sets"
author: "Christine Bachoc &emsp;  Bram Bekker &emsp;  Philippe Moustrou &emsp;  Fernando Mário de Oliveira"
format:
    revealjs:
        incremental: true
        theme: custom.scss
        width: 1920
        height: 1080
        margin: 0.1

        minScale: 0.2
        maxScale: 2.0
---

# almost-equiangular sets {background-image=./Figures/examples.svg background-size="contain" background-repeat="no-repeat" background-position="center right 10%"}

---

##  {background-image=./Figures/examples.svg background-size="contain" background-repeat="no-repeat" background-position="center right 10%" background-opacity="1"}

<br> <br>

::: columns :::::::::::::

::: {.column width="60%"}

$t \in \mathbb{R}$

::: {.statement}

A subset $S$ of $S^{n-1}$ is $t$-almost equiangular if for all distinct $x$, $y$, $z \in S$ we have $t \in \{x^{\mathrm{T}} y,  y^{\mathrm{T}} z, x^{\mathrm{T}} z \}$

:::

<br> <br>

::: {.fragment}

For $t \leq 0$:

- What is the maximum size $\alpha(n,t)$ of a $t$-almost-equiangular set on $S^{n-1}$?
- What do maximum almost-equidistant sets look like?

:::

:::

::::::::::::::::::::::::


# the $3$-point bound {background-image=./Figures/examples.svg background-size="contain" background-repeat="no-repeat" background-position="center right 10%"}

---

## {background-image=./Figures/examples.svg background-size="contain" background-repeat="no-repeat" background-position="center right 10%" background-opacity="0.4"}

<br>

::: columns ::::::::::::::::::::::::::::::::::::::::::::::::::::::

::: {.column width="60%"}

For $S$ a $t$-almost-equiangular set:
$$
    \mu = \sum_{x,\, y,\, z\, \in\, S \cup \{\emptyset\}} \delta_{x} \otimes \delta_{y} \otimes \delta_{z}
$$

so that $\mu(\Delta) = |S|$

<br>

::: {.fragment .statement style="padding-left:3vw;"}


Maximize $\mu(\Delta)$ where $\mu$ is a Radon measure on $\big(S^{n-1}\cup \{\emptyset\}\big)^3$ such that:

- $\mu(E) = 0$ if $E$ is not $t$-almost equiangular
- $\mu(\emptyset, \emptyset, \emptyset) = 1$
- $\mu$ is positive semidefinite in some sense
- $\mu(E)$ only depends on $\{\, x \cup y \cup z : (x,y,z) \in E\, \}$

:::

:::

:::

---

## {background-image=./Figures/examples.svg background-size="contain" background-repeat="no-repeat" background-position="center right 10%" background-opacity="0.4"}



::: {.thmbox style="border-top: 6px solid rgb(125, 167, 182);"}

::: {.textbox}

If $t \in [-1, 0]$ and $n \geq 3$, then

$$
    \alpha(n,t) \leq {\bigg \lfloor}\frac{n(1-t)^2}{2(nt^2+1)}p^2{\bigg \rfloor}
$$

where

$$
    p = \frac{8n^2t^4(2n-1) - 9n^2t^3(n-1) + (2nt^2 -3t + 4)(7n+1)}{2(1-t)(1+7n - 2n^2t^3(2n-1))}
$$


<br>

::: {.fragment}

Asymptotically:
$$
    \alpha(n,t) \leq {\bigg \lfloor} \frac{(9-16t)^2}{128t^2}{\bigg \rfloor}
$$

:::

:::

:::


---

##  {background-image="./Figures/plot_bounds.svg" background-size="contain" background-position="center left 30%"}


# global optimality and uniqueness {background-image=./Figures/examples.svg background-size="contain" background-repeat="no-repeat" background-position="center right 10%"}

---

## {background-image=./Figures/examples.svg background-size="contain" background-repeat="no-repeat" background-position="center right 10%" background-opacity="0.4"}

<br> <br>

::: {.thmbox style="width:85vw"} :::::::::::
::: {.titlebox}
Theorem
:::
::: {.textbox}
The maximum obtuse almost-equiangular subsets (up to orthogonal transformations) of $S^{n-1}$ are in bijection with the $2(n+1) \times 2(n+1)$ symmetric, orthogonal matrices $O$ such that

::: {.nonincremental}
- $Oe=e$;

- $O_{ii}=0$ for all $i$;

- $O_{ij}O_{jk}O_{ki}=0$ for all $i$, $j$, and $k$.
:::

:::
:::::::::::::::::::::::::::::::::::::::::::::::

<br>

::: {.fragment}

::: {.thmbox style="width:85vw"} :::::::::::

::: {.titlebox}
Theorem
:::

::: {.textbox}
If $2 \leq n \leq 5$, then any maximum $(-1/n)$-almost-equiangular set on $S^{n-1}$ is a double regular $n$-simplex
:::

:::::::::::::::::::::::::::::::::::::::::::::::

:::


# dimension $2$ and $3$ {background-image=./Figures/examples.svg background-size="contain" background-repeat="no-repeat" background-position="center right 10%"}


##  {background-image=./Figures/graphn2n3.svg background-size="70%"}
