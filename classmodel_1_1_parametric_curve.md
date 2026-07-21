---
title: model::ParametricCurve
summary: Class template that computes tangent, curvature and torsion of a parametric curve $\mathbf{r}(u)$ in arbitrary dimension. 

---

# model::ParametricCurve



Class template that computes tangent, curvature and torsion of a parametric curve \(\mathbf{r}(u)\) in arbitrary dimension.  [More...](#detailed-description)


`#include <ParametricCurve.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| double | **[get_j](Classes/classmodel_1_1_parametric_curve.md#function-get-j)**(const double & u) const |
| double | **[get_jSquare](Classes/classmodel_1_1_parametric_curve.md#function-get-jsquare)**(const double & u) const |
| VectorDim | **[get_rl](Classes/classmodel_1_1_parametric_curve.md#function-get-rl)**(const double & u) const |
| double | **[get_ju](Classes/classmodel_1_1_parametric_curve.md#function-get-ju)**(const double & u) const |
| VectorDim | **[get_rll](Classes/classmodel_1_1_parametric_curve.md#function-get-rll)**(const double & u) const |
| double | **[get_kappa](Classes/classmodel_1_1_parametric_curve.md#function-get-kappa)**(const double & u) const<br>the scalar curvature  |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>double | **[arcLength](Classes/classmodel_1_1_parametric_curve.md#function-arclength)**() const |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>VectorDim | **[rm](Classes/classmodel_1_1_parametric_curve.md#function-rm)**() const |
| VectorDim | **[rm_integrand](Classes/classmodel_1_1_parametric_curve.md#function-rm-integrand)**(const double & u) const |

## Detailed Description

```cpp
template <typename Derived ,
short unsigned int dim>
class model::ParametricCurve;
```

Class template that computes tangent, curvature and torsion of a parametric curve \(\mathbf{r}(u)\) in arbitrary dimension. 

Let \(u\in[0,1]\) and \(\mathbf{r}(u): [0,1]\rightarrow \mathbb{R}^d\) a parametric curve. The first derivative \(\mathbf{r}_{,u}\) with respect to the parameter \(u\) represents the (non unitary) parametric tangent to the curve. The arc length \(l\) along the curve can be calculated as: of the parameter \(u\) at each time \(t\): \[ l(u)=\int_0^u\sqrt{\mathbf{r}_{,v}\cdot\mathbf{r}_{,v}}dv \] The length of the curve is therefore: \[ L=\int_0^1\sqrt{\mathbf{r}_{,u}\cdot\mathbf{r}_{,u}}du \] The kernel of the integral above represents the jacobian of the transformation between \( u \) and \( l \): \[ \begin{eqnarray} J&=\frac{d l}{d u}=\sqrt{\mathbf{r}_{,u}\cdot\mathbf{r}_{,u}} \\ J_{,u}&=\frac{\mathbf{r}_{,u}\cdot\mathbf{r}_{,uu}}{J}\\ J_{,uu}&=\frac{\mathbf{r}_{,uu}\cdot\mathbf{r}_{,uu}+\mathbf{r}_{,u}\cdot\mathbf{r}_{uuu}-J^2_{,u}}{J} \end{eqnarray} \] Derivatives with respect to the arc length are obtained by chain rule: \[ \begin{eqnarray} \mathbf{r}_{,l}&=\frac{\mathbf{r}_{,u}}{J}\\ \mathbf{r}_{,ll}&=\frac{\mathbf{r}_{,uu}}{J^2}-J_{,u}\frac{\mathbf{r}_{,u}}{J^3}\\ \mathbf{r}_{,lll}&=\frac{\mathbf{r}_{,uuu}}{J^3}-\frac{\mathbf{r}_{,u}J_{,uu}}{J^4}-3\frac{J_{,u}}{J^2}\left(\frac{\mathbf{r}_{,uu}}{J^2}-J_{,u}\frac{\mathbf{r}_{,u}}{J^3}\right) \end{eqnarray} \] In matrix form \[ \left[ \begin{array}{c} \mathbf{r}\\ \mathbf{r}_{,u}\\ \mathbf{r}_{,uu}\\ \end{array}\right]= \left[ \begin{array}{ccc} 1&0&0\\ 0&J&0\\ 0&J_{,u}&J^2 \end{array}\right] \left[ \begin{array}{c} \mathbf{r}\\ \mathbf{r}_{,l}\\ \mathbf{r}_{,ll}\\ \end{array}\right] \]

Notice that tangent and curvature are orthogonal: \[ \mathbf{r}_{,l}\cdot\mathbf{r}_{,ll}=\frac{1}{J^3}\left(\mathbf{r}_{u}\cdot\mathbf{r}_{,uu}-J_{,u}\frac{\mathbf{r}_{,u}\cdot\mathbf{r}_{,u}}{J}\right)= \frac{1}{J^3}\left(\mathbf{r}_{u}\cdot\mathbf{r}_{,uu}-\frac{\mathbf{r}_{,u}\cdot\mathbf{r}_{,uu}}{J}\frac{J^2}{J}\right)=0 \]

The Frenet-Serret frame (TNB) frame is defined as: \[ \begin{eqnarray} \hat{\mathbf{t}}&=\mathbf{r}_{,l}&\text{tangent unit vector}\\ \hat{\mathbf{n}}&=\frac{\mathbf{r}_{,ll}}{\left|\mathbf{r}_{,ll}\right|}=\frac{\mathbf{r}_{,ll}}{\kappa}&\text{principal unit normal}\\ \hat{\mathbf{b}}&=\hat{\mathbf{t}}\times\hat{\mathbf{n}}=\frac{\mathbf{r}_{,u}\times\mathbf{r}_{,uu}}{J^3\kappa}&\text{binormal unit vector}\\ \end{eqnarray} \] The curvature \[ \kappa=\left|\mathbf{r}_{,ll}\right| = \frac{1}{J^2}\sqrt{\left|\mathbf{r}_{,uu}\right|^2-J_{,u}^2} \]\[ \begin{eqnarray} \kappa_{,u}&= -2\frac{J_{,u}}{J^3}\sqrt{\left|\mathbf{r}_{,uu}\right|^2-J_{,u}^2}+\frac{1}{J^2}\frac{\mathbf{r}_{,uu}\cdot\mathbf{r}_{uuu}-J_{,u}J_{,uu}}{\sqrt{\left|\mathbf{r}_{,uu}\right|^2-J_{,u}^2}}\\ &=-2\frac{J_{,u}}{J}\kappa+\frac{\mathbf{r}_{,uu}\cdot\mathbf{r}_{uuu}-J_{,u}J_{,uu}}{J^4\kappa} \end{eqnarray} \] Torsion measures the deviation from a planar curve: \[ \tau=\frac{\mathbf{r}_{,u}\cdot\left(\mathbf{r}_{uu}\times\mathbf{r}_{uuu}\right)}{J^6\kappa^2} \]

## Public Functions Documentation

### function get_j

```cpp
inline double get_j(
    const double & u
) const
```


The jacobian of the transformation r(u)->r(l): \[ J=\frac{d l}{d u}=\sqrt{\mathbf{r}_{,u}\cdot\mathbf{r}_{,u}} \]


### function get_jSquare

```cpp
inline double get_jSquare(
    const double & u
) const
```


### function get_rl

```cpp
inline VectorDim get_rl(
    const double & u
) const
```


### function get_ju

```cpp
inline double get_ju(
    const double & u
) const
```


The first derivative of the jacobian: \[ J_{,u}=\frac{\mathbf{r}_{,u}\cdot\mathbf{r}_{,uu}}{J} \]


### function get_rll

```cpp
inline VectorDim get_rll(
    const double & u
) const
```


The curvature vector at u: \[ \mathbf{r}_{,ll}=\frac{\mathbf{r}_{,uu}}{J^2}-J_{,u}\frac{\mathbf{r}_{,u}}{J^3} \]


### function get_kappa

```cpp
inline double get_kappa(
    const double & u
) const
```

the scalar curvature 

The scalar curvature at u: \[ \kappa=\left|\mathbf{r}_{,ll}\right| \]


### function arcLength

```cpp
template <short unsigned int qOrder,
template< short unsigned int, size_t > class QuadratureRule>
inline double arcLength() const
```


### function rm

```cpp
template <short unsigned int qOrder,
template< short unsigned int, size_t > class QuadratureRule>
inline VectorDim rm() const
```


### function rm_integrand

```cpp
inline VectorDim rm_integrand(
    const double & u
) const
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000