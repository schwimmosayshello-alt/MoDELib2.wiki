---
title: model::DiscontinuousLagrangeElement
summary: Class template for a Lagrange finite element of degree p on a d-dimensional Simplex. 

---

# model::DiscontinuousLagrangeElement



Class template for a Lagrange finite element of degree p on a d-dimensional [Simplex]().  [More...](#detailed-description)


`#include <DiscontinuousLagrangeElement.h>`

Inherits from std::vector< LagrangeNode< DiscontinuousLagrangeElement< _dim, degree, IsoparametricMapping > > * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LagrangeNode](Classes/structmodel_1_1_lagrange_node.md)< [ElementType](Classes/classmodel_1_1_discontinuous_lagrange_element.md) > | **[NodeType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-nodetype)**  |
| typedef Eigen::Matrix< double, 1, [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim)+1 > | **[BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dofPerNode](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-dofpernode)**(int c) |
| Eigen::Matrix< double, 1, [nodesPerElement](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-nodesperelement) > | **[sf](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-sf)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) |
| template <typename TrialFunctionType \> <br>[TypeTraits](Classes/structmodel_1_1_type_traits.md)< TrialFunctionType >::ShapeFunctionMatrixType | **[sfm](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-sfm)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim)+1, [nodesPerElement](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-nodesperelement) > | **[diff](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-diff)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim), [nodesPerElement](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-nodesperelement) > | **[gradS](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-grads)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) |
| | **[DiscontinuousLagrangeElement](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-discontinuouslagrangeelement)**(const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim), [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim) > & s, std::deque< [NodeType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-nodetype) > & nodeContainer, std::map< Eigen::Matrix< double, [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim), 1 >, [NodeType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-nodetype) *const, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim), float > > & , std::map< size_t, const [NodeType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-nodetype) *const > & ) |
| template <typename TrialFunctionType \> <br>[TypeTraits](Classes/structmodel_1_1_type_traits.md)< TrialFunctionType >::ShapeFunctionGradMatrixType | **[sfmGrad](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-sfmgrad)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) const |
| template <typename TrialFunctionType \> <br>[TypeTraits](Classes/structmodel_1_1_type_traits.md)< TrialFunctionType >::ShapeFunctionDefMatrixType | **[sfmDef](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-sfmdef)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) const |
| const [NodeType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-nodetype) & | **[node](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-node)**(const size_t & n) const |
| [NodeType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-nodetype) & | **[node](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-node)**(const size_t & n) |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim), 1 > | **[position](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-position)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) const |
| Eigen::Matrix< double, _dim, _dim > | **[Fs](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-fs)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) const |
| double | **[absJ](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-absj)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) const |
| Eigen::Matrix< double, _dim, _dim > | **[Gs](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-gs)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary) const |
| Eigen::Matrix< double, [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim), 1 > | **[jGN](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-jgn)**(const [BaryType](Classes/classmodel_1_1_discontinuous_lagrange_element.md#typedef-barytype) & bary, const int & n) const |
| bool | **[isBoundaryElement](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-isboundaryelement)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[boundaryFaces](Classes/classmodel_1_1_discontinuous_lagrange_element.md#function-boundaryfaces)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim)**  |
| constexpr static int | **[order](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-order)**  |
| constexpr static int | **[nodesPerElement](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-nodesperelement)**  |
| const Eigen::Matrix< int,[CombinationWithRepetition](Classes/structmodel_1_1_combination_with_repetition.md)< _dim+1, degree >::value, _dim+1 > | **[baryStarsAndBars](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-barystarsandbars)**  |
| const Eigen::Matrix< double, [CombinationWithRepetition](Classes/structmodel_1_1_combination_with_repetition.md)< _dim+1, degree >::value, _dim+1 > | **[baryNodalCoordinates](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-barynodalcoordinates)**  |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, _dim+1, degree+1 > > | **[sfCoeffsVector](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-sfcoeffsvector)**  |
| const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim), [dim](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-dim) > & | **[simplex](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-simplex)** <br>[A](Classes/class_a.md) const reference to the [Simplex]() that this element refers to.  |
| Eigen::Matrix< double, _dim, [nodesPerElement](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-nodesperelement) > | **[Xe](Classes/classmodel_1_1_discontinuous_lagrange_element.md#variable-xe)** <br>The matrix of nodal coordinates.  |

## Detailed Description

```cpp
template <int _dim,
int degree,
template< typename T > class MappingType =IsoparametricMapping>
class model::DiscontinuousLagrangeElement;
```

Class template for a Lagrange finite element of degree p on a d-dimensional [Simplex](). 

The degrees of freedom for a [LagrangeElement](Classes/classmodel_1_1_lagrange_element.md) are the functinal values computed at the nodes ([LagrangeNode](Classes/structmodel_1_1_lagrange_node.md)). In a d-dimensional [Simplex](Classes/classmodel_1_1_simplex.md), each node is identified by a set of (d+1) positive integers \(I_k\) which satisfy the Diophantine equation: \[ \sum_{k=0}^{d+1}I_k=p \] These integeres are found using the [StarsAndBars](Classes/structmodel_1_1_stars_and_bars.md) algorithm. The baricentric (area) coordinate of node \(\{I_k\}\) are obtained as \(A_k=I_k/p\).

The shape function of node \(\{I_k\}\) are: \[ N_{\{I_k\}}(A_0,\dots A_{d})=\prod_{k=0}^{d+1}\frac{1}{I_k!}\prod_{i=0}^{I_k-1}\left(pA_k-i\right) \] This can also be written as: \[ N_{\{I_k\}}(A_0,\dots A_{d})=\prod_{i=0}^{d+1}\left([c_{i0},\dots,c_{ip}]\cdot[A_i^0,\dots,A_i^p]\right) \] The matrix \(c_{ij}\) is stored in the field sfCoeffs; 

## Public Types Documentation

### typedef NodeType

```cpp
typedef LagrangeNode<ElementType> model::DiscontinuousLagrangeElement< _dim, degree, MappingType >::NodeType;
```


### typedef BaryType

```cpp
typedef Eigen::Matrix<double,1,dim+1> model::DiscontinuousLagrangeElement< _dim, degree, MappingType >::BaryType;
```


## Public Functions Documentation

### function dofPerNode

```cpp
static inline constexpr static int dofPerNode(
    int c
)
```


### function sf

```cpp
static inline Eigen::Matrix< double, 1, nodesPerElement > sf(
    const BaryType & bary
)
```


barythe vector of barycentric coordinates 

a row vector of the the shape-functions, evaluated at bary. This is: \[ N_{\{I_k\}}(A_0,\dots A_{d})=\prod_{i=0}^{d+1}\left([c_{i0},\dots,c_{ip}]\cdot[A_i^0,\dots,A_i^p]\right) \]


### function sfm

```cpp
template <typename TrialFunctionType >
static inline TypeTraits< TrialFunctionType >::ShapeFunctionMatrixType sfm(
    const BaryType & bary
)
```


barythe vector of barycentric coordinates 

a row vector of the the shape-functions, evaluated at bary. This is: \[ N_{\{I_k\}}(A_0,\dots A_{d})=\prod_{i=0}^{d+1}\left([c_{i0},\dots,c_{ip}]\cdot[A_i^0,\dots,A_i^p]\right) \]


### function diff

```cpp
static inline Eigen::Matrix< double, dim+1, nodesPerElement > diff(
    const BaryType & bary
)
```


barythe barycentric coordinate 

the value of the derivatives of this shape-function with respect to the baricentric coordinates, computed at bary. This is: \[ dN_{\{I_k\}}/dA_j(A_0,\dots A_{d}) \]


### function gradS

```cpp
static inline Eigen::Matrix< double, dim, nodesPerElement > gradS(
    const BaryType & bary
)
```


barythe barycentric coordinate 

the gradient of this shape-function with respect to the standard coordinates, computed at bary. This is: \[ dN_{\{I_k\}}/dS_j(A_0,\dots A_{d}) \]


### function DiscontinuousLagrangeElement

```cpp
inline DiscontinuousLagrangeElement(
    const Simplex< dim, dim > & s,
    std::deque< NodeType > & nodeContainer,
    std::map< Eigen::Matrix< double, dim, 1 >, NodeType *const, CompareVectorsByComponent< double, dim, float > > & ,
    std::map< size_t, const NodeType *const > & 
)
```


s[A](Classes/class_a.md) const reference to a [Simplex<dim,dim>](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md)


### function sfmGrad

```cpp
template <typename TrialFunctionType >
inline TypeTraits< TrialFunctionType >::ShapeFunctionGradMatrixType sfmGrad(
    const BaryType & bary
) const
```


barythe vector of barycentric coordinates 

the gradient of the shape-functions, evaluated at bary. This is the matrix : \[ M_{ij}=\frac{\partial N_j}{\partial x_i} \]


### function sfmDef

```cpp
template <typename TrialFunctionType >
inline TypeTraits< TrialFunctionType >::ShapeFunctionDefMatrixType sfmDef(
    const BaryType & bary
) const
```


barythe vector of barycentric coordinates 

[A](Classes/class_a.md) matrix of the symmetric gradient of the shape-functions, evaluated at bary. Symmetric gradients are interpreted in egineering sense.


### function node

```cpp
inline const NodeType & node(
    const size_t & n
) const
```


thelocal node ID in the element 

a reference to the n-th [LagrangeNode](Classes/structmodel_1_1_lagrange_node.md)


### function node

```cpp
inline NodeType & node(
    const size_t & n
)
```


thelocal node ID in the element 

a reference to the n-th [LagrangeNode](Classes/structmodel_1_1_lagrange_node.md)


### function position

```cpp
inline Eigen::Matrix< double, dim, 1 > position(
    const BaryType & bary
) const
```


barythe vector of barycentric coordinate 

the position vector corresponding to bary


### function Fs

```cpp
inline Eigen::Matrix< double, _dim, _dim > Fs(
    const BaryType & bary
) const
```


barythe vector of baricentric coordinates 

the Jacobian matrix dx_i / ds_j, evaulated at bary.


### function absJ

```cpp
inline double absJ(
    const BaryType & bary
) const
```


barythe vector of baricentric coordinates 

the absolute value of the determinant of the Jacobian matrix dx_i / ds_j, evaulated at bary.


### function Gs

```cpp
inline Eigen::Matrix< double, _dim, _dim > Gs(
    const BaryType & bary
) const
```


barythe vector of baricentric coordinates 

the inverse Jacobian matrix ds_i / dx_j, evaulated at bary.


### function jGN

```cpp
inline Eigen::Matrix< double, dim, 1 > jGN(
    const BaryType & bary,
    const int & n
) const
```


### function isBoundaryElement

```cpp
inline bool isBoundaryElement() const
```


true if *this is a boundary element


### function boundaryFaces

```cpp
inline std::vector< int > boundaryFaces() const
```


a vector of IDs of the faces of *this that are on the boundary


## Public Attributes Documentation

### variable dim

```cpp
static constexpr static int dim =_dim;
```


### variable order

```cpp
static constexpr static int order =degree;
```


### variable nodesPerElement

```cpp
static constexpr static int nodesPerElement =CombinationWithRepetition<_dim+1,degree>::value;
```


### variable baryStarsAndBars

```cpp
static const Eigen::Matrix< int,CombinationWithRepetition< _dim+1, degree >::value, _dim+1 > baryStarsAndBars =StarsAndBars<dim+1,degree>::sAb();
```


### variable baryNodalCoordinates

```cpp
static const Eigen::Matrix< double, CombinationWithRepetition< _dim+1, degree >::value, _dim+1 > baryNodalCoordinates =DiscontinuousLagrangeElement<dim,degree>::baryStarsAndBars.template cast<double>()/degree;
```


### variable sfCoeffsVector

```cpp
static const std::vector< Eigen::Matrix< double, _dim+1, degree+1 > > sfCoeffsVector =DiscontinuousLagrangeElement<dim,degree,MappingType>::get_sfCoeffsVector();
```


### variable simplex

```cpp
const Simplex< dim, dim > & simplex;
```

[A](Classes/class_a.md) const reference to the [Simplex]() that this element refers to. 

### variable Xe

```cpp
Eigen::Matrix< double, _dim, nodesPerElement > Xe;
```

The matrix of nodal coordinates. 

-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000