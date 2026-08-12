---

![Diagram](images/classmodel_1_1_simplex_3_01dim_00_01dim_01_4__inherit__graph.jpg)
title: model::Simplex< dim, dim >

---

# model::Simplex< dim, dim >



 [More...](#detailed-description)


`#include <Simplex.h>`

Inherits from [model::SimplexParent< dim, dim >](structmodel_1_1_simplex_parent), [model::SimplexBase< dim, dim >](structmodel_1_1_simplex_base), std::array< Simplex< dim, order-1 > >, nFaces >, [model::StaticID< SimplexBase< _dim, order > >](classmodel_1_1_static_i_d)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@21](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#enum-@21)** { order =dim} |
| enum| **[@22](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#enum-@22)** { nVertices =SimplexTraits<dim,order>::nVertices} |
| enum| **[@23](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#enum-@23)** { nFaces =SimplexTraits<dim,order>::nFaces} |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#enumvalue-order) >::[SimplexIDType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-simplexidtype) | **[SimplexIDType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-simplexidtype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#enumvalue-order)-1 > | **[ChildSimplexType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-childsimplextype)**  |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#enumvalue-order)-1 >::[SimplexIDType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-simplexidtype) | **[ChildIDType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-childidtype)**  |
| typedef [MeshRegion](structmodel_1_1_mesh_region)< [dim](structmodel_1_1_simplex_base#variable-dim) > | **[MeshRegionType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-meshregiontype)**  |
| typedef [MeshRegionObserver](structmodel_1_1_mesh_region_observer)< [MeshRegionType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-meshregiontype) > | **[MeshRegionObserverType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-meshregionobservertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Simplex](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-simplex)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const m, const [SimplexIDType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-simplexidtype) & vIN, const int regionID =0) |
| | **[~Simplex](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-~simplex)**() |
| size_t | **[childOrder](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-childorder)**(const [ChildIDType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-childidtype) & childID) const |
| [std::vector](infinite_displacement_8m#function-vector)< int > | **[boundaryFaces](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-boundaryfaces)**() const |
| bool | **[isBoundarySimplex](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-isboundarysimplex)**() const |
| bool | **[isRegionBoundarySimplex](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-isregionboundarysimplex)**() const |
| Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim)+1, 1 > | **[pos2bary](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-pos2bary)**(const Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim), 1 > & P) const |
| void | **[convexDelaunaynSearch](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-convexdelaunaynsearch)**(const bool & searchAllRegions, const Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim), 1 > & P, std::pair< bool, const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), [dim](structmodel_1_1_simplex_base#variable-dim) > * > & lastSearched, std::set< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), [dim](structmodel_1_1_simplex_base#variable-dim) > * > & searchSet) const |
| Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim)+1, 1 > | **[faceLineIntersection](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-facelineintersection)**(const Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim)+1, 1 > & bary0, const Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim)+1, 1 > & bary1, const int & faceID) const |
| std::set< size_t > | **[regionIDs](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#function-regionids)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [MeshRegionType](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#typedef-meshregiontype) > | **[region](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#variable-region)** <br>Shared pointer to MeshRegioin containing *this.  |
| const Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim)+1, [dim](structmodel_1_1_simplex_base#variable-dim)+1 > | **[p2b](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#variable-p2b)** <br>The position to barycentric-coordinate transformation matrix.  |
| const Eigen::Matrix< double, [dim](structmodel_1_1_simplex_base#variable-dim), [dim](structmodel_1_1_simplex_base#variable-dim)+1 > | **[nda](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#variable-nda)** <br>The column matrix of face normals.  |
| const double | **[vol0](classmodel_1_1_simplex_3_01dim_00_01dim_01_4#variable-vol0)**  |

## Additional inherited members

**Public Functions inherited from [model::SimplexParent< dim, dim >](structmodel_1_1_simplex_parent)**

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

**Public Attributes inherited from [model::SimplexParent< dim, dim >](structmodel_1_1_simplex_parent)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[nFaces](structmodel_1_1_simplex_parent#variable-nfaces)**  |
| const Eigen::Matrix< double, dim+1, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nVertices > | **[b2p](structmodel_1_1_simplex_parent#variable-b2p)** <br>The barycentric-coordinate to position transformation matrix.  |

**Public Types inherited from [model::SimplexBase< dim, dim >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > | **[SimplexTraitsType](structmodel_1_1_simplex_base#typedef-simplextraitstype)**  |

**Public Functions inherited from [model::SimplexBase< dim, dim >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| | **[SimplexBase](structmodel_1_1_simplex_base#function-simplexbase)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const m, const [SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype) & vIN) |
| [SimplexObserverBase](structmodel_1_1_simplex_observer_base)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > & | **[observer](structmodel_1_1_simplex_base#function-observer)**() |
| std::array< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), 0 > *, [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) >::nVertices > | **[vertices](structmodel_1_1_simplex_base#function-vertices)**() const |

**Public Attributes inherited from [model::SimplexBase< dim, dim >](structmodel_1_1_simplex_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr short int | **[dim](structmodel_1_1_simplex_base#variable-dim)**  |
| [SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const | **[mesh](structmodel_1_1_simplex_base#variable-mesh)**  |
| const [SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype) | **[xID](structmodel_1_1_simplex_base#variable-xid)**  |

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
class model::Simplex< dim, dim >;
```

## Public Types Documentation

### enum @21

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| order | =dim|   |




### enum @22

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| nVertices | =SimplexTraits<dim,order>::nVertices|   |




### enum @23

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| nFaces | =SimplexTraits<dim,order>::nFaces|   |




### typedef SimplexIDType

```cpp
typedef SimplexTraits<dim,order>::SimplexIDType model::Simplex< dim, dim >::SimplexIDType;
```


### typedef ChildSimplexType

```cpp
typedef Simplex<dim,order-1> model::Simplex< dim, dim >::ChildSimplexType;
```


### typedef ChildIDType

```cpp
typedef SimplexTraits<dim,order-1>::SimplexIDType model::Simplex< dim, dim >::ChildIDType;
```


### typedef MeshRegionType

```cpp
typedef MeshRegion<dim> model::Simplex< dim, dim >::MeshRegionType;
```


### typedef MeshRegionObserverType

```cpp
typedef MeshRegionObserver<MeshRegionType> model::Simplex< dim, dim >::MeshRegionObserverType;
```


## Public Functions Documentation

### function Simplex

```cpp
Simplex(
    SimplicialMesh< dim > *const m,
    const SimplexIDType & vIN,
    const int regionID =0
)
```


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


### function isBoundarySimplex

```cpp
bool isBoundarySimplex() const
```


### function isRegionBoundarySimplex

```cpp
bool isRegionBoundarySimplex() const
```


### function pos2bary

```cpp
Eigen::Matrix< double, dim+1, 1 > pos2bary(
    const Eigen::Matrix< double, dim, 1 > & P
) const
```


### function convexDelaunaynSearch

```cpp
void convexDelaunaynSearch(
    const bool & searchAllRegions,
    const Eigen::Matrix< double, dim, 1 > & P,
    std::pair< bool, const Simplex< dim, dim > * > & lastSearched,
    std::set< const Simplex< dim, dim > * > & searchSet
) const
```


### function faceLineIntersection

```cpp
Eigen::Matrix< double, dim+1, 1 > faceLineIntersection(
    const Eigen::Matrix< double, dim+1, 1 > & bary0,
    const Eigen::Matrix< double, dim+1, 1 > & bary1,
    const int & faceID
) const
```


bary0barycentric coordinate of the initial point on the line 

P1barycentric coordinate of the final point on the line 

faceIDthe ID of the face 

The barycentric cooridinate of the point on the line bary0->bary1 that intersects the facedID-face. If the line bary0->bary1 in on the face, the mean point between bary0 and bary1 is returned.


### function regionIDs

```cpp
std::set< size_t > regionIDs() const
```


## Public Attributes Documentation

### variable region

```cpp
const std::shared_ptr< MeshRegionType > region;
```

Shared pointer to MeshRegioin containing *this. 

### variable p2b

```cpp
const Eigen::Matrix< double, dim+1, dim+1 > p2b;
```

The position to barycentric-coordinate transformation matrix. 

### variable nda

```cpp
const Eigen::Matrix< double, dim, dim+1 > nda;
```

The column matrix of face normals. 

### variable vol0

```cpp
const double vol0;
```


-------------------------------

Updated on 2026-08-12 at 15:50:55 +0000
