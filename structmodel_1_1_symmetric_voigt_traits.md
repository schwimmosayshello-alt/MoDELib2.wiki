---
title: model::SymmetricVoigtTraits

---

# model::SymmetricVoigtTraits



 [More...](#detailed-description)


`#include <VoigtTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< size_t, [voigtSize](Classes/structmodel_1_1_symmetric_voigt_traits.md#variable-voigtsize), 2 > | **[VoigtSizeMatrixType](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-voigtsizematrixtype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [voigtSize](Classes/structmodel_1_1_symmetric_voigt_traits.md#variable-voigtsize), 1 > | **[VectorVoigt](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-vectorvoigt)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SymmetricVoigtTraits](Classes/structmodel_1_1_symmetric_voigt_traits.md#function-symmetricvoigttraits)**(const [VoigtSizeMatrixType](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-voigtsizematrixtype) & voigtOrder_in) |
| [MatrixDim](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-matrixdim) | **[v2m](Classes/structmodel_1_1_symmetric_voigt_traits.md#function-v2m)**(const Eigen::Matrix< double, [voigtSize](Classes/structmodel_1_1_symmetric_voigt_traits.md#variable-voigtsize), 1 > & voigtvector, const bool & is_strain) const |
| [VectorVoigt](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-vectorvoigt) | **[m2v](Classes/structmodel_1_1_symmetric_voigt_traits.md#function-m2v)**(const [MatrixDim](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-matrixdim) & input_matrix, const bool & is_strain) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[voigtSize](Classes/structmodel_1_1_symmetric_voigt_traits.md#variable-voigtsize)**  |
| const [VoigtSizeMatrixType](Classes/structmodel_1_1_symmetric_voigt_traits.md#typedef-voigtsizematrixtype) | **[tensorIndex](Classes/structmodel_1_1_symmetric_voigt_traits.md#variable-tensorindex)**  |

## Detailed Description

```cpp
template <int dim>
struct model::SymmetricVoigtTraits;
```

## Public Types Documentation

### typedef VoigtSizeMatrixType

```cpp
typedef Eigen::Matrix<size_t,voigtSize,2> model::SymmetricVoigtTraits< dim >::VoigtSizeMatrixType;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::SymmetricVoigtTraits< dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::SymmetricVoigtTraits< dim >::VectorDim;
```


### typedef VectorVoigt

```cpp
typedef Eigen::Matrix<double,voigtSize,1> model::SymmetricVoigtTraits< dim >::VectorVoigt;
```


## Public Functions Documentation

### function SymmetricVoigtTraits

```cpp
SymmetricVoigtTraits(
    const VoigtSizeMatrixType & voigtOrder_in
)
```


### function v2m

```cpp
MatrixDim v2m(
    const Eigen::Matrix< double, voigtSize, 1 > & voigtvector,
    const bool & is_strain
) const
```


### function m2v

```cpp
VectorVoigt m2v(
    const MatrixDim & input_matrix,
    const bool & is_strain
) const
```


## Public Attributes Documentation

### variable voigtSize

```cpp
static constexpr int voigtSize =dim*(dim+1)/2;
```


### variable tensorIndex

```cpp
const VoigtSizeMatrixType tensorIndex;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000