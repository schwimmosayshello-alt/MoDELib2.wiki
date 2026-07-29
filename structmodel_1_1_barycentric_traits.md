---

![Diagram](images/structmodel_1_1_barycentric_traits__coll__graph.jpg)
title: model::BarycentricTraits

---

# model::BarycentricTraits



 [More...](#detailed-description)


`#include <BarycentricTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, dim > | **[MatrixDimD](structmodel_1_1_barycentric_traits#typedef-matrixdimd)**  |
| typedef Eigen::Matrix< double, dim+1, dim+1 > | **[MatrixHigherDimD](structmodel_1_1_barycentric_traits#typedef-matrixhigherdimd)**  |
| typedef Eigen::Matrix< double, dim+1, dim > | **[MatrixHigherDimDimD](structmodel_1_1_barycentric_traits#typedef-matrixhigherdimdimd)**  |
| typedef Eigen::Matrix< double, dim, dim+1 > | **[MatrixDimHigherDimD](structmodel_1_1_barycentric_traits#typedef-matrixdimhigherdimd)**  |
| typedef Eigen::Matrix< double, dim,1 > | **[VectorDimD](structmodel_1_1_barycentric_traits#typedef-vectordimd)**  |
| typedef Eigen::Matrix< double, dim+1, 1 > | **[VectorHigherDimD](structmodel_1_1_barycentric_traits#typedef-vectorhigherdimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [VectorHigherDimD](structmodel_1_1_barycentric_traits#typedef-vectorhigherdimd) | **[x2l](structmodel_1_1_barycentric_traits#function-x2l)**(const [VectorDimD](structmodel_1_1_barycentric_traits#typedef-vectordimd) & X) |
| [VectorHigherDimD](structmodel_1_1_barycentric_traits#typedef-vectorhigherdimd) | **[x2l](structmodel_1_1_barycentric_traits#function-x2l)**(const double & X) |
| [VectorDimD](structmodel_1_1_barycentric_traits#typedef-vectordimd) | **[l2x](structmodel_1_1_barycentric_traits#function-l2x)**(const [VectorHigherDimD](structmodel_1_1_barycentric_traits#typedef-vectorhigherdimd) & L) |
| Eigen::Matrix< double, dim+1, 1 > | **[face2domainBary](structmodel_1_1_barycentric_traits#function-face2domainbary)**(const Eigen::Matrix< double, dim, 1 > & b1, const int & boundaryFace) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [MatrixHigherDimD](structmodel_1_1_barycentric_traits#typedef-matrixhigherdimd) | **[L2X](structmodel_1_1_barycentric_traits#variable-l2x)**  |
| const [MatrixHigherDimD](structmodel_1_1_barycentric_traits#typedef-matrixhigherdimd) | **[X2L](structmodel_1_1_barycentric_traits#variable-x2l)**  |
| const [MatrixHigherDimDimD](structmodel_1_1_barycentric_traits#typedef-matrixhigherdimdimd) | **[dLdX](structmodel_1_1_barycentric_traits#variable-dldx)**  |
| const [MatrixDimHigherDimD](structmodel_1_1_barycentric_traits#typedef-matrixdimhigherdimd) | **[NdA](structmodel_1_1_barycentric_traits#variable-nda)**  |

## Detailed Description

```cpp
template <short int dim>
struct model::BarycentricTraits;
```


Class template that performs auxiliary barycentric-to-standard coordinate transformation in a [Simplex](classmodel_1_1_simplex). 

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

Updated on 2026-07-29 at 15:48:49 +0000
