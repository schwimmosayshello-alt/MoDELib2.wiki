---
title: model::NoiseTraitsBase

---

# model::NoiseTraitsBase






`#include <NoiseTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef double | **[REAL_SCALAR](Classes/structmodel_1_1_noise_traits_base.md#typedef-real-scalar)**  |
| typedef std::complex< double > | **[COMPLEX](Classes/structmodel_1_1_noise_traits_base.md#typedef-complex)**  |
| typedef Eigen::Array< int, 3, 1 > | **[GridSizeType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridsizetype)**  |
| typedef Eigen::Array< double, 3, 1 > | **[GridSpacingType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridspacingtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| int | **[LittleEndian](Classes/structmodel_1_1_noise_traits_base.md#function-littleendian)**() |
| float | **[ReverseFloat](Classes/structmodel_1_1_noise_traits_base.md#function-reversefloat)**(const float & inFloat) |
| double | **[ReverseDouble](Classes/structmodel_1_1_noise_traits_base.md#function-reversedouble)**(const double & inDouble) |

## Public Types Documentation

### typedef REAL_SCALAR

```cpp
typedef double model::NoiseTraitsBase::REAL_SCALAR;
```


### typedef COMPLEX

```cpp
typedef std::complex<double> model::NoiseTraitsBase::COMPLEX;
```


### typedef GridSizeType

```cpp
typedef Eigen::Array<int,3,1> model::NoiseTraitsBase::GridSizeType;
```


### typedef GridSpacingType

```cpp
typedef Eigen::Array<double,3,1> model::NoiseTraitsBase::GridSpacingType;
```


## Public Functions Documentation

### function LittleEndian

```cpp
static int LittleEndian()
```


### function ReverseFloat

```cpp
static float ReverseFloat(
    const float & inFloat
)
```


### function ReverseDouble

```cpp
static double ReverseDouble(
    const double & inDouble
)
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000