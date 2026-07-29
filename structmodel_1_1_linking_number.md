---

![Diagram](images/structmodel_1_1_linking_number__coll__graph.jpg)
title: model::LinkingNumber

---

# model::LinkingNumber



 [More...](#detailed-description)


`#include <DislocationLinkingNumber.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_linking_number#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) | **[unitCross](structmodel_1_1_linking_number#function-unitcross)**(const [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) & v1, const [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) & v2) |
| double | **[myAsin](structmodel_1_1_linking_number#function-myasin)**(const double & x) |
| double | **[segmentPairLN](structmodel_1_1_linking_number#function-segmentpairln)**(const [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) & R1, const [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) & R2, const [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) & R3, const [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) & R4) |
| double | **[loopPairLN](structmodel_1_1_linking_number#function-looppairln)**(const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) > & loop1, const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) > & loop2) |
| double | **[loopPairHelicity](structmodel_1_1_linking_number#function-looppairhelicity)**(const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) > & loop1, const [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) & b1, const [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) > & loop2, const [VectorDim](structmodel_1_1_linking_number#typedef-vectordim) & b2) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[tol](structmodel_1_1_linking_number#variable-tol)**  |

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

Updated on 2026-07-29 at 15:38:55 +0000
