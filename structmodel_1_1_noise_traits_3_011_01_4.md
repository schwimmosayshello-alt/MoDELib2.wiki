---
title: model::NoiseTraits< 1 >

---

# model::NoiseTraits< 1 >






`#include <NoiseTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraitsBase::REAL_SCALAR](Classes/structmodel_1_1_noise_traits_base.md#typedef-real-scalar) | **[REAL_SCALAR](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-real-scalar)**  |
| typedef [NoiseTraitsBase::COMPLEX](Classes/structmodel_1_1_noise_traits_base.md#typedef-complex) | **[COMPLEX](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-complex)**  |
| typedef [NoiseTraitsBase::GridSizeType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridsizetype) | **[GridSizeType](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-gridsizetype)**  |
| typedef [REAL_SCALAR](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-real-scalar) | **[NoiseType](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-noisetype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [NoiseType](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-noisetype) > | **[NoiseContainerType](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-noisecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [NoiseType](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-noisetype) & | **[fromMatrix](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#function-frommatrix)**(const Eigen::Matrix< [REAL_SCALAR](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-real-scalar), 1, 1 > & m) |
| [NoiseType](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-noisetype) | **[Zero](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#function-zero)**() |
| [NoiseType](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-noisetype) | **[squared](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#function-squared)**(const [NoiseType](Classes/structmodel_1_1_noise_traits_3_011_01_4.md#typedef-noisetype) & m) |

## Public Types Documentation

### typedef REAL_SCALAR

```cpp
typedef NoiseTraitsBase::REAL_SCALAR model::NoiseTraits< 1 >::REAL_SCALAR;
```


### typedef COMPLEX

```cpp
typedef NoiseTraitsBase::COMPLEX model::NoiseTraits< 1 >::COMPLEX;
```


### typedef GridSizeType

```cpp
typedef NoiseTraitsBase::GridSizeType model::NoiseTraits< 1 >::GridSizeType;
```


### typedef NoiseType

```cpp
typedef REAL_SCALAR model::NoiseTraits< 1 >::NoiseType;
```


### typedef NoiseContainerType

```cpp
typedef std::vector<NoiseType> model::NoiseTraits< 1 >::NoiseContainerType;
```


## Public Functions Documentation

### function fromMatrix

```cpp
static inline const NoiseType & fromMatrix(
    const Eigen::Matrix< REAL_SCALAR, 1, 1 > & m
)
```


### function Zero

```cpp
static inline NoiseType Zero()
```


### function squared

```cpp
static inline NoiseType squared(
    const NoiseType & m
)
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000