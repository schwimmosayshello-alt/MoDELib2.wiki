---
title: model::BarycentricTraits

---

# model::BarycentricTraits



 [More...](#detailed-description)


`#include <BarycentricTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-matrixdimd)**  |
| typedef Eigen::Matrix< double, dim+1, dim+1 > | **[MatrixHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-matrixhigherdimd)**  |
| typedef Eigen::Matrix< double, dim+1, dim > | **[MatrixHigherDimDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-matrixhigherdimdimd)**  |
| typedef Eigen::Matrix< double, dim, dim+1 > | **[MatrixDimHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-matrixdimhigherdimd)**  |
| typedef Eigen::Matrix< double, dim,1 > | **[VectorDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-vectordimd)**  |
| typedef Eigen::Matrix< double, dim+1, 1 > | **[VectorHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-vectorhigherdimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [VectorHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-vectorhigherdimd) | **[x2l](Classes/structmodel_1_1_barycentric_traits.md#function-x2l)**(const [VectorDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-vectordimd) & X) |
| [VectorHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-vectorhigherdimd) | **[x2l](Classes/structmodel_1_1_barycentric_traits.md#function-x2l)**(const double & X) |
| [VectorDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-vectordimd) | **[l2x](Classes/structmodel_1_1_barycentric_traits.md#function-l2x)**(const [VectorHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-vectorhigherdimd) & L) |
| Eigen::Matrix< double, dim+1, 1 > | **[face2domainBary](Classes/structmodel_1_1_barycentric_traits.md#function-face2domainbary)**(const Eigen::Matrix< double, dim, 1 > & b1, const int & boundaryFace) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [MatrixHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-matrixhigherdimd) | **[L2X](Classes/structmodel_1_1_barycentric_traits.md#variable-l2x)**  |
| const [MatrixHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-matrixhigherdimd) | **[X2L](Classes/structmodel_1_1_barycentric_traits.md#variable-x2l)**  |
| const [MatrixHigherDimDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-matrixhigherdimdimd) | **[dLdX](Classes/structmodel_1_1_barycentric_traits.md#variable-dldx)**  |
| const [MatrixDimHigherDimD](Classes/structmodel_1_1_barycentric_traits.md#typedef-matrixdimhigherdimd) | **[NdA](Classes/structmodel_1_1_barycentric_traits.md#variable-nda)**  |

## Detailed Description

```cpp
template <short int dim>
struct model::BarycentricTraits;
```


Class template that performs auxiliary barycentric-to-standard coordinate transformation in a [Simplex](Classes/classmodel_1_1_simplex.md). 

## Public Types Documentation

### typedef MatrixDimD

```cpp
typedef Eigen::Matrix<double,dim,dim> model::BarycentricTraits< dim >::MatrixDimD;
```


### typedef MatrixHigherDimD

```cpp
typedef Eigen::Matrix<double,dim+1,dim+1> model::BarycentricTraits< dim >::MatrixHigherDimD;
```


### typedef MatrixHigherDimDimD

```cpp
typedef Eigen::Matrix<double,dim+1,dim> model::BarycentricTraits< dim >::MatrixHigherDimDimD;
```


### typedef MatrixDimHigherDimD

```cpp
typedef Eigen::Matrix<double,dim,dim+1> model::BarycentricTraits< dim >::MatrixDimHigherDimD;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim ,1> model::BarycentricTraits< dim >::VectorDimD;
```


### typedef VectorHigherDimD

```cpp
typedef Eigen::Matrix<double,dim+1,1> model::BarycentricTraits< dim >::VectorHigherDimD;
```


## Public Functions Documentation

### function x2l

```cpp
static VectorHigherDimD x2l(
    const VectorDimD & X
)
```


Xvector of standard coordinates 

the barycentric coordinates corresponding to X


### function x2l

```cpp
static VectorHigherDimD x2l(
    const double & X
)
```


Xvector of standard coordinates 

the barycentric coordinates corresponding to X


### function l2x

```cpp
static VectorDimD l2x(
    const VectorHigherDimD & L
)
```


Lvector of barycentric coordinates 

the vector of standard coordinates corresponding to L


### function face2domainBary

```cpp
static Eigen::Matrix< double, dim+1, 1 > face2domainBary(
    const Eigen::Matrix< double, dim, 1 > & b1,
    const int & boundaryFace
)
```


## Public Attributes Documentation

### variable L2X

```cpp
static const MatrixHigherDimD L2X =get_L2X();
```


### variable X2L

```cpp
static const MatrixHigherDimD X2L =get_X2L();
```


### variable dLdX

```cpp
static const MatrixHigherDimDimD dLdX =X2L. template block<dim+1,dim>(0,0);
```


### variable NdA

```cpp
static const MatrixDimHigherDimD NdA =get_NdA();
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000