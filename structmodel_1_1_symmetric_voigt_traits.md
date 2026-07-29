---

![Diagram](images/structmodel_1_1_symmetric_voigt_traits__coll__graph.jpg)
title: model::SymmetricVoigtTraits

---

# model::SymmetricVoigtTraits



 [More...](#detailed-description)


`#include <VoigtTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< size_t, [voigtSize](structmodel_1_1_symmetric_voigt_traits#variable-voigtsize), 2 > | **[VoigtSizeMatrixType](structmodel_1_1_symmetric_voigt_traits#typedef-voigtsizematrixtype)**  |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDim](structmodel_1_1_symmetric_voigt_traits#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_symmetric_voigt_traits#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [voigtSize](structmodel_1_1_symmetric_voigt_traits#variable-voigtsize), 1 > | **[VectorVoigt](structmodel_1_1_symmetric_voigt_traits#typedef-vectorvoigt)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SymmetricVoigtTraits](structmodel_1_1_symmetric_voigt_traits#function-symmetricvoigttraits)**(const [VoigtSizeMatrixType](structmodel_1_1_symmetric_voigt_traits#typedef-voigtsizematrixtype) & voigtOrder_in) |
| [MatrixDim](structmodel_1_1_symmetric_voigt_traits#typedef-matrixdim) | **[v2m](structmodel_1_1_symmetric_voigt_traits#function-v2m)**(const Eigen::Matrix< double, [voigtSize](structmodel_1_1_symmetric_voigt_traits#variable-voigtsize), 1 > & voigtvector, const bool & is_strain) const |
| [VectorVoigt](structmodel_1_1_symmetric_voigt_traits#typedef-vectorvoigt) | **[m2v](structmodel_1_1_symmetric_voigt_traits#function-m2v)**(const [MatrixDim](structmodel_1_1_symmetric_voigt_traits#typedef-matrixdim) & input_matrix, const bool & is_strain) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[voigtSize](structmodel_1_1_symmetric_voigt_traits#variable-voigtsize)**  |
| const [VoigtSizeMatrixType](structmodel_1_1_symmetric_voigt_traits#typedef-voigtsizematrixtype) | **[tensorIndex](structmodel_1_1_symmetric_voigt_traits#variable-tensorindex)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
