---

![Diagram](images/classmodel_1_1_simplex__inherit__graph.jpg)
title: model::Simplex

---

# model::Simplex



 [More...](#detailed-description)


`#include <Simplex.h>`

Inherits from [model::SimplexParent< dim, order >](structmodel_1_1_simplex_parent), [model::SimplexBase< dim, order >](structmodel_1_1_simplex_base), [model::SimplexChild< dim, order >](classmodel_1_1_simplex_child), std::array< Simplex< dim, order-1 > >, nFaces >, [model::StaticID< SimplexBase< _dim, order > >](classmodel_1_1_static_i_d)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) >::[SimplexIDType](classmodel_1_1_simplex#typedef-simplexidtype) | **[SimplexIDType](classmodel_1_1_simplex#typedef-simplexidtype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order)-1 > | **[ChildSimplexType](classmodel_1_1_simplex#typedef-childsimplextype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order)-1 >::[SimplexIDType](classmodel_1_1_simplex#typedef-simplexidtype) | **[ChildIDType](classmodel_1_1_simplex#typedef-childidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Simplex](classmodel_1_1_simplex#function-simplex)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const m, const [SimplexIDType](classmodel_1_1_simplex#typedef-simplexidtype) & vIN) |
| | **[~Simplex](classmodel_1_1_simplex#function-~simplex)**() |
| size_t | **[childOrder](classmodel_1_1_simplex#function-childorder)**(const [ChildIDType](classmodel_1_1_simplex#typedef-childidtype) & childID) const |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[boundaryFaces](classmodel_1_1_simplex#function-boundaryfaces)**() const |
| std::set< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > * > | **[spouses](classmodel_1_1_simplex#function-spouses)**() const |
| std::set< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > * > | **[boundaryNeighbors](classmodel_1_1_simplex#function-boundaryneighbors)**() const |
| std::set< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > * > | **[regionBoundaryNeighbors](classmodel_1_1_simplex#function-regionboundaryneighbors)**() const |
| Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim), 1 > | **[outNormal](classmodel_1_1_simplex#function-outnormal)**() const |
| Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim), 1 > | **[outNormal](classmodel_1_1_simplex#function-outnormal)**(const size_t & rID) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[nVertices](classmodel_1_1_simplex#variable-nvertices)**  |
| constexpr int | **[nFaces](classmodel_1_1_simplex#variable-nfaces)**  |
| double | **[vol0](classmodel_1_1_simplex#variable-vol0)**  |

## Additional inherited members

**Public Functions inherited from [model::SimplexParent< dim, order >](structmodel_1_1_simplex_parent)**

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

**Public Attributes inherited from [model::SimplexParent< dim, order >](structmodel_1_1_simplex_parent)**

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, dim+1, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices > | **[b2p](structmodel_1_1_simplex_parent#variable-b2p)** <br>The barycentric-coordinate to position transformation matrix.  |

**Public Types inherited from [model::SimplexBase< dim, order >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > | **[SimplexTraitsType](structmodel_1_1_simplex_base#typedef-simplextraitstype)**  |

**Public Functions inherited from [model::SimplexBase< dim, order >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| | **[SimplexBase](structmodel_1_1_simplex_base#function-simplexbase)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const m, const [SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype) & vIN) |
| [SimplexObserverBase](structmodel_1_1_simplex_observer_base)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > & | **[observer](structmodel_1_1_simplex_base#function-observer)**() |
| std::array< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), 0 > *, [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) >::nVertices > | **[vertices](structmodel_1_1_simplex_base#function-vertices)**() const |

**Public Attributes inherited from [model::SimplexBase< dim, order >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr short int | **[dim](structmodel_1_1_simplex_base#variable-dim)**  |
| [SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const | **[mesh](structmodel_1_1_simplex_base#variable-mesh)**  |
| const [SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype) | **[xID](structmodel_1_1_simplex_base#variable-xid)**  |

**Public Types inherited from [model::SimplexChild< dim, order >](classmodel_1_1_simplex_child)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype) | **[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::SimplexIDType, const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > *const  > | **[SiblingsContainerType](classmodel_1_1_simplex_child#typedef-siblingscontainertype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::[SimplexType](classmodel_1_1_simplex_child#typedef-simplextype) | **[ParentSimplexType](classmodel_1_1_simplex_child#typedef-parentsimplextype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::SimplexIDType, const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)+1 > *const  > | **[ParentContainerType](classmodel_1_1_simplex_child#typedef-parentcontainertype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order)+1 >::SimplexIDType | **[ParentSimplexIDType](classmodel_1_1_simplex_child#typedef-parentsimplexidtype)**  |

**Public Functions inherited from [model::SimplexChild< dim, order >](classmodel_1_1_simplex_child)**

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

-1 inserts *this into the [SimplexObserver](structmodel_1_1_simplex_observer)

-2 inserts this into children Simplices


### function ~Simplex

```cpp
~Simplex()
```


Destructor performs the following operations:

-1 removes this in [SimplexObserver](structmodel_1_1_simplex_observer)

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

Updated on 2026-07-29 at 15:48:49 +0000
