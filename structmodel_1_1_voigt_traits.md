---

![Diagram](images/structmodel_1_1_voigt_traits__coll__graph.jpg)
title: model::VoigtTraits

---

# model::VoigtTraits



 [More...](#detailed-description)


`#include <VoigtTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< size_t, [voigtSize](structmodel_1_1_voigt_traits#variable-voigtsize), 2 > | **[VoigtStorageType](structmodel_1_1_voigt_traits#typedef-voigtstoragetype)**  |
| typedef Eigen::Matrix< double, rows, cols > | **[TensorType](structmodel_1_1_voigt_traits#typedef-tensortype)**  |
| typedef Eigen::Matrix< double, [voigtSize](structmodel_1_1_voigt_traits#variable-voigtsize), 1 > | **[VoigtVectorType](structmodel_1_1_voigt_traits#typedef-voigtvectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[VoigtTraits](structmodel_1_1_voigt_traits#function-voigttraits)**(const [VoigtStorageType](structmodel_1_1_voigt_traits#typedef-voigtstoragetype) & voigtOrder_in) |
| [TensorType](structmodel_1_1_voigt_traits#typedef-tensortype) | **[v2m](structmodel_1_1_voigt_traits#function-v2m)**(const [VoigtVectorType](structmodel_1_1_voigt_traits#typedef-voigtvectortype) & voigtvector) const |
| [VoigtVectorType](structmodel_1_1_voigt_traits#typedef-voigtvectortype) | **[m2v](structmodel_1_1_voigt_traits#function-m2v)**(const [TensorType](structmodel_1_1_voigt_traits#typedef-tensortype) & input_matrix) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[voigtSize](structmodel_1_1_voigt_traits#variable-voigtsize)**  |
| const [VoigtStorageType](structmodel_1_1_voigt_traits#typedef-voigtstoragetype) | **[tensorIndex](structmodel_1_1_voigt_traits#variable-tensorindex)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
