---
title: model::NoiseTraits

---

# model::NoiseTraits



 [More...](#detailed-description)


`#include <NoiseTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraitsBase::REAL_SCALAR](Classes/structmodel_1_1_noise_traits_base.md#typedef-real-scalar) | **[REAL_SCALAR](Classes/structmodel_1_1_noise_traits.md#typedef-real-scalar)**  |
| typedef [NoiseTraitsBase::COMPLEX](Classes/structmodel_1_1_noise_traits_base.md#typedef-complex) | **[COMPLEX](Classes/structmodel_1_1_noise_traits.md#typedef-complex)**  |
| typedef [NoiseTraitsBase::GridSizeType](Classes/structmodel_1_1_noise_traits_base.md#typedef-gridsizetype) | **[GridSizeType](Classes/structmodel_1_1_noise_traits.md#typedef-gridsizetype)**  |
| typedef Eigen::Matrix< [REAL_SCALAR](Classes/structmodel_1_1_noise_traits.md#typedef-real-scalar), 1, [N](Files/test_straight_exp_8m.md#variable-n) > | **[NoiseType](Classes/structmodel_1_1_noise_traits.md#typedef-noisetype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [NoiseType](Classes/structmodel_1_1_noise_traits.md#typedef-noisetype) > | **[NoiseContainerType](Classes/structmodel_1_1_noise_traits.md#typedef-noisecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [NoiseType](Classes/structmodel_1_1_noise_traits.md#typedef-noisetype) & | **[fromMatrix](Classes/structmodel_1_1_noise_traits.md#function-frommatrix)**(const Eigen::Matrix< [REAL_SCALAR](Classes/structmodel_1_1_noise_traits.md#typedef-real-scalar), 1, [N](Files/test_straight_exp_8m.md#variable-n) > & m) |
| [NoiseType](Classes/structmodel_1_1_noise_traits.md#typedef-noisetype) | **[Zero](Classes/structmodel_1_1_noise_traits.md#function-zero)**() |
| [NoiseType](Classes/structmodel_1_1_noise_traits.md#typedef-noisetype) | **[squared](Classes/structmodel_1_1_noise_traits.md#function-squared)**(const [NoiseType](Classes/structmodel_1_1_noise_traits.md#typedef-noisetype) & m) |

## Detailed Description

```cpp
template <int N>
struct model::NoiseTraits;
```

## Public Types Documentation

### typedef REAL_SCALAR

```cpp
typedef NoiseTraitsBase::REAL_SCALAR model::NoiseTraits< N >::REAL_SCALAR;
```


### typedef COMPLEX

```cpp
typedef NoiseTraitsBase::COMPLEX model::NoiseTraits< N >::COMPLEX;
```


### typedef GridSizeType

```cpp
typedef NoiseTraitsBase::GridSizeType model::NoiseTraits< N >::GridSizeType;
```


### typedef NoiseType

```cpp
typedef Eigen::Matrix<REAL_SCALAR,1,N> model::NoiseTraits< N >::NoiseType;
```


### typedef NoiseContainerType

```cpp
typedef std::vector<NoiseType> model::NoiseTraits< N >::NoiseContainerType;
```


## Public Functions Documentation

### function fromMatrix

```cpp
static const NoiseType & fromMatrix(
    const Eigen::Matrix< REAL_SCALAR, 1, N > & m
)
```


### function Zero

```cpp
static NoiseType Zero()
```


### function squared

```cpp
static NoiseType squared(
    const NoiseType & m
)
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000