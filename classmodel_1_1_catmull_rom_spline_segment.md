---
title: model::CatmullRomSplineSegment

---

# model::CatmullRomSplineSegment



 [More...](#detailed-description)


`#include <CatmullRomSplineSegment.h>`

Inherits from [model::ParametricCurve< CatmullRomSplineSegment< dim >, dim >](Classes/classmodel_1_1_parametric_curve.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CatmullRomSplineSegment](Classes/classmodel_1_1_catmull_rom_spline_segment.md#function-catmullromsplinesegment)**(const VectorDim & P0, const VectorDim & P1, const VectorDim & P2, const VectorDim & P3) |
| VectorDim | **[get_r](Classes/classmodel_1_1_catmull_rom_spline_segment.md#function-get-r)**(const double & u) const |
| VectorDim | **[get_ru](Classes/classmodel_1_1_catmull_rom_spline_segment.md#function-get-ru)**(const double & u) const |
| VectorDim | **[get_ruu](Classes/classmodel_1_1_catmull_rom_spline_segment.md#function-get-ruu)**(const double & u) const |

## Additional inherited members

**Public Functions inherited from [model::ParametricCurve< CatmullRomSplineSegment< dim >, dim >](Classes/classmodel_1_1_parametric_curve.md)**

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
template <int dim>
class model::CatmullRomSplineSegment;
```

## Public Functions Documentation

### function CatmullRomSplineSegment

```cpp
inline CatmullRomSplineSegment(
    const VectorDim & P0,
    const VectorDim & P1,
    const VectorDim & P2,
    const VectorDim & P3
)
```


### function get_r

```cpp
inline VectorDim get_r(
    const double & u
) const
```


### function get_ru

```cpp
inline VectorDim get_ru(
    const double & u
) const
```


### function get_ruu

```cpp
inline VectorDim get_ruu(
    const double & u
) const
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000