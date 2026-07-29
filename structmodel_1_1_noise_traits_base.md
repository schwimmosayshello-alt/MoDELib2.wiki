---

![Diagram](images/structmodel_1_1_noise_traits_base__coll__graph.jpg)
title: model::NoiseTraitsBase

---

# model::NoiseTraitsBase






`#include <NoiseTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef double | **[REAL_SCALAR](structmodel_1_1_noise_traits_base#typedef-real-scalar)**  |
| typedef std::complex< double > | **[COMPLEX](structmodel_1_1_noise_traits_base#typedef-complex)**  |
| typedef Eigen::Array< int, 3, 1 > | **[GridSizeType](structmodel_1_1_noise_traits_base#typedef-gridsizetype)**  |
| typedef Eigen::Array< double, 3, 1 > | **[GridSpacingType](structmodel_1_1_noise_traits_base#typedef-gridspacingtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| int | **[LittleEndian](structmodel_1_1_noise_traits_base#function-littleendian)**() |
| float | **[ReverseFloat](structmodel_1_1_noise_traits_base#function-reversefloat)**(const float & inFloat) |
| double | **[ReverseDouble](structmodel_1_1_noise_traits_base#function-reversedouble)**(const double & inDouble) |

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

Updated on 2026-07-29 at 15:47:13 +0000
