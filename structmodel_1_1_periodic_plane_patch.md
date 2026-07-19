---
title: model::PeriodicPlanePatch

---

# model::PeriodicPlanePatch



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

Inherits from [model::StaticID< PeriodicPlanePatch< dim > >](Classes/classmodel_1_1_static_i_d.md), std::vector< std::shared_ptr< PeriodicPlaneEdge< dim > > >, [model::StaticID< PeriodicPlanePatch< dim > >](Classes/classmodel_1_1_static_i_d.md), std::vector< std::shared_ptr< PeriodicPlaneEdge< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectordim)**  |
| typedef [VectorDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectordim) | **[KeyType](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-keytype)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectorlowerdim)**  |
| typedef [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > | **[CompareType](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-comparetype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > > > | **[PeriodicPlaneEdgeContainerType](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-periodicplaneedgecontainertype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectordim)**  |
| typedef [VectorDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectordim) | **[KeyType](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-keytype)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectorlowerdim)**  |
| typedef [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > | **[CompareType](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-comparetype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > > > | **[PeriodicPlaneEdgeContainerType](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-periodicplaneedgecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md#function-periodicplanepatch)**([PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim > * const periodicPatchBoundary_in, const [VectorDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectordim) & shift_in) |
| | **[~PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md#function-~periodicplanepatch)**() |
| void | **[addMeshIntersections](Classes/structmodel_1_1_periodic_plane_patch.md#function-addmeshintersections)**(const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & bms) |
| const [PeriodicPlaneEdgeContainerType](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-periodicplaneedgecontainertype) & | **[edges](Classes/structmodel_1_1_periodic_plane_patch.md#function-edges)**() const |
| std::shared_ptr< [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > > | **[edgeOnFaces](Classes/structmodel_1_1_periodic_plane_patch.md#function-edgeonfaces)**(const std::set< const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > * > & faces) const |
| int | **[contains](Classes/structmodel_1_1_periodic_plane_patch.md#function-contains)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectorlowerdim) & test) const |
| | **[PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md#function-periodicplanepatch)**([PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim > * const periodicPatchBoundary_in, const [VectorDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectordim) & shift_in) |
| | **[~PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md#function-~periodicplanepatch)**() |
| void | **[addMeshIntersections](Classes/structmodel_1_1_periodic_plane_patch.md#function-addmeshintersections)**(const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & bms) |
| const [PeriodicPlaneEdgeContainerType](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-periodicplaneedgecontainertype) & | **[edges](Classes/structmodel_1_1_periodic_plane_patch.md#function-edges)**() const |
| std::shared_ptr< [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > > | **[edgeOnFaces](Classes/structmodel_1_1_periodic_plane_patch.md#function-edgeonfaces)**(const std::set< const [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > * > & faces) const |
| int | **[contains](Classes/structmodel_1_1_periodic_plane_patch.md#function-contains)**(const [VectorLowerDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectorlowerdim) & test) const |
| bool | **[isRightHandedBoundary](Classes/structmodel_1_1_periodic_plane_patch.md#function-isrighthandedboundary)**(const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & bnd, const [Plane](Classes/structmodel_1_1_plane.md)< dim > & plane) |
| bool | **[isRightHandedBoundary](Classes/structmodel_1_1_periodic_plane_patch.md#function-isrighthandedboundary)**(const [BoundingMeshSegments](Classes/structmodel_1_1_bounding_mesh_segments.md)< dim > & , const [Plane](Classes/structmodel_1_1_plane.md)< dim > & ) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim > *const | **[patchBoundary](Classes/structmodel_1_1_periodic_plane_patch.md#variable-patchboundary)**  |
| const [VectorDim](Classes/structmodel_1_1_periodic_plane_patch.md#typedef-vectordim) | **[shift](Classes/structmodel_1_1_periodic_plane_patch.md#variable-shift)**  |
| const std::shared_ptr< [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > > | **[glidePlane](Classes/structmodel_1_1_periodic_plane_patch.md#variable-glideplane)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< PeriodicPlanePatch< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPlanePatch< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::StaticID< PeriodicPlanePatch< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPlanePatch< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <int dim>
struct model::PeriodicPlanePatch;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicPlanePatch< dim >::VectorDim;
```


### typedef KeyType

```cpp
typedef VectorDim model::PeriodicPlanePatch< dim >::KeyType;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicPlanePatch< dim >::VectorLowerDim;
```


### typedef CompareType

```cpp
typedef CompareVectorsByComponent<double,dim,float> model::PeriodicPlanePatch< dim >::CompareType;
```


### typedef PeriodicPlaneEdgeContainerType

```cpp
typedef std::vector<std::shared_ptr<PeriodicPlaneEdge<dim> > > model::PeriodicPlanePatch< dim >::PeriodicPlaneEdgeContainerType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicPlanePatch< dim >::VectorDim;
```


### typedef KeyType

```cpp
typedef VectorDim model::PeriodicPlanePatch< dim >::KeyType;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicPlanePatch< dim >::VectorLowerDim;
```


### typedef CompareType

```cpp
typedef CompareVectorsByComponent<double,dim,float> model::PeriodicPlanePatch< dim >::CompareType;
```


### typedef PeriodicPlaneEdgeContainerType

```cpp
typedef std::vector<std::shared_ptr<PeriodicPlaneEdge<dim> > > model::PeriodicPlanePatch< dim >::PeriodicPlaneEdgeContainerType;
```


## Public Functions Documentation

### function PeriodicPlanePatch

```cpp
PeriodicPlanePatch(
    PeriodicPatchBoundary< dim > * const periodicPatchBoundary_in,
    const VectorDim & shift_in
)
```


### function ~PeriodicPlanePatch

```cpp
~PeriodicPlanePatch()
```


### function addMeshIntersections

```cpp
void addMeshIntersections(
    const BoundingMeshSegments< dim > & bms
)
```


### function edges

```cpp
const PeriodicPlaneEdgeContainerType & edges() const
```


### function edgeOnFaces

```cpp
std::shared_ptr< PeriodicPlaneEdge< dim > > edgeOnFaces(
    const std::set< const PlanarMeshFace< dim > * > & faces
) const
```


### function contains

```cpp
int contains(
    const VectorLowerDim & test
) const
```


### function PeriodicPlanePatch

```cpp
PeriodicPlanePatch(
    PeriodicPatchBoundary< dim > * const periodicPatchBoundary_in,
    const VectorDim & shift_in
)
```


### function ~PeriodicPlanePatch

```cpp
~PeriodicPlanePatch()
```


### function addMeshIntersections

```cpp
void addMeshIntersections(
    const BoundingMeshSegments< dim > & bms
)
```


### function edges

```cpp
const PeriodicPlaneEdgeContainerType & edges() const
```


### function edgeOnFaces

```cpp
std::shared_ptr< PeriodicPlaneEdge< dim > > edgeOnFaces(
    const std::set< const PlanarMeshFace< dim > * > & faces
) const
```


### function contains

```cpp
int contains(
    const VectorLowerDim & test
) const
```


### function isRightHandedBoundary

```cpp
static bool isRightHandedBoundary(
    const BoundingMeshSegments< dim > & bnd,
    const Plane< dim > & plane
)
```


### function isRightHandedBoundary

```cpp
static bool isRightHandedBoundary(
    const BoundingMeshSegments< dim > & ,
    const Plane< dim > & 
)
```


## Public Attributes Documentation

### variable patchBoundary

```cpp
PeriodicPatchBoundary< dim > *const patchBoundary;
```


### variable shift

```cpp
const VectorDim shift;
```


### variable glidePlane

```cpp
const std::shared_ptr< GlidePlane< dim > > glidePlane;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000