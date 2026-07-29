---

![Diagram](images/structmodel_1_1_simplex_parent__inherit__graph.jpg)
title: model::SimplexParent

---

# model::SimplexParent



 [More...](#detailed-description)


`#include <SimplexParent.h>`

Inherits from std::array< Simplex< dim, order-1 > >, nFaces >

Inherited by [model::Simplex< _dim, _dim >](classmodel_1_1_simplex), [model::Simplex< dim, order+1 >](classmodel_1_1_simplex), [model::Simplex< dim, dim-1 >](classmodel_1_1_simplex), [model::Simplex< dim, order >](classmodel_1_1_simplex)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexIDType](structmodel_1_1_simplex_parent#typedef-simplexidtype) | **[SimplexIDType](structmodel_1_1_simplex_parent#typedef-simplexidtype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[BaseArrayType](structmodel_1_1_simplex_parent#typedef-basearraytype) | **[BaseArrayType](structmodel_1_1_simplex_parent#typedef-basearraytype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)-1 > | **[ChildSimplexType](structmodel_1_1_simplex_parent#typedef-childsimplextype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)-1 >::[SimplexIDType](structmodel_1_1_simplex_parent#typedef-simplexidtype) | **[ChildIDType](structmodel_1_1_simplex_parent#typedef-childidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplexParent](structmodel_1_1_simplex_parent#function-simplexparent)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > *const mesh, const [SimplexIDType](structmodel_1_1_simplex_parent#typedef-simplexidtype) & xID) |
| Eigen::Matrix< double, dim, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices > | **[vertexPositionMatrix](structmodel_1_1_simplex_parent#function-vertexpositionmatrix)**() const |
| Eigen::Matrix< double, dim+1, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices > | **[get_b2p](structmodel_1_1_simplex_parent#function-get-b2p)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > *const mesh, const [SimplexIDType](structmodel_1_1_simplex_parent#typedef-simplexidtype) & xID) const |
| Eigen::Matrix< double, dim, 1 > | **[bary2pos](structmodel_1_1_simplex_parent#function-bary2pos)**(const Eigen::Matrix< double, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices, 1 > & bary) const |
| Eigen::Matrix< double, dim, 1 > | **[center](structmodel_1_1_simplex_parent#function-center)**() const |
| [BaseArrayType](structmodel_1_1_simplex_parent#typedef-basearraytype) & | **[children](structmodel_1_1_simplex_parent#function-children)**() |
| const [BaseArrayType](structmodel_1_1_simplex_parent#typedef-basearraytype) & | **[children](structmodel_1_1_simplex_parent#function-children)**() const |
| [ChildSimplexType](structmodel_1_1_simplex_parent#typedef-childsimplextype) & | **[child](structmodel_1_1_simplex_parent#function-child)**(const int & n) |
| const [ChildSimplexType](structmodel_1_1_simplex_parent#typedef-childsimplextype) & | **[child](structmodel_1_1_simplex_parent#function-child)**(const int & n) const |
| const std::shared_ptr< [ChildSimplexType](structmodel_1_1_simplex_parent#typedef-childsimplextype) > & | **[child](structmodel_1_1_simplex_parent#function-child)**(const [ChildIDType](structmodel_1_1_simplex_parent#typedef-childidtype) & xID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[nFaces](structmodel_1_1_simplex_parent#variable-nfaces)**  |
| const Eigen::Matrix< double, dim+1, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices > | **[b2p](structmodel_1_1_simplex_parent#variable-b2p)** <br>The barycentric-coordinate to position transformation matrix.  |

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

Updated on 2026-07-29 at 15:48:49 +0000
