---
title: model::SimplexTraits< dim, 0 >

---

# model::SimplexTraits< dim, 0 >



 [More...](#detailed-description)


`#include <SimplexTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@24](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#enum-@24)** { order =0} |
| enum| **[@25](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#enum-@25)** { nVertices =1} |
| enum| **[@26](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#enum-@26)** { nEdges =0} |
| enum| **[@27](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#enum-@27)** { nFaces =nVertices} |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#enumvalue-order) > | **[SimplexType](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#typedef-simplextype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#enumvalue-order)+1 > | **[ParentSimplexType](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#typedef-parentsimplextype)**  |
| typedef [SimplexID](Classes/structmodel_1_1_simplex_i_d.md)< [nVertices](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#enumvalue-nvertices) >::[ScalarIDType](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#typedef-scalaridtype) | **[ScalarIDType](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#typedef-scalaridtype)**  |
| typedef [SimplexID](Classes/structmodel_1_1_simplex_i_d.md)< [nVertices](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#enumvalue-nvertices) > | **[SimplexIDType](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#typedef-simplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [SimplexIDType](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#typedef-simplexidtype) | **[sortID](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#function-sortid)**(const [SimplexIDType](Classes/structmodel_1_1_simplex_traits_3_01dim_00_010_01_4.md#typedef-simplexidtype) & vIN) |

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

Updated on 2026-07-21 at 18:38:11 +0000