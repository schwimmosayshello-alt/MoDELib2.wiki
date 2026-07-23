---
title: model::LinkingNumber

---

# model::LinkingNumber



 [More...](#detailed-description)


`#include <DislocationLinkingNumber.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) | **[unitCross](Classes/structmodel_1_1_linking_number.md#function-unitcross)**(const [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) & v1, const [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) & v2) |
| double | **[myAsin](Classes/structmodel_1_1_linking_number.md#function-myasin)**(const double & x) |
| double | **[segmentPairLN](Classes/structmodel_1_1_linking_number.md#function-segmentpairln)**(const [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) & R1, const [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) & R2, const [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) & R3, const [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) & R4) |
| double | **[loopPairLN](Classes/structmodel_1_1_linking_number.md#function-looppairln)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) > & loop1, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) > & loop2) |
| double | **[loopPairHelicity](Classes/structmodel_1_1_linking_number.md#function-looppairhelicity)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) > & loop1, const [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) & b1, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) > & loop2, const [VectorDim](Classes/structmodel_1_1_linking_number.md#typedef-vectordim) & b2) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[tol](Classes/structmodel_1_1_linking_number.md#variable-tol)**  |

## Detailed Description

```cpp
template <int dim>
struct model::LinkingNumber;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::LinkingNumber< dim >::VectorDim;
```


## Public Functions Documentation

### function unitCross

```cpp
static inline VectorDim unitCross(
    const VectorDim & v1,
    const VectorDim & v2
)
```


### function myAsin

```cpp
static inline double myAsin(
    const double & x
)
```


### function segmentPairLN

```cpp
static inline double segmentPairLN(
    const VectorDim & R1,
    const VectorDim & R2,
    const VectorDim & R3,
    const VectorDim & R4
)
```


### function loopPairLN

```cpp
static inline double loopPairLN(
    const std::vector< VectorDim > & loop1,
    const std::vector< VectorDim > & loop2
)
```


### function loopPairHelicity

```cpp
static inline double loopPairHelicity(
    const std::vector< VectorDim > & loop1,
    const VectorDim & b1,
    const std::vector< VectorDim > & loop2,
    const VectorDim & b2
)
```


## Public Attributes Documentation

### variable tol

```cpp
static constexpr double tol =FLT_EPSILON;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000