---
title: model::Coeff2Hermite
summary: Class template that performs the transformation between the polynomial coefficient matrix $ \mathbf{C}=\left[\mathbf{c}_0\ \mathbf{c}_1\ \ldots \ \mathbf{c}_P\right]$ and the Hermite coefficient matrix $ \mathbf{H}=\left[\mathbf{r}(0),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(0),\ \mathbf{r}(1),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(1)\right]$ of a spline $\mathbf{r}(u)=\sum_{i=0}^P\mathbf{c}_it^i$ of odd degree $P$, parametrized in $[0\ 1]$. 

---

# model::Coeff2Hermite



Class template that performs the transformation between the polynomial coefficient matrix \( \mathbf{C}=\left[\mathbf{c}_0\ \mathbf{c}_1\ \ldots \ \mathbf{c}_P\right]\) and the [Hermite]() coefficient matrix \( \mathbf{H}=\left[\mathbf{r}(0),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(0),\ \mathbf{r}(1),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(1)\right]\) of a spline \(\mathbf{r}(u)=\sum_{i=0}^P\mathbf{c}_it^i\) of odd degree \(P\), parametrized in \([0\ 1]\).  [More...](#detailed-description)


`#include <Coeff2Hermite.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <short unsigned int dim\> <br>Eigen::Matrix< double, dim, polyCoeff > | **[c2h](Classes/classmodel_1_1_coeff2_hermite.md#function-c2h)**(const Eigen::Matrix< double, dim, polyCoeff > & C) |
| template <short unsigned int dim\> <br>Eigen::Matrix< double, dim, polyCoeff > | **[h2c](Classes/classmodel_1_1_coeff2_hermite.md#function-h2c)**(const Eigen::Matrix< double, dim, polyCoeff > & H) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, polyDegree+1, polyDegree+1 > | **[C2H](Classes/classmodel_1_1_coeff2_hermite.md#variable-c2h)**  |
| const Eigen::Matrix< double, polyDegree+1, polyDegree+1 > | **[C2HT](Classes/classmodel_1_1_coeff2_hermite.md#variable-c2ht)**  |
| const Eigen::Matrix< double, polyDegree+1, polyDegree+1 > | **[H2C](Classes/classmodel_1_1_coeff2_hermite.md#variable-h2c)**  |
| const Eigen::Matrix< double, polyDegree+1, polyDegree+1 > | **[H2CT](Classes/classmodel_1_1_coeff2_hermite.md#variable-h2ct)**  |

## Detailed Description

```cpp
template <short unsigned int polyDegree>
class model::Coeff2Hermite;
```

Class template that performs the transformation between the polynomial coefficient matrix \( \mathbf{C}=\left[\mathbf{c}_0\ \mathbf{c}_1\ \ldots \ \mathbf{c}_P\right]\) and the [Hermite]() coefficient matrix \( \mathbf{H}=\left[\mathbf{r}(0),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(0),\ \mathbf{r}(1),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(1)\right]\) of a spline \(\mathbf{r}(u)=\sum_{i=0}^P\mathbf{c}_it^i\) of odd degree \(P\), parametrized in \([0\ 1]\). 

Consider the spline: [ \mathbf{r}(u)=\sum_{i=0}^P\mathbf{c}_it^i ] where \(t\in[0,1]\) and P is odd. The matrix \[ \left[\mathbf{c}_0\ \mathbf{c}_1\ \ldots \ \mathbf{c}_P\right] \] is the coefficient matrix of the spline, while the matrix \[ \mathbf{H}=\left[\mathbf{r}(0),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(0),\ \mathbf{r}(1),\ \ldots \frac{d^\frac{P-1}{2}\mathbf{r}}{dt^\frac{P-1}{2}}(1)\right] \] is the [Hermite](Classes/structmodel_1_1_hermite.md) matrix of the spline. We now seek a relationship between the two. \[ \frac{d^n\mathbf{r}}{dt^n}=\sum_{i=0}^P \underbrace{i(i-1)\ldots(i-n+1)}_{n\ terms} \mathbf{c}_it^{i-n} \] Since only terms having \(i-n+1>0\) survive in the sum, that is \(i\ge n\) then we obtain: \[ \frac{d^n\mathbf{r}}{dt^n}=\sum_{i=n}^P \frac{i!}{(i-n)!} \mathbf{c}_it^{i-n} \] Letting \(t=0\) and \(t=1\), one finds that the [Hermite](Classes/structmodel_1_1_hermite.md) coefficients of order n (n=0...(P-1)/2) are: \[ \frac{d^n\mathbf{r}}{dt^n}(0)=\sum_{i=n}^P \frac{i!}{(i-n)!} \mathbf{c}_i0^{i-n}=n!\mathbf{c}_n \]\[ \frac{d^n\mathbf{r}}{dt^n}(1)=\sum_{i=n}^P \frac{i!}{(i-n)!} \mathbf{c}_i1^{i-n}=\sum_{i=n}^P \frac{i!}{(i-n)!} \mathbf{c}_i \] In matrix form this reads: \[ \underbrace{\left[\begin{array}{l} {d^0\mathbf{r}}/{dt^0}(0)\\ {d^1\mathbf{r}}/{dt^1}(0)\\ {d^2\mathbf{r}}/{dt^2}(0)\\ \vdots\\ {d^0\mathbf{r}}/{dt^0}(1)\\ {d^1\mathbf{r}}/{dt^1}(1)\\ {d^2\mathbf{r}}/{dt^2}(1)\\ \vdots\\ \end{array}\right]}_{\mathbf{H}^T}= \left[\begin{array}{cccc} 0!& 0 & 0 & \ldots\\ 0 & 1! & 0 & \ldots\\ 0 & 0 & 2! & \ldots\\ \vdots & \vdots & \vdots & \ddots\\ \frac{0!}{(0-0)!}& \frac{1!}{(1-0)!} & \frac{2!}{(2-0)!} & \ldots\\ 0& \frac{1!}{(1-1)!} & \frac{2!}{(2-1)!} & \ldots\\ 0& 0 & \frac{2!}{(2-2)!} & \ldots\\ \vdots & \vdots & \vdots & \ddots\\ \end{array}\right] \underbrace{\left[\begin{array}{l} \mathbf{c}_0\\ \mathbf{c}_1\\ \mathbf{c}_2\\ \vdots\\ \end{array}\right]}_{\mathbf{C}^T} \] For a linear spline (P=1, n=0) we find: \[ \mathbf{H}=\left[\mathbf{c}_0,\ \mathbf{c}_0+\mathbf{c}_1\right] \]\[ \mathbf{C}=\left[\mathbf{h}_0,\ \mathbf{h}_1-\mathbf{h}_0\right] \] For a cubic spline (P=3, n=0,1) we find: \[ \mathbf{H}=\left[\mathbf{c}_0,\ \mathbf{c}_1,\ \mathbf{c}_0+\mathbf{c}_1+\mathbf{c}_2+\mathbf{c}_3,\ \mathbf{c}_1+2\mathbf{c}_2+3\mathbf{c}_3\right] \]\[ \mathbf{C}=\left[\mathbf{h}_0,\ \mathbf{h}_1,\ -3\mathbf{h}_0-2\mathbf{h}_1+3\mathbf{h}_2-\mathbf{h}_3,\ 2\mathbf{h}_0+\mathbf{h}_1-2\mathbf{h}_2+\mathbf{h}_3\right] \]

## Public Functions Documentation

### function c2h

```cpp
template <short unsigned int dim>
static inline Eigen::Matrix< double, dim, polyCoeff > c2h(
    const Eigen::Matrix< double, dim, polyCoeff > & C
)
```


The [Hermite](Classes/structmodel_1_1_hermite.md) matrix corresponding to the polynomial coefficients [C](Classes/class_c.md) (coefficients in columns)


### function h2c

```cpp
template <short unsigned int dim>
static inline Eigen::Matrix< double, dim, polyCoeff > h2c(
    const Eigen::Matrix< double, dim, polyCoeff > & H
)
```


The [Hermite](Classes/structmodel_1_1_hermite.md) matrix corresponding to the polynomial coefficients [C](Classes/class_c.md) (coefficients in columns)


## Public Attributes Documentation

### variable C2H

```cpp
static const Eigen::Matrix< double, polyDegree+1, polyDegree+1 > C2H =Coeff2Hermite<polyDegree>::get_C2H();
```


### variable C2HT

```cpp
static const Eigen::Matrix< double, polyDegree+1, polyDegree+1 > C2HT =Coeff2Hermite<polyDegree>::get_C2H().transpose();
```


### variable H2C

```cpp
static const Eigen::Matrix< double, polyDegree+1, polyDegree+1 > H2C =Coeff2Hermite<polyDegree>::get_C2H().inverse();
```


### variable H2CT

```cpp
static const Eigen::Matrix< double, polyDegree+1, polyDegree+1 > H2CT =Coeff2Hermite<polyDegree>::get_C2H().inverse().transpose();
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000