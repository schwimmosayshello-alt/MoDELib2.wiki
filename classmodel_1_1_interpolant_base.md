---
title: model::InterpolantBase

---

# model::InterpolantBase






`#include <InterpolantBase.h>`

Inherits from std::map< double, double >

Inherited by [model::LagrangeInterpolant](Classes/classmodel_1_1_lagrange_interpolant.md), [model::LinearInterpolant](Classes/classmodel_1_1_linear_interpolant.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< double, double > | **[MapType](Classes/classmodel_1_1_interpolant_base.md#typedef-maptype)**  |
| typedef Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[MatrixType](Classes/classmodel_1_1_interpolant_base.md#typedef-matrixtype)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExtrapolationMethod](Classes/structmodel_1_1_extrapolation_method.md) | **[extrapolation](Classes/classmodel_1_1_interpolant_base.md#variable-extrapolation)**  |

## Public Types Documentation

### typedef MapType

```cpp
typedef std::map<double,double> model::InterpolantBase::MapType;
```


### typedef MatrixType

```cpp
typedef Eigen::Matrix<double,Eigen::Dynamic,2> model::InterpolantBase::MatrixType;
```


## Public Functions Documentation

### function InterpolantBase

```cpp
InterpolantBase(
    const MapType & data,
    const ExtrapolationMethod & extrap
)
```


Constructure reads data abd initializes dataMap.


### function InterpolantBase

```cpp
InterpolantBase(
    const MatrixType & data,
    const ExtrapolationMethod & extrap
)
```


### function ~InterpolantBase

```cpp
virtual ~InterpolantBase()
```


### function xMin

```cpp
double xMin() const
```


### function xMax

```cpp
double xMax() const
```


### function operator()

```cpp
double operator()(
    const double & x
) const
```


### function f

```cpp
double f(
    const double & x
) const
```


### function atPeriodic

```cpp
double atPeriodic(
    const double & x,
    const double & xL,
    const double & xH
) const
```


### function map

```cpp
MapType & map()
```


### function map

```cpp
const MapType & map() const
```


## Public Attributes Documentation

### variable extrapolation

```cpp
ExtrapolationMethod extrapolation;
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000