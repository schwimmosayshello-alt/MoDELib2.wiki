---
title: model::SimplexParent

---

# model::SimplexParent



 [More...](#detailed-description)


`#include <SimplexParent.h>`

Inherits from std::array< Simplex< dim, order-1 > >, nFaces >

Inherited by [model::Simplex< _dim, _dim >](Classes/classmodel_1_1_simplex.md), [model::Simplex< dim, order+1 >](Classes/classmodel_1_1_simplex.md), [model::Simplex< dim, dim-1 >](Classes/classmodel_1_1_simplex.md), [model::Simplex< dim, order >](Classes/classmodel_1_1_simplex.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/structmodel_1_1_simplex_parent.md#typedef-simplexidtype) | **[SimplexIDType](Classes/structmodel_1_1_simplex_parent.md#typedef-simplexidtype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[BaseArrayType](Classes/structmodel_1_1_simplex_parent.md#typedef-basearraytype) | **[BaseArrayType](Classes/structmodel_1_1_simplex_parent.md#typedef-basearraytype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order)-1 > | **[ChildSimplexType](Classes/structmodel_1_1_simplex_parent.md#typedef-childsimplextype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)-1 >::[SimplexIDType](Classes/structmodel_1_1_simplex_parent.md#typedef-simplexidtype) | **[ChildIDType](Classes/structmodel_1_1_simplex_parent.md#typedef-childidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplexParent](Classes/structmodel_1_1_simplex_parent.md#function-simplexparent)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > *const mesh, const [SimplexIDType](Classes/structmodel_1_1_simplex_parent.md#typedef-simplexidtype) & xID) |
| Eigen::Matrix< double, dim, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[vertexPositionMatrix](Classes/structmodel_1_1_simplex_parent.md#function-vertexpositionmatrix)**() const |
| Eigen::Matrix< double, dim+1, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[get_b2p](Classes/structmodel_1_1_simplex_parent.md#function-get-b2p)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< dim > *const mesh, const [SimplexIDType](Classes/structmodel_1_1_simplex_parent.md#typedef-simplexidtype) & xID) const |
| Eigen::Matrix< double, dim, 1 > | **[bary2pos](Classes/structmodel_1_1_simplex_parent.md#function-bary2pos)**(const Eigen::Matrix< double, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices, 1 > & bary) const |
| Eigen::Matrix< double, dim, 1 > | **[center](Classes/structmodel_1_1_simplex_parent.md#function-center)**() const |
| [BaseArrayType](Classes/structmodel_1_1_simplex_parent.md#typedef-basearraytype) & | **[children](Classes/structmodel_1_1_simplex_parent.md#function-children)**() |
| const [BaseArrayType](Classes/structmodel_1_1_simplex_parent.md#typedef-basearraytype) & | **[children](Classes/structmodel_1_1_simplex_parent.md#function-children)**() const |
| [ChildSimplexType](Classes/structmodel_1_1_simplex_parent.md#typedef-childsimplextype) & | **[child](Classes/structmodel_1_1_simplex_parent.md#function-child)**(const int & n) |
| const [ChildSimplexType](Classes/structmodel_1_1_simplex_parent.md#typedef-childsimplextype) & | **[child](Classes/structmodel_1_1_simplex_parent.md#function-child)**(const int & n) const |
| const std::shared_ptr< [ChildSimplexType](Classes/structmodel_1_1_simplex_parent.md#typedef-childsimplextype) > & | **[child](Classes/structmodel_1_1_simplex_parent.md#function-child)**(const [ChildIDType](Classes/structmodel_1_1_simplex_parent.md#typedef-childidtype) & xID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[nFaces](Classes/structmodel_1_1_simplex_parent.md#variable-nfaces)**  |
| const Eigen::Matrix< double, dim+1, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[b2p](Classes/structmodel_1_1_simplex_parent.md#variable-b2p)** <br>The barycentric-coordinate to position transformation matrix.  |

## Detailed Description

```cpp
template <short int dim,
short int order>
struct model::SimplexParent;
```

## Public Types Documentation

### typedef SimplexIDType

```cpp
typedef SimplexTraits<dim,order>::SimplexIDType model::SimplexParent< dim, order >::SimplexIDType;
```


### typedef BaseArrayType

```cpp
typedef SimplexTraits<dim,order>::BaseArrayType model::SimplexParent< dim, order >::BaseArrayType;
```


### typedef ChildSimplexType

```cpp
typedef Simplex<dim,order-1> model::SimplexParent< dim, order >::ChildSimplexType;
```


### typedef ChildIDType

```cpp
typedef SimplexTraits<dim,order-1>::SimplexIDType model::SimplexParent< dim, order >::ChildIDType;
```


## Public Functions Documentation

### function SimplexParent

```cpp
inline SimplexParent(
    SimplicialMesh< dim > *const mesh,
    const SimplexIDType & xID
)
```


### function vertexPositionMatrix

```cpp
inline Eigen::Matrix< double, dim, SimplexTraits< dim, order >::nVertices > vertexPositionMatrix() const
```


### function get_b2p

```cpp
inline Eigen::Matrix< double, dim+1, SimplexTraits< dim, order >::nVertices > get_b2p(
    SimplicialMesh< dim > *const mesh,
    const SimplexIDType & xID
) const
```


### function bary2pos

```cpp
inline Eigen::Matrix< double, dim, 1 > bary2pos(
    const Eigen::Matrix< double, SimplexTraits< dim, order >::nVertices, 1 > & bary
) const
```


### function center

```cpp
inline Eigen::Matrix< double, dim, 1 > center() const
```


### function children

```cpp
inline BaseArrayType & children()
```


### function children

```cpp
inline const BaseArrayType & children() const
```


### function child

```cpp
inline ChildSimplexType & child(
    const int & n
)
```


### function child

```cpp
inline const ChildSimplexType & child(
    const int & n
) const
```


### function child

```cpp
inline const std::shared_ptr< ChildSimplexType > & child(
    const ChildIDType & xID
) const
```


## Public Attributes Documentation

### variable nFaces

```cpp
static constexpr int nFaces =SimplexTraits<dim,order>::nFaces;
```


### variable b2p

```cpp
const Eigen::Matrix< double, dim+1, SimplexTraits< dim, order >::nVertices > b2p;
```

The barycentric-coordinate to position transformation matrix. 

-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000