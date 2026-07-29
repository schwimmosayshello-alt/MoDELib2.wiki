---

![Diagram](images/structmodel_1_1_simplex_traits__coll__graph.jpg)
title: model::SimplexTraits

---

# model::SimplexTraits



 [More...](#detailed-description)


`#include <SimplexTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > | **[SimplexType](structmodel_1_1_simplex_traits#typedef-simplextype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)+1 > | **[ParentSimplexType](structmodel_1_1_simplex_traits#typedef-parentsimplextype)**  |
| typedef std::array< std::shared_ptr< [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)-1 > >, [nFaces](structmodel_1_1_simplex_traits#variable-nfaces) > | **[BaseArrayType](structmodel_1_1_simplex_traits#typedef-basearraytype)**  |
| typedef [SimplexID](structmodel_1_1_simplex_i_d)< [nVertices](structmodel_1_1_simplex_traits#variable-nvertices) >::[ScalarIDType](structmodel_1_1_simplex_traits#typedef-scalaridtype) | **[ScalarIDType](structmodel_1_1_simplex_traits#typedef-scalaridtype)**  |
| typedef [SimplexID](structmodel_1_1_simplex_i_d)< [nVertices](structmodel_1_1_simplex_traits#variable-nvertices) > | **[SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) | **[sortID](structmodel_1_1_simplex_traits#function-sortid)**(const [SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) & vIN) |
| [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)-1 >::[SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) | **[faceID](structmodel_1_1_simplex_traits#function-faceid)**(const [SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) & xID, const size_t & j) |
| std::array< std::shared_ptr< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)-1 >::[SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) >, [nFaces](structmodel_1_1_simplex_traits#variable-nfaces) > | **[faceIDs](structmodel_1_1_simplex_traits#function-faceids)**(const [SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) & xID) |
| size_t | **[faceOrder](structmodel_1_1_simplex_traits#function-faceorder)**(const [SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) & parentID, const typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)-1 >::[SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) & childID) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[nVertices](structmodel_1_1_simplex_traits#variable-nvertices)**  |
| constexpr int | **[nEdges](structmodel_1_1_simplex_traits#variable-nedges)**  |
| constexpr int | **[nFaces](structmodel_1_1_simplex_traits#variable-nfaces)**  |

## Detailed Description

```cpp
template <short int dim,
short int order>
struct model::SimplexTraits;
```

## Public Types Documentation

### typedef SimplexType

```cpp
typedef Simplex<dim,order> model::SimplexTraits< dim, order >::SimplexType;
```


### typedef ParentSimplexType

```cpp
typedef Simplex<dim,order+1> model::SimplexTraits< dim, order >::ParentSimplexType;
```


### typedef BaseArrayType

```cpp
typedef std::array<std::shared_ptr<Simplex<dim,order-1> >,nFaces> model::SimplexTraits< dim, order >::BaseArrayType;
```


### typedef ScalarIDType

```cpp
typedef SimplexID<nVertices>::ScalarIDType model::SimplexTraits< dim, order >::ScalarIDType;
```


### typedef SimplexIDType

```cpp
typedef SimplexID<nVertices> model::SimplexTraits< dim, order >::SimplexIDType;
```


## Public Functions Documentation

### function sortID

```cpp
static inline SimplexIDType sortID(
    const SimplexIDType & vIN
)
```


### function faceID

```cpp
static inline SimplexTraits< dim, order-1 >::SimplexIDType faceID(
    const SimplexIDType & xID,
    const size_t & j
)
```


xIDthe ID of the parent [Simplex](classmodel_1_1_simplex)

jthe j-th face of the parent [Simplex](classmodel_1_1_simplex)

the ID of the child [Simplex](classmodel_1_1_simplex) which is the j-th face of xID


### function faceIDs

```cpp
static inline std::array< std::shared_ptr< typename SimplexTraits< dim, order-1 >::SimplexIDType >, nFaces > faceIDs(
    const SimplexIDType & xID
)
```


### function faceOrder

```cpp
static inline size_t faceOrder(
    const SimplexIDType & parentID,
    const typename SimplexTraits< dim, order-1 >::SimplexIDType & childID
)
```


## Public Attributes Documentation

### variable nVertices

```cpp
static constexpr int nVertices =SimplexTraits<dim,order-1>::nVertices+1;
```


### variable nEdges

```cpp
static constexpr int nEdges =SimplexTraits<dim,order-1>::nEdges+SimplexTraits<dim,order-1>::nVertices;
```


### variable nFaces

```cpp
static constexpr int nFaces =nVertices;
```


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
