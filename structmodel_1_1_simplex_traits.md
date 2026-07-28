---
title: model::SimplexTraits

---

# model::SimplexTraits



 [More...](#detailed-description)


`#include <SimplexTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplextype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 > | **[ParentSimplexType](Classes/structmodel_1_1_simplex_traits.md#typedef-parentsimplextype)**  |
| typedef std::array< std::shared_ptr< [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order)-1 > >, [nFaces](Classes/structmodel_1_1_simplex_traits.md#variable-nfaces) > | **[BaseArrayType](Classes/structmodel_1_1_simplex_traits.md#typedef-basearraytype)**  |
| typedef [SimplexID](Classes/structmodel_1_1_simplex_i_d.md)< [nVertices](Classes/structmodel_1_1_simplex_traits.md#variable-nvertices) >::[ScalarIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-scalaridtype) | **[ScalarIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-scalaridtype)**  |
| typedef [SimplexID](Classes/structmodel_1_1_simplex_i_d.md)< [nVertices](Classes/structmodel_1_1_simplex_traits.md#variable-nvertices) > | **[SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) | **[sortID](Classes/structmodel_1_1_simplex_traits.md#function-sortid)**(const [SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) & vIN) |
| [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)-1 >::[SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) | **[faceID](Classes/structmodel_1_1_simplex_traits.md#function-faceid)**(const [SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) & xID, const size_t & j) |
| std::array< std::shared_ptr< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)-1 >::[SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) >, [nFaces](Classes/structmodel_1_1_simplex_traits.md#variable-nfaces) > | **[faceIDs](Classes/structmodel_1_1_simplex_traits.md#function-faceids)**(const [SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) & xID) |
| size_t | **[faceOrder](Classes/structmodel_1_1_simplex_traits.md#function-faceorder)**(const [SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) & parentID, const typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)-1 >::[SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) & childID) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[nVertices](Classes/structmodel_1_1_simplex_traits.md#variable-nvertices)**  |
| constexpr int | **[nEdges](Classes/structmodel_1_1_simplex_traits.md#variable-nedges)**  |
| constexpr int | **[nFaces](Classes/structmodel_1_1_simplex_traits.md#variable-nfaces)**  |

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


xIDthe ID of the parent [Simplex](Classes/classmodel_1_1_simplex.md)

jthe j-th face of the parent [Simplex](Classes/classmodel_1_1_simplex.md)

the ID of the child [Simplex](Classes/classmodel_1_1_simplex.md) which is the j-th face of xID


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

Updated on 2026-07-28 at 15:02:38 +0000