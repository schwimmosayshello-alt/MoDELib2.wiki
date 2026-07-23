---
title: model::Simplex< dim, dim >

---

# model::Simplex< dim, dim >



 [More...](#detailed-description)


`#include <Simplex.h>`

Inherits from [model::SimplexParent< dim, dim >](Classes/structmodel_1_1_simplex_parent.md), [model::SimplexBase< dim, dim >](Classes/structmodel_1_1_simplex_base.md), std::array< Simplex< dim, order-1 > >, nFaces >, [model::StaticID< SimplexBase< _dim, order > >](Classes/classmodel_1_1_static_i_d.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@21](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#enum-@21)** { order =dim} |
| enum| **[@22](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#enum-@22)** { nVertices =SimplexTraits<dim,order>::nVertices} |
| enum| **[@23](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#enum-@23)** { nFaces =SimplexTraits<dim,order>::nFaces} |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#enumvalue-order) >::[SimplexIDType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-simplexidtype) | **[SimplexIDType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-simplexidtype)**  |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#enumvalue-order)-1 > | **[ChildSimplexType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-childsimplextype)**  |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#enumvalue-order)-1 >::[SimplexIDType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-simplexidtype) | **[ChildIDType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-childidtype)**  |
| typedef [MeshRegion](Classes/structmodel_1_1_mesh_region.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > | **[MeshRegionType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-meshregiontype)**  |
| typedef [MeshRegionObserver](Classes/structmodel_1_1_mesh_region_observer.md)< [MeshRegionType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-meshregiontype) > | **[MeshRegionObserverType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-meshregionobservertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Simplex](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-simplex)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const m, const [SimplexIDType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-simplexidtype) & vIN, const int regionID =0) |
| | **[~Simplex](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-~simplex)**() |
| size_t | **[childOrder](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-childorder)**(const [ChildIDType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-childidtype) & childID) const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< int > | **[boundaryFaces](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-boundaryfaces)**() const |
| bool | **[isBoundarySimplex](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-isboundarysimplex)**() const |
| bool | **[isRegionBoundarySimplex](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-isregionboundarysimplex)**() const |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)+1, 1 > | **[pos2bary](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-pos2bary)**(const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 1 > & P) const |
| void | **[convexDelaunaynSearch](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-convexdelaunaynsearch)**(const bool & searchAllRegions, const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 1 > & P, std::pair< bool, const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > * > & lastSearched, std::set< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > * > & searchSet) const |
| Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)+1, 1 > | **[faceLineIntersection](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-facelineintersection)**(const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)+1, 1 > & bary0, const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)+1, 1 > & bary1, const int & faceID) const |
| std::set< size_t > | **[regionIDs](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#function-regionids)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [MeshRegionType](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#typedef-meshregiontype) > | **[region](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#variable-region)** <br>Shared pointer to MeshRegioin containing *this.  |
| const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)+1, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)+1 > | **[p2b](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#variable-p2b)** <br>The position to barycentric-coordinate transformation matrix.  |
| const Eigen::Matrix< double, [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)+1 > | **[nda](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#variable-nda)** <br>The column matrix of face normals.  |
| const double | **[vol0](Classes/classmodel_1_1_simplex_3_01dim_00_01dim_01_4.md#variable-vol0)**  |

## Additional inherited members

**Public Functions inherited from [model::SimplexParent< dim, dim >](Classes/structmodel_1_1_simplex_parent.md)**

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

**Public Attributes inherited from [model::SimplexParent< dim, dim >](Classes/structmodel_1_1_simplex_parent.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[nFaces](Classes/structmodel_1_1_simplex_parent.md#variable-nfaces)**  |
| const Eigen::Matrix< double, dim+1, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[b2p](Classes/structmodel_1_1_simplex_parent.md#variable-b2p)** <br>The barycentric-coordinate to position transformation matrix.  |

**Public Types inherited from [model::SimplexBase< dim, dim >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexTraitsType](Classes/structmodel_1_1_simplex_base.md#typedef-simplextraitstype)**  |

**Public Functions inherited from [model::SimplexBase< dim, dim >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[SimplexBase](Classes/structmodel_1_1_simplex_base.md#function-simplexbase)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const m, const [SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype) & vIN) |
| [SimplexObserverBase](Classes/structmodel_1_1_simplex_observer_base.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > & | **[observer](Classes/structmodel_1_1_simplex_base.md#function-observer)**() |
| std::array< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 0 > *, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[vertices](Classes/structmodel_1_1_simplex_base.md#function-vertices)**() const |

**Public Attributes inherited from [model::SimplexBase< dim, dim >](Classes/structmodel_1_1_simplex_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr short int | **[dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)**  |
| [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const | **[mesh](Classes/structmodel_1_1_simplex_base.md#variable-mesh)**  |
| const [SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype) | **[xID](Classes/structmodel_1_1_simplex_base.md#variable-xid)**  |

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

Updated on 2026-07-23 at 17:34:06 +0000