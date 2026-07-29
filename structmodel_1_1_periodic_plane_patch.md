---

![Diagram](images/structmodel_1_1_periodic_plane_patch__inherit__graph.jpg)
title: model::PeriodicPlanePatch

---

# model::PeriodicPlanePatch



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

Inherits from [model::StaticID< PeriodicPlanePatch< dim > >](classmodel_1_1_static_i_d), std::vector< std::shared_ptr< PeriodicPlaneEdge< dim > > >, [model::StaticID< PeriodicPlanePatch< dim > >](classmodel_1_1_static_i_d), std::vector< std::shared_ptr< PeriodicPlaneEdge< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_plane_patch#typedef-vectordim)**  |
| typedef [VectorDim](structmodel_1_1_periodic_plane_patch#typedef-vectordim) | **[KeyType](structmodel_1_1_periodic_plane_patch#typedef-keytype)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_periodic_plane_patch#typedef-vectorlowerdim)**  |
| typedef [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > | **[CompareType](structmodel_1_1_periodic_plane_patch#typedef-comparetype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > > > | **[PeriodicPlaneEdgeContainerType](structmodel_1_1_periodic_plane_patch#typedef-periodicplaneedgecontainertype)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_plane_patch#typedef-vectordim)**  |
| typedef [VectorDim](structmodel_1_1_periodic_plane_patch#typedef-vectordim) | **[KeyType](structmodel_1_1_periodic_plane_patch#typedef-keytype)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_periodic_plane_patch#typedef-vectorlowerdim)**  |
| typedef [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > | **[CompareType](structmodel_1_1_periodic_plane_patch#typedef-comparetype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > > > | **[PeriodicPlaneEdgeContainerType](structmodel_1_1_periodic_plane_patch#typedef-periodicplaneedgecontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch#function-periodicplanepatch)**([PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim > * const periodicPatchBoundary_in, const [VectorDim](structmodel_1_1_periodic_plane_patch#typedef-vectordim) & shift_in) |
| | **[~PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch#function-~periodicplanepatch)**() |
| void | **[addMeshIntersections](structmodel_1_1_periodic_plane_patch#function-addmeshintersections)**(const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & bms) |
| const [PeriodicPlaneEdgeContainerType](structmodel_1_1_periodic_plane_patch#typedef-periodicplaneedgecontainertype) & | **[edges](structmodel_1_1_periodic_plane_patch#function-edges)**() const |
| std::shared_ptr< [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > > | **[edgeOnFaces](structmodel_1_1_periodic_plane_patch#function-edgeonfaces)**(const std::set< const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > * > & faces) const |
| int | **[contains](structmodel_1_1_periodic_plane_patch#function-contains)**(const [VectorLowerDim](structmodel_1_1_periodic_plane_patch#typedef-vectorlowerdim) & test) const |
| | **[PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch#function-periodicplanepatch)**([PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim > * const periodicPatchBoundary_in, const [VectorDim](structmodel_1_1_periodic_plane_patch#typedef-vectordim) & shift_in) |
| | **[~PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch#function-~periodicplanepatch)**() |
| void | **[addMeshIntersections](structmodel_1_1_periodic_plane_patch#function-addmeshintersections)**(const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & bms) |
| const [PeriodicPlaneEdgeContainerType](structmodel_1_1_periodic_plane_patch#typedef-periodicplaneedgecontainertype) & | **[edges](structmodel_1_1_periodic_plane_patch#function-edges)**() const |
| std::shared_ptr< [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > > | **[edgeOnFaces](structmodel_1_1_periodic_plane_patch#function-edgeonfaces)**(const std::set< const [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > * > & faces) const |
| int | **[contains](structmodel_1_1_periodic_plane_patch#function-contains)**(const [VectorLowerDim](structmodel_1_1_periodic_plane_patch#typedef-vectorlowerdim) & test) const |
| bool | **[isRightHandedBoundary](structmodel_1_1_periodic_plane_patch#function-isrighthandedboundary)**(const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & bnd, const [Plane](structmodel_1_1_plane)< dim > & plane) |
| bool | **[isRightHandedBoundary](structmodel_1_1_periodic_plane_patch#function-isrighthandedboundary)**(const [BoundingMeshSegments](structmodel_1_1_bounding_mesh_segments)< dim > & , const [Plane](structmodel_1_1_plane)< dim > & ) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim > *const | **[patchBoundary](structmodel_1_1_periodic_plane_patch#variable-patchboundary)**  |
| const [VectorDim](structmodel_1_1_periodic_plane_patch#typedef-vectordim) | **[shift](structmodel_1_1_periodic_plane_patch#variable-shift)**  |
| const std::shared_ptr< [GlidePlane](structmodel_1_1_glide_plane)< dim > > | **[glidePlane](structmodel_1_1_periodic_plane_patch#variable-glideplane)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< PeriodicPlanePatch< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPlanePatch< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::StaticID< PeriodicPlanePatch< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPlanePatch< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-07-29 at 15:53:54 +0000
