---

![Diagram](images/classmodel_1_1_interpolant_base__inherit__graph.jpg)
title: model::InterpolantBase

---

# model::InterpolantBase






`#include <InterpolantBase.h>`

Inherits from std::map< double, double >

Inherited by [model::LagrangeInterpolant](classmodel_1_1_lagrange_interpolant), [model::LinearInterpolant](classmodel_1_1_linear_interpolant)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< double, double > | **[MapType](classmodel_1_1_interpolant_base#typedef-maptype)**  |
| typedef Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[MatrixType](classmodel_1_1_interpolant_base#typedef-matrixtype)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [ExtrapolationMethod](structmodel_1_1_extrapolation_method) | **[extrapolation](classmodel_1_1_interpolant_base#variable-extrapolation)**  |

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

Updated on 2026-08-20 at 20:47:03 +0000
