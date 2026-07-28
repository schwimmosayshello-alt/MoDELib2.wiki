---
title: model::Simplex< dim, 0 >

---

# model::Simplex< dim, 0 >



 [More...](#detailed-description)


`#include <Simplex.h>`

Inherits from [model::SimplexBase< dim, 0 >](Classes/structmodel_1_1_simplex_base.md), [model::SimplexChild< dim, 0 >](Classes/classmodel_1_1_simplex_child.md), [model::StaticID< SimplexBase< _dim, order > >](Classes/classmodel_1_1_static_i_d.md), std::map< SimplexTraits< dim, order+1 >::SimplexIDType, const Simplex< dim, order+1 > *const >

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@18](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#enum-@18)** { order =0} |
| enum| **[@19](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#enum-@19)** { nVertices =SimplexTraits<dim,order>::nVertices} |
| enum| **[@20](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#enum-@20)** { nFaces =SimplexTraits<dim,order>::nFaces} |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#enumvalue-order) >::[SimplexIDType](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#typedef-simplexidtype) | **[SimplexIDType](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#typedef-simplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Simplex](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#function-simplex)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const m, const [SimplexIDType](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#typedef-simplexidtype) & vIN) |
| | **[~Simplex](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#function-~simplex)**() |
| std::set< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 0 > * > | **[boundaryNeighbors](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#function-boundaryneighbors)**() const |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 1 > | **[outNormal](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#function-outnormal)**() const |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 1 > | **[outNormal](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#function-outnormal)**(const size_t & rID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 1 > | **[P0](Classes/classmodel_1_1_simplex_3_01dim_00_010_01_4.md#variable-p0)**  |

## Additional inherited members

**Public Types inherited from [model::SimplexBase< dim, 0 >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexTraitsType](Classes/structmodel_1_1_simplex_base.md#typedef-simplextraitstype)**  |

**Public Functions inherited from [model::SimplexBase< dim, 0 >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[SimplexBase](Classes/structmodel_1_1_simplex_base.md#function-simplexbase)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const m, const [SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype) & vIN) |
| [SimplexObserverBase](Classes/structmodel_1_1_simplex_observer_base.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > & | **[observer](Classes/structmodel_1_1_simplex_base.md#function-observer)**() |
| std::array< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 0 > *, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[vertices](Classes/structmodel_1_1_simplex_base.md#function-vertices)**() const |

**Public Attributes inherited from [model::SimplexBase< dim, 0 >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr short int | **[dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)**  |
| [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const | **[mesh](Classes/structmodel_1_1_simplex_base.md#variable-mesh)**  |
| const [SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype) | **[xID](Classes/structmodel_1_1_simplex_base.md#variable-xid)**  |

**Public Types inherited from [model::SimplexChild< dim, 0 >](Classes/classmodel_1_1_simplex_child.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype) | **[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::SimplexIDType, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > *const  > | **[SiblingsContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-siblingscontainertype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype) | **[ParentSimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::SimplexIDType, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 > *const  > | **[ParentContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-parentcontainertype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::SimplexIDType | **[ParentSimplexIDType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplexidtype)**  |

**Public Functions inherited from [model::SimplexChild< dim, 0 >](Classes/classmodel_1_1_simplex_child.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[addToParents](Classes/classmodel_1_1_simplex_child.md#function-addtoparents)**(const [ParentSimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplextype) *const pP) |
| void | **[removeFromParents](Classes/classmodel_1_1_simplex_child.md#function-removefromparents)**(const [ParentSimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplextype) *const pP) |
| [ParentContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-parentcontainertype) & | **[parents](Classes/classmodel_1_1_simplex_child.md#function-parents)**() |
| const [ParentContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-parentcontainertype) & | **[parents](Classes/classmodel_1_1_simplex_child.md#function-parents)**() const |
| const [SiblingsContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-siblingscontainertype) & | **[siblings](Classes/classmodel_1_1_simplex_child.md#function-siblings)**() const |
| [SiblingsContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-siblingscontainertype) & | **[siblings](Classes/classmodel_1_1_simplex_child.md#function-siblings)**() |
| bool | **[isBoundarySimplex](Classes/classmodel_1_1_simplex_child.md#function-isboundarysimplex)**() const |
| bool | **[isRegionBoundarySimplex](Classes/classmodel_1_1_simplex_child.md#function-isregionboundarysimplex)**() const |
| bool | **[isInRegion](Classes/classmodel_1_1_simplex_child.md#function-isinregion)**(const size_t & rID) const |
| std::set< size_t > | **[regionIDs](Classes/classmodel_1_1_simplex_child.md#function-regionids)**() const |

**Public Functions inherited from [model::StaticID< SimplexBase< _dim, order > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< SimplexBase< _dim, order > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <short int dim>
class model::Simplex< dim, 0 >;
```

## Public Types Documentation

### enum @18

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| order | =0|   |




### enum @19

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| nVertices | =SimplexTraits<dim,order>::nVertices|   |




### enum @20

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| nFaces | =SimplexTraits<dim,order>::nFaces|   |




### typedef SimplexIDType

```cpp
typedef SimplexTraits<dim,order>::SimplexIDType model::Simplex< dim, 0 >::SimplexIDType;
```


## Public Functions Documentation

### function Simplex

```cpp
Simplex(
    SimplicialMesh< dim > *const m,
    const SimplexIDType & vIN
)
```


vINthe (possibly unsorted) ID of this [Simplex](Classes/classmodel_1_1_simplex.md)


Constructur performs the following operations:

-1 Adds this to the [SimplexObserver](Classes/structmodel_1_1_simplex_observer.md)


### function ~Simplex

```cpp
~Simplex()
```


### function boundaryNeighbors

```cpp
std::set< const Simplex< dim, 0 > * > boundaryNeighbors() const
```


### function outNormal

```cpp
Eigen::Matrix< double, dim, 1 > outNormal() const
```


### function outNormal

```cpp
Eigen::Matrix< double, dim, 1 > outNormal(
    const size_t & rID
) const
```


## Public Attributes Documentation

### variable P0

```cpp
const Eigen::Matrix< double, dim, 1 > P0;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000