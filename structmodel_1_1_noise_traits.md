---

![Diagram](images/structmodel_1_1_noise_traits__coll__graph.jpg)
title: model::NoiseTraits

---

# model::NoiseTraits



 [More...](#detailed-description)


`#include <NoiseTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [NoiseTraitsBase::REAL_SCALAR](structmodel_1_1_noise_traits_base#typedef-real-scalar) | **[REAL_SCALAR](structmodel_1_1_noise_traits#typedef-real-scalar)**  |
| typedef [NoiseTraitsBase::COMPLEX](structmodel_1_1_noise_traits_base#typedef-complex) | **[COMPLEX](structmodel_1_1_noise_traits#typedef-complex)**  |
| typedef [NoiseTraitsBase::GridSizeType](structmodel_1_1_noise_traits_base#typedef-gridsizetype) | **[GridSizeType](structmodel_1_1_noise_traits#typedef-gridsizetype)**  |
| typedef Eigen::Matrix< [REAL_SCALAR](structmodel_1_1_noise_traits#typedef-real-scalar), 1, [N](test_straight_exp_8m#variable-n) > | **[NoiseType](structmodel_1_1_noise_traits#typedef-noisetype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [NoiseType](structmodel_1_1_noise_traits#typedef-noisetype) > | **[NoiseContainerType](structmodel_1_1_noise_traits#typedef-noisecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [NoiseType](structmodel_1_1_noise_traits#typedef-noisetype) & | **[fromMatrix](structmodel_1_1_noise_traits#function-frommatrix)**(const Eigen::Matrix< [REAL_SCALAR](structmodel_1_1_noise_traits#typedef-real-scalar), 1, [N](test_straight_exp_8m#variable-n) > & m) |
| [NoiseType](structmodel_1_1_noise_traits#typedef-noisetype) | **[Zero](structmodel_1_1_noise_traits#function-zero)**() |
| [NoiseType](structmodel_1_1_noise_traits#typedef-noisetype) | **[squared](structmodel_1_1_noise_traits#function-squared)**(const [NoiseType](structmodel_1_1_noise_traits#typedef-noisetype) & m) |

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

Updated on 2026-07-29 at 15:56:19 +0000
