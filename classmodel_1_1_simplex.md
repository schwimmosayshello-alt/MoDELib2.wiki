---
title: model::Simplex

---

# model::Simplex



 [More...](#detailed-description)


`#include <Simplex.h>`

Inherits from [model::SimplexParent< dim, order >](Classes/structmodel_1_1_simplex_parent.md), [model::SimplexBase< dim, order >](Classes/structmodel_1_1_simplex_base.md), [model::SimplexChild< dim, order >](Classes/classmodel_1_1_simplex_child.md), std::array< Simplex< dim, order-1 > >, nFaces >, [model::StaticID< SimplexBase< _dim, order > >](Classes/classmodel_1_1_static_i_d.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) >::[SimplexIDType](Classes/classmodel_1_1_simplex.md#typedef-simplexidtype) | **[SimplexIDType](Classes/classmodel_1_1_simplex.md#typedef-simplexidtype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order)-1 > | **[ChildSimplexType](Classes/classmodel_1_1_simplex.md#typedef-childsimplextype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order)-1 >::[SimplexIDType](Classes/classmodel_1_1_simplex.md#typedef-simplexidtype) | **[ChildIDType](Classes/classmodel_1_1_simplex.md#typedef-childidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Simplex](Classes/classmodel_1_1_simplex.md#function-simplex)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const m, const [SimplexIDType](Classes/classmodel_1_1_simplex.md#typedef-simplexidtype) & vIN) |
| | **[~Simplex](Classes/classmodel_1_1_simplex.md#function-~simplex)**() |
| size_t | **[childOrder](Classes/classmodel_1_1_simplex.md#function-childorder)**(const [ChildIDType](Classes/classmodel_1_1_simplex.md#typedef-childidtype) & childID) const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[boundaryFaces](Classes/classmodel_1_1_simplex.md#function-boundaryfaces)**() const |
| std::set< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > * > | **[spouses](Classes/classmodel_1_1_simplex.md#function-spouses)**() const |
| std::set< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > * > | **[boundaryNeighbors](Classes/classmodel_1_1_simplex.md#function-boundaryneighbors)**() const |
| std::set< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > * > | **[regionBoundaryNeighbors](Classes/classmodel_1_1_simplex.md#function-regionboundaryneighbors)**() const |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 1 > | **[outNormal](Classes/classmodel_1_1_simplex.md#function-outnormal)**() const |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 1 > | **[outNormal](Classes/classmodel_1_1_simplex.md#function-outnormal)**(const size_t & rID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[nVertices](Classes/classmodel_1_1_simplex.md#variable-nvertices)**  |
| constexpr int | **[nFaces](Classes/classmodel_1_1_simplex.md#variable-nfaces)**  |
| double | **[vol0](Classes/classmodel_1_1_simplex.md#variable-vol0)**  |

## Additional inherited members

**Public Functions inherited from [model::SimplexParent< dim, order >](Classes/structmodel_1_1_simplex_parent.md)**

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

**Public Attributes inherited from [model::SimplexParent< dim, order >](Classes/structmodel_1_1_simplex_parent.md)**

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, dim+1, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[b2p](Classes/structmodel_1_1_simplex_parent.md#variable-b2p)** <br>The barycentric-coordinate to position transformation matrix.  |

**Public Types inherited from [model::SimplexBase< dim, order >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexTraitsType](Classes/structmodel_1_1_simplex_base.md#typedef-simplextraitstype)**  |

**Public Functions inherited from [model::SimplexBase< dim, order >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[SimplexBase](Classes/structmodel_1_1_simplex_base.md#function-simplexbase)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const m, const [SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype) & vIN) |
| [SimplexObserverBase](Classes/structmodel_1_1_simplex_observer_base.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > & | **[observer](Classes/structmodel_1_1_simplex_base.md#function-observer)**() |
| std::array< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 0 > *, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[vertices](Classes/structmodel_1_1_simplex_base.md#function-vertices)**() const |

**Public Attributes inherited from [model::SimplexBase< dim, order >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr short int | **[dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)**  |
| [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const | **[mesh](Classes/structmodel_1_1_simplex_base.md#variable-mesh)**  |
| const [SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype) | **[xID](Classes/structmodel_1_1_simplex_base.md#variable-xid)**  |

**Public Types inherited from [model::SimplexChild< dim, order >](Classes/classmodel_1_1_simplex_child.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype) | **[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::SimplexIDType, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order) > *const  > | **[SiblingsContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-siblingscontainertype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::[SimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-simplextype) | **[ParentSimplexType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplextype)**  |
| typedef std::map< typename [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::SimplexIDType, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 > *const  > | **[ParentContainerType](Classes/classmodel_1_1_simplex_child.md#typedef-parentcontainertype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order)+1 >::SimplexIDType | **[ParentSimplexIDType](Classes/classmodel_1_1_simplex_child.md#typedef-parentsimplexidtype)**  |

**Public Functions inherited from [model::SimplexChild< dim, order >](Classes/classmodel_1_1_simplex_child.md)**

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
template <short int dim,
short int order>
class model::Simplex;
```

## Public Types Documentation

### typedef SimplexIDType

```cpp
typedef SimplexTraits<dim,order>::SimplexIDType model::Simplex< dim, order >::SimplexIDType;
```


### typedef ChildSimplexType

```cpp
typedef Simplex<dim,order-1> model::Simplex< dim, order >::ChildSimplexType;
```


### typedef ChildIDType

```cpp
typedef SimplexTraits<dim,order-1>::SimplexIDType model::Simplex< dim, order >::ChildIDType;
```


## Public Functions Documentation

### function Simplex

```cpp
Simplex(
    SimplicialMesh< dim > *const m,
    const SimplexIDType & vIN
)
```


vINthe (possibly unsorted) ID of this


Constructur performs the following operations:

-1 inserts *this into the [SimplexObserver](Classes/structmodel_1_1_simplex_observer.md)

-2 inserts this into children Simplices


### function ~Simplex

```cpp
~Simplex()
```


Destructor performs the following operations:

-1 removes this in [SimplexObserver](Classes/structmodel_1_1_simplex_observer.md)

-2 remove this fomr children parentContainers


### function childOrder

```cpp
size_t childOrder(
    const ChildIDType & childID
) const
```


### function boundaryFaces

```cpp
std::vector< int > boundaryFaces() const
```


### function spouses

```cpp
std::set< const Simplex< dim, order > * > spouses() const
```


the set of Simplices sharing children with this


### function boundaryNeighbors

```cpp
std::set< const Simplex< dim, order > * > boundaryNeighbors() const
```


### function regionBoundaryNeighbors

```cpp
std::set< const Simplex< dim, order > * > regionBoundaryNeighbors() const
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

### variable nVertices

```cpp
static constexpr int nVertices =SimplexTraits<dim,order>::nVertices;
```


### variable nFaces

```cpp
static constexpr int nFaces =SimplexTraits<dim,order>::nFaces;
```


### variable vol0

```cpp
double vol0;
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000