---

![Diagram](images/classmodel_1_1_simplex_3_01dim_00_010_01_4__inherit__graph.jpg)
title: model::Simplex< dim, 0 >

---

# model::Simplex< dim, 0 >



 [More...](#detailed-description)


`#include <Simplex.h>`

Inherits from [model::SimplexBase< dim, 0 >](structmodel_1_1_simplex_base), [model::SimplexChild< dim, 0 >](classmodel_1_1_simplex_child), [model::StaticID< SimplexBase< _dim, order > >](classmodel_1_1_static_i_d), std::map< SimplexTraits< dim, order+1 >::SimplexIDType, const Simplex< dim, order+1 > *const >

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@18](classmodel_1_1_simplex_3_01dim_00_010_01_4#enum-@18)** { order =0} |
| enum| **[@19](classmodel_1_1_simplex_3_01dim_00_010_01_4#enum-@19)** { nVertices =SimplexTraits<dim,order>::nVertices} |
| enum| **[@20](classmodel_1_1_simplex_3_01dim_00_010_01_4#enum-@20)** { nFaces =SimplexTraits<dim,order>::nFaces} |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](classmodel_1_1_simplex_3_01dim_00_010_01_4#enumvalue-order) >::[SimplexIDType](classmodel_1_1_simplex_3_01dim_00_010_01_4#typedef-simplexidtype) | **[SimplexIDType](classmodel_1_1_simplex_3_01dim_00_010_01_4#typedef-simplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Simplex](classmodel_1_1_simplex_3_01dim_00_010_01_4#function-simplex)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const m, const [SimplexIDType](classmodel_1_1_simplex_3_01dim_00_010_01_4#typedef-simplexidtype) & vIN) |
| | **[~Simplex](classmodel_1_1_simplex_3_01dim_00_010_01_4#function-~simplex)**() |
| std::set< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), 0 > * > | **[boundaryNeighbors](classmodel_1_1_simplex_3_01dim_00_010_01_4#function-boundaryneighbors)**() const |
| Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim), 1 > | **[outNormal](classmodel_1_1_simplex_3_01dim_00_010_01_4#function-outnormal)**() const |
| Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim), 1 > | **[outNormal](classmodel_1_1_simplex_3_01dim_00_010_01_4#function-outnormal)**(const size_t & rID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim), 1 > | **[P0](classmodel_1_1_simplex_3_01dim_00_010_01_4#variable-p0)**  |

## Additional inherited members

**Public Types inherited from [model::SimplexBase< dim, 0 >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > | **[SimplexTraitsType](structmodel_1_1_simplex_base#typedef-simplextraitstype)**  |

**Public Functions inherited from [model::SimplexBase< dim, 0 >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| | **[SimplexBase](structmodel_1_1_simplex_base#function-simplexbase)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const m, const [SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype) & vIN) |
| [SimplexObserverBase](structmodel_1_1_simplex_observer_base)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > & | **[observer](structmodel_1_1_simplex_base#function-observer)**() |
| std::array< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), 0 > *, [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) >::nVertices > | **[vertices](structmodel_1_1_simplex_base#function-vertices)**() const |

**Public Attributes inherited from [model::SimplexBase< dim, 0 >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr short int | **[dim](structmodel_1_1_simplex_base#variable-dim)**  |
| [SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const | **[mesh](structmodel_1_1_simplex_base#variable-mesh)**  |
| const [SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype) | **[xID](structmodel_1_1_simplex_base#variable-xid)**  |

**Public Types inherited from [model::SimplexChild< dim, 0 >](classmodel_1_1_simplex_child)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype) | **[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::SimplexIDType, const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > *const  > | **[SiblingsContainerType](classmodel_1_1_simplex_child#typedef-siblingscontainertype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype) | **[ParentSimplexType](classmodel_1_1_simplex_child#typedef-parentsimplextype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::SimplexIDType, const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)+1 > *const  > | **[ParentContainerType](classmodel_1_1_simplex_child#typedef-parentcontainertype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::SimplexIDType | **[ParentSimplexIDType](classmodel_1_1_simplex_child#typedef-parentsimplexidtype)**  |

**Public Functions inherited from [model::SimplexChild< dim, 0 >](classmodel_1_1_simplex_child)**

|                | Name           |
| -------------- | -------------- |
| void | **[addToParents](classmodel_1_1_simplex_child#function-addtoparents)**(const [ParentSimplexType](classmodel_1_1_simplex_child#typedef-parentsimplextype) *const pP) |
| void | **[removeFromParents](classmodel_1_1_simplex_child#function-removefromparents)**(const [ParentSimplexType](classmodel_1_1_simplex_child#typedef-parentsimplextype) *const pP) |
| [ParentContainerType](classmodel_1_1_simplex_child#typedef-parentcontainertype) & | **[parents](classmodel_1_1_simplex_child#function-parents)**() |
| const [ParentContainerType](classmodel_1_1_simplex_child#typedef-parentcontainertype) & | **[parents](classmodel_1_1_simplex_child#function-parents)**() const |
| const [SiblingsContainerType](classmodel_1_1_simplex_child#typedef-siblingscontainertype) & | **[siblings](classmodel_1_1_simplex_child#function-siblings)**() const |
| [SiblingsContainerType](classmodel_1_1_simplex_child#typedef-siblingscontainertype) & | **[siblings](classmodel_1_1_simplex_child#function-siblings)**() |
| bool | **[isBoundarySimplex](classmodel_1_1_simplex_child#function-isboundarysimplex)**() const |
| bool | **[isRegionBoundarySimplex](classmodel_1_1_simplex_child#function-isregionboundarysimplex)**() const |
| bool | **[isInRegion](classmodel_1_1_simplex_child#function-isinregion)**(const size_t & rID) const |
| std::set< size_t > | **[regionIDs](classmodel_1_1_simplex_child#function-regionids)**() const |

**Public Functions inherited from [model::StaticID< SimplexBase< _dim, order > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< SimplexBase< _dim, order > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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


vINthe (possibly unsorted) ID of this [Simplex](classmodel_1_1_simplex)


Constructur performs the following operations:

-1 Adds this to the [SimplexObserver](structmodel_1_1_simplex_observer)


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

Updated on 2026-08-12 at 15:59:17 +0000
