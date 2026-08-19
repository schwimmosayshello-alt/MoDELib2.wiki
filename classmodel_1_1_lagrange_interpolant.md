---

![Diagram](images/classmodel_1_1_lagrange_interpolant__inherit__graph.jpg)
title: model::LagrangeInterpolant

---

# model::LagrangeInterpolant






`#include <LagrangeInterpolant.h>`

Inherits from [model::InterpolantBase](classmodel_1_1_interpolant_base), std::map< double, double >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LagrangeInterpolant](classmodel_1_1_lagrange_interpolant#function-lagrangeinterpolant)**(const [InterpolantBase::MatrixType](classmodel_1_1_interpolant_base#typedef-matrixtype) & data, const [ExtrapolationMethod](structmodel_1_1_extrapolation_method) & extrap =[ExtrapolationMethod](structmodel_1_1_extrapolation_method)()) |
| | **[LagrangeInterpolant](classmodel_1_1_lagrange_interpolant#function-lagrangeinterpolant)**(const [InterpolantBase::MapType](classmodel_1_1_interpolant_base#typedef-maptype) & data, const [ExtrapolationMethod](structmodel_1_1_extrapolation_method) & extrap =[ExtrapolationMethod](structmodel_1_1_extrapolation_method)()) |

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

### function LagrangeInterpolant

```cpp
LagrangeInterpolant(
    const InterpolantBase::MatrixType & data,
    const ExtrapolationMethod & extrap =ExtrapolationMethod()
)
```


### function LagrangeInterpolant

```cpp
LagrangeInterpolant(
    const InterpolantBase::MapType & data,
    const ExtrapolationMethod & extrap =ExtrapolationMethod()
)
```


-------------------------------

Updated on 2026-08-19 at 15:33:35 +0000
