---

![Diagram](images/classmodel_1_1_linear_interpolant__inherit__graph.jpg)
title: model::LinearInterpolant

---

# model::LinearInterpolant






`#include <LinearInterpolant.h>`

Inherits from [model::InterpolantBase](classmodel_1_1_interpolant_base), std::map< double, double >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LinearInterpolant](classmodel_1_1_linear_interpolant#function-linearinterpolant)**(const [InterpolantBase::MatrixType](classmodel_1_1_interpolant_base#typedef-matrixtype) & data, const [ExtrapolationMethod](structmodel_1_1_extrapolation_method) & extrap =[ExtrapolationMethod](structmodel_1_1_extrapolation_method)()) |
| | **[LinearInterpolant](classmodel_1_1_linear_interpolant#function-linearinterpolant)**(const [InterpolantBase::MapType](classmodel_1_1_interpolant_base#typedef-maptype) & data, const [ExtrapolationMethod](structmodel_1_1_extrapolation_method) & extrap =[ExtrapolationMethod](structmodel_1_1_extrapolation_method)()) |

## Additional inherited members

**Public Types inherited from [model::InterpolantBase](classmodel_1_1_interpolant_base)**

|                | Name           |
| -------------- | -------------- |
| typedef std::map< double, double > | **[MapType](classmodel_1_1_interpolant_base#typedef-maptype)**  |
| typedef Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[MatrixType](classmodel_1_1_interpolant_base#typedef-matrixtype)**  |

**Public Functions inherited from [model::InterpolantBase](classmodel_1_1_interpolant_base)**

|                | Name           |
| -------------- | -------------- |
| | **[InterpolantBase](classmodel_1_1_interpolant_base#function-interpolantbase)**(const [MapType](classmodel_1_1_interpolant_base#typedef-maptype) & data, const [ExtrapolationMethod](structmodel_1_1_extrapolation_method) & extrap) |
| | **[InterpolantBase](classmodel_1_1_interpolant_base#function-interpolantbase)**(const [MatrixType](classmodel_1_1_interpolant_base#typedef-matrixtype) & data, const [ExtrapolationMethod](structmodel_1_1_extrapolation_method) & extrap) |
| virtual | **[~InterpolantBase](classmodel_1_1_interpolant_base#function-~interpolantbase)**() |
| double | **[xMin](classmodel_1_1_interpolant_base#function-xmin)**() const |
| double | **[xMax](classmodel_1_1_interpolant_base#function-xmax)**() const |
| double | **[operator()](classmodel_1_1_interpolant_base#function-operator())**(const double & x) const |
| double | **[f](classmodel_1_1_interpolant_base#function-f)**(const double & x) const |
| double | **[atPeriodic](classmodel_1_1_interpolant_base#function-atperiodic)**(const double & x, const double & xL, const double & xH) const |
| [MapType](classmodel_1_1_interpolant_base#typedef-maptype) & | **[map](classmodel_1_1_interpolant_base#function-map)**() |
| const [MapType](classmodel_1_1_interpolant_base#typedef-maptype) & | **[map](classmodel_1_1_interpolant_base#function-map)**() const |

**Public Attributes inherited from [model::InterpolantBase](classmodel_1_1_interpolant_base)**

|                | Name           |
| -------------- | -------------- |
| [ExtrapolationMethod](structmodel_1_1_extrapolation_method) | **[extrapolation](classmodel_1_1_interpolant_base#variable-extrapolation)**  |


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

Updated on 2026-08-28 at 17:55:27 +0000
