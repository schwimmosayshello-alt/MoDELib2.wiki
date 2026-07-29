---

![Diagram](images/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4__coll__graph.jpg)
title: model::SimplexTraits< dim, 0 >

---

# model::SimplexTraits< dim, 0 >



 [More...](#detailed-description)


`#include <SimplexTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@24](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#enum-@24)** { order =0} |
| enum| **[@25](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#enum-@25)** { nVertices =1} |
| enum| **[@26](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#enum-@26)** { nEdges =0} |
| enum| **[@27](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#enum-@27)** { nFaces =nVertices} |
| typedef [Simplex](classmodel_1_1_simplex)< dim, [order](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#enumvalue-order) > | **[SimplexType](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#typedef-simplextype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< dim, [order](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#enumvalue-order)+1 > | **[ParentSimplexType](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#typedef-parentsimplextype)**  |
| typedef [SimplexID](structmodel_1_1_simplex_i_d)< [nVertices](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#enumvalue-nvertices) >::[ScalarIDType](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#typedef-scalaridtype) | **[ScalarIDType](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#typedef-scalaridtype)**  |
| typedef [SimplexID](structmodel_1_1_simplex_i_d)< [nVertices](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#enumvalue-nvertices) > | **[SimplexIDType](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#typedef-simplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SimplexIDType](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#typedef-simplexidtype) | **[sortID](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#function-sortid)**(const [SimplexIDType](structmodel_1_1_simplex_traits_3_01dim_00_010_01_4#typedef-simplexidtype) & vIN) |

## Detailed Description

```cpp
template <short int dim>
struct model::SimplexTraits< dim, 0 >;
```

## Public Types Documentation

### enum @24

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| order | =0|   |




### enum @25

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| nVertices | =1|   |




### enum @26

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| nEdges | =0|   |




### enum @27

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| nFaces | =nVertices|   |




### typedef SimplexType

```cpp
typedef Simplex<dim,order> model::SimplexTraits< dim, 0 >::SimplexType;
```


### typedef ParentSimplexType

```cpp
typedef Simplex<dim,order+1> model::SimplexTraits< dim, 0 >::ParentSimplexType;
```


### typedef ScalarIDType

```cpp
typedef SimplexID<nVertices>::ScalarIDType model::SimplexTraits< dim, 0 >::ScalarIDType;
```


### typedef SimplexIDType

```cpp
typedef SimplexID<nVertices> model::SimplexTraits< dim, 0 >::SimplexIDType;
```


## Public Functions Documentation

### function sortID

```cpp
static inline SimplexIDType sortID(
    const SimplexIDType & vIN
)
```


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
