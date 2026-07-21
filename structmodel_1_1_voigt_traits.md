---
title: model::VoigtTraits

---

# model::VoigtTraits



 [More...](#detailed-description)


`#include <VoigtTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< size_t, [voigtSize](Classes/structmodel_1_1_voigt_traits.md#variable-voigtsize), 2 > | **[VoigtStorageType](Classes/structmodel_1_1_voigt_traits.md#typedef-voigtstoragetype)**  |
| typedef Eigen::Matrix< double, rows, cols > | **[TensorType](Classes/structmodel_1_1_voigt_traits.md#typedef-tensortype)**  |
| typedef Eigen::Matrix< double, [voigtSize](Classes/structmodel_1_1_voigt_traits.md#variable-voigtsize), 1 > | **[VoigtVectorType](Classes/structmodel_1_1_voigt_traits.md#typedef-voigtvectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[VoigtTraits](Classes/structmodel_1_1_voigt_traits.md#function-voigttraits)**(const [VoigtStorageType](Classes/structmodel_1_1_voigt_traits.md#typedef-voigtstoragetype) & voigtOrder_in) |
| [TensorType](Classes/structmodel_1_1_voigt_traits.md#typedef-tensortype) | **[v2m](Classes/structmodel_1_1_voigt_traits.md#function-v2m)**(const [VoigtVectorType](Classes/structmodel_1_1_voigt_traits.md#typedef-voigtvectortype) & voigtvector) const |
| [VoigtVectorType](Classes/structmodel_1_1_voigt_traits.md#typedef-voigtvectortype) | **[m2v](Classes/structmodel_1_1_voigt_traits.md#function-m2v)**(const [TensorType](Classes/structmodel_1_1_voigt_traits.md#typedef-tensortype) & input_matrix) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[voigtSize](Classes/structmodel_1_1_voigt_traits.md#variable-voigtsize)**  |
| const [VoigtStorageType](Classes/structmodel_1_1_voigt_traits.md#typedef-voigtstoragetype) | **[tensorIndex](Classes/structmodel_1_1_voigt_traits.md#variable-tensorindex)**  |

## Detailed Description

```cpp
template <int rows,
int cols>
struct model::VoigtTraits;
```

## Public Types Documentation

### typedef VoigtStorageType

```cpp
typedef Eigen::Matrix<size_t,voigtSize,2> model::VoigtTraits< rows, cols >::VoigtStorageType;
```


### typedef TensorType

```cpp
typedef Eigen::Matrix<double,rows,cols> model::VoigtTraits< rows, cols >::TensorType;
```


### typedef VoigtVectorType

```cpp
typedef Eigen::Matrix<double,voigtSize,1> model::VoigtTraits< rows, cols >::VoigtVectorType;
```


## Public Functions Documentation

### function VoigtTraits

```cpp
inline VoigtTraits(
    const VoigtStorageType & voigtOrder_in
)
```


### function v2m

```cpp
inline TensorType v2m(
    const VoigtVectorType & voigtvector
) const
```


### function m2v

```cpp
inline VoigtVectorType m2v(
    const TensorType & input_matrix
) const
```


## Public Attributes Documentation

### variable voigtSize

```cpp
static constexpr int voigtSize =rows*cols;
```


### variable tensorIndex

```cpp
const VoigtStorageType tensorIndex;
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000