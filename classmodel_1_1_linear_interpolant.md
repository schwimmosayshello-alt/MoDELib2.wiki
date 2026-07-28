---
title: model::LinearInterpolant

---

# model::LinearInterpolant






`#include <LinearInterpolant.h>`

Inherits from [model::InterpolantBase](Classes/classmodel_1_1_interpolant_base.md), std::map< double, double >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearInterpolant](Classes/classmodel_1_1_linear_interpolant.md#function-linearinterpolant)**(const [InterpolantBase::MatrixType](Classes/classmodel_1_1_interpolant_base.md#typedef-matrixtype) & data, const [ExtrapolationMethod](Classes/structmodel_1_1_extrapolation_method.md) & extrap =[ExtrapolationMethod](Classes/structmodel_1_1_extrapolation_method.md)()) |
| | **[LinearInterpolant](Classes/classmodel_1_1_linear_interpolant.md#function-linearinterpolant)**(const [InterpolantBase::MapType](Classes/classmodel_1_1_interpolant_base.md#typedef-maptype) & data, const [ExtrapolationMethod](Classes/structmodel_1_1_extrapolation_method.md) & extrap =[ExtrapolationMethod](Classes/structmodel_1_1_extrapolation_method.md)()) |

## Additional inherited members

**Public Types inherited from [model::InterpolantBase](Classes/classmodel_1_1_interpolant_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< double, double > | **[MapType](Classes/classmodel_1_1_interpolant_base.md#typedef-maptype)**  |
| typedef Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[MatrixType](Classes/classmodel_1_1_interpolant_base.md#typedef-matrixtype)**  |

**Public Functions inherited from [model::InterpolantBase](Classes/classmodel_1_1_interpolant_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[InterpolantBase](Classes/classmodel_1_1_interpolant_base.md#function-interpolantbase)**(const [MapType](Classes/classmodel_1_1_interpolant_base.md#typedef-maptype) & data, const [ExtrapolationMethod](Classes/structmodel_1_1_extrapolation_method.md) & extrap) |
| | **[InterpolantBase](Classes/classmodel_1_1_interpolant_base.md#function-interpolantbase)**(const [MatrixType](Classes/classmodel_1_1_interpolant_base.md#typedef-matrixtype) & data, const [ExtrapolationMethod](Classes/structmodel_1_1_extrapolation_method.md) & extrap) |
| virtual | **[~InterpolantBase](Classes/classmodel_1_1_interpolant_base.md#function-~interpolantbase)**() |
| double | **[xMin](Classes/classmodel_1_1_interpolant_base.md#function-xmin)**() const |
| double | **[xMax](Classes/classmodel_1_1_interpolant_base.md#function-xmax)**() const |
| double | **[operator()](Classes/classmodel_1_1_interpolant_base.md#function-operator())**(const double & x) const |
| double | **[f](Classes/classmodel_1_1_interpolant_base.md#function-f)**(const double & x) const |
| double | **[atPeriodic](Classes/classmodel_1_1_interpolant_base.md#function-atperiodic)**(const double & x, const double & xL, const double & xH) const |
| [MapType](Classes/classmodel_1_1_interpolant_base.md#typedef-maptype) & | **[map](Classes/classmodel_1_1_interpolant_base.md#function-map)**() |
| const [MapType](Classes/classmodel_1_1_interpolant_base.md#typedef-maptype) & | **[map](Classes/classmodel_1_1_interpolant_base.md#function-map)**() const |

**Public Attributes inherited from [model::InterpolantBase](Classes/classmodel_1_1_interpolant_base.md)**

|                | Name           |
| -------------- | -------------- |
| [ExtrapolationMethod](Classes/structmodel_1_1_extrapolation_method.md) | **[extrapolation](Classes/classmodel_1_1_interpolant_base.md#variable-extrapolation)**  |


## Public Functions Documentation

### function LinearInterpolant

```cpp
LinearInterpolant(
    const InterpolantBase::MatrixType & data,
    const ExtrapolationMethod & extrap =ExtrapolationMethod()
)
```


### function LinearInterpolant

```cpp
LinearInterpolant(
    const InterpolantBase::MapType & data,
    const ExtrapolationMethod & extrap =ExtrapolationMethod()
)
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000