---

![Diagram](images/structmodel_1_1_noise_traits_3_011_01_4__coll__graph.jpg)
title: model::NoiseTraits< 1 >

---

# model::NoiseTraits< 1 >






`#include <NoiseTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraitsBase::REAL_SCALAR](structmodel_1_1_noise_traits_base#typedef-real-scalar) | **[REAL_SCALAR](structmodel_1_1_noise_traits_3_011_01_4#typedef-real-scalar)**  |
| typedef [NoiseTraitsBase::COMPLEX](structmodel_1_1_noise_traits_base#typedef-complex) | **[COMPLEX](structmodel_1_1_noise_traits_3_011_01_4#typedef-complex)**  |
| typedef [NoiseTraitsBase::GridSizeType](structmodel_1_1_noise_traits_base#typedef-gridsizetype) | **[GridSizeType](structmodel_1_1_noise_traits_3_011_01_4#typedef-gridsizetype)**  |
| typedef [REAL_SCALAR](structmodel_1_1_noise_traits_3_011_01_4#typedef-real-scalar) | **[NoiseType](structmodel_1_1_noise_traits_3_011_01_4#typedef-noisetype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [NoiseType](structmodel_1_1_noise_traits_3_011_01_4#typedef-noisetype) > | **[NoiseContainerType](structmodel_1_1_noise_traits_3_011_01_4#typedef-noisecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [NoiseType](structmodel_1_1_noise_traits_3_011_01_4#typedef-noisetype) & | **[fromMatrix](structmodel_1_1_noise_traits_3_011_01_4#function-frommatrix)**(const Eigen::Matrix< [REAL_SCALAR](structmodel_1_1_noise_traits_3_011_01_4#typedef-real-scalar), 1, 1 > & m) |
| [NoiseType](structmodel_1_1_noise_traits_3_011_01_4#typedef-noisetype) | **[Zero](structmodel_1_1_noise_traits_3_011_01_4#function-zero)**() |
| [NoiseType](structmodel_1_1_noise_traits_3_011_01_4#typedef-noisetype) | **[squared](structmodel_1_1_noise_traits_3_011_01_4#function-squared)**(const [NoiseType](structmodel_1_1_noise_traits_3_011_01_4#typedef-noisetype) & m) |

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

Updated on 2026-07-29 at 15:56:19 +0000
