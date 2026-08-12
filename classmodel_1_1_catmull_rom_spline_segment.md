---

![Diagram](images/classmodel_1_1_catmull_rom_spline_segment__inherit__graph.jpg)
title: model::CatmullRomSplineSegment

---

# model::CatmullRomSplineSegment



 [More...](#detailed-description)


`#include <CatmullRomSplineSegment.h>`

Inherits from [model::ParametricCurve< CatmullRomSplineSegment< dim >, dim >](classmodel_1_1_parametric_curve)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CatmullRomSplineSegment](classmodel_1_1_catmull_rom_spline_segment#function-catmullromsplinesegment)**(const VectorDim & P0, const VectorDim & P1, const VectorDim & P2, const VectorDim & P3) |
| VectorDim | **[get_r](classmodel_1_1_catmull_rom_spline_segment#function-get-r)**(const double & u) const |
| VectorDim | **[get_ru](classmodel_1_1_catmull_rom_spline_segment#function-get-ru)**(const double & u) const |
| VectorDim | **[get_ruu](classmodel_1_1_catmull_rom_spline_segment#function-get-ruu)**(const double & u) const |

## Additional inherited members

**Public Functions inherited from [model::ParametricCurve< CatmullRomSplineSegment< dim >, dim >](classmodel_1_1_parametric_curve)**

|                | Name           |
| -------------- | -------------- |
| double | **[get_j](classmodel_1_1_parametric_curve#function-get-j)**(const double & u) const |
| double | **[get_jSquare](classmodel_1_1_parametric_curve#function-get-jsquare)**(const double & u) const |
| VectorDim | **[get_rl](classmodel_1_1_parametric_curve#function-get-rl)**(const double & u) const |
| double | **[get_ju](classmodel_1_1_parametric_curve#function-get-ju)**(const double & u) const |
| VectorDim | **[get_rll](classmodel_1_1_parametric_curve#function-get-rll)**(const double & u) const |
| double | **[get_kappa](classmodel_1_1_parametric_curve#function-get-kappa)**(const double & u) const<br>the scalar curvature  |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>double | **[arcLength](classmodel_1_1_parametric_curve#function-arclength)**() const |
| template <short unsigned int qOrder,template< short unsigned int, size_t > class QuadratureRule\> <br>VectorDim | **[rm](classmodel_1_1_parametric_curve#function-rm)**() const |
| VectorDim | **[rm_integrand](classmodel_1_1_parametric_curve#function-rm-integrand)**(const double & u) const |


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

Updated on 2026-08-12 at 16:21:11 +0000
