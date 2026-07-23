---
title: model::PeriodicPlaneEdge

---

# model::PeriodicPlaneEdge



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_plane_edge.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_periodic_plane_edge.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_periodic_plane_edge.md#typedef-vectorlowerdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md#function-periodicplaneedge)**(const [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > *const patch_in, const std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >> & source_in, const std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >> & sink_in, const std::shared_ptr< const [MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md)< dim >> meshIntersection_in, const short int & edgeID_in) |
| | **[~PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md#function-~periodicplaneedge)**() |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_periodic_plane_edge.md#function-tag)**() const |
| | **[PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md#function-periodicplaneedge)**(const [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > *const patch_in, const std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >> & source_in, const std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim >> & sink_in, const std::shared_ptr< const [MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md)< dim >> meshIntersection_in, const short int & edgeID_in) |
| | **[~PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md#function-~periodicplaneedge)**() |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_periodic_plane_edge.md#function-tag)**() const |
| [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * | **[nextUntwinned](Classes/structmodel_1_1_periodic_plane_edge.md#function-nextuntwinned)**() const |
| [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * | **[prevUntwinned](Classes/structmodel_1_1_periodic_plane_edge.md#function-prevuntwinned)**() const |
| template <typename T \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorLowerDim](Classes/structmodel_1_1_periodic_plane_edge.md#typedef-vectorlowerdim), const T *const  > > | **[trimPolygon](Classes/structmodel_1_1_periodic_plane_edge.md#function-trimpolygon)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorLowerDim](Classes/structmodel_1_1_periodic_plane_edge.md#typedef-vectorlowerdim), const T *const >> & polyPoints) const |
| bool | **[periodicFacesInSameGrain](Classes/structmodel_1_1_periodic_plane_edge.md#function-periodicfacesinsamegrain)**(const std::shared_ptr< const [MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md)< dim >> meshIntersection_in) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > *const | **[patch](Classes/structmodel_1_1_periodic_plane_edge.md#variable-patch)**  |
| const std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim > > | **[source](Classes/structmodel_1_1_periodic_plane_edge.md#variable-source)**  |
| const std::shared_ptr< [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim > > | **[sink](Classes/structmodel_1_1_periodic_plane_edge.md#variable-sink)**  |
| const std::shared_ptr< const [MeshBoundarySegment](Classes/classmodel_1_1_mesh_boundary_segment.md)< dim > > | **[meshIntersection](Classes/structmodel_1_1_periodic_plane_edge.md#variable-meshintersection)**  |
| const short int | **[edgeID](Classes/structmodel_1_1_periodic_plane_edge.md#variable-edgeid)**  |
| const [VectorDim](Classes/structmodel_1_1_periodic_plane_edge.md#typedef-vectordim) | **[deltaShift](Classes/structmodel_1_1_periodic_plane_edge.md#variable-deltashift)**  |
| [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * | **[next](Classes/structmodel_1_1_periodic_plane_edge.md#variable-next)**  |
| [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * | **[prev](Classes/structmodel_1_1_periodic_plane_edge.md#variable-prev)**  |
| [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > * | **[twin](Classes/structmodel_1_1_periodic_plane_edge.md#variable-twin)**  |
| const bool | **[isPeriodicEdge](Classes/structmodel_1_1_periodic_plane_edge.md#variable-isperiodicedge)**  |
| const [VectorLowerDim](Classes/structmodel_1_1_periodic_plane_edge.md#typedef-vectorlowerdim) | **[outNormal](Classes/structmodel_1_1_periodic_plane_edge.md#variable-outnormal)**  |

## Detailed Description

```cpp
template <int dim>
struct model::PeriodicPlaneEdge;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicPlaneEdge< dim >::VectorDim;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::PeriodicPlaneEdge< dim >::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicPlaneEdge< dim >::VectorLowerDim;
```


## Public Functions Documentation

### function PeriodicPlaneEdge

```cpp
PeriodicPlaneEdge(
    const PeriodicPlanePatch< dim > *const patch_in,
    const std::shared_ptr< PeriodicPlaneNode< dim >> & source_in,
    const std::shared_ptr< PeriodicPlaneNode< dim >> & sink_in,
    const std::shared_ptr< const MeshBoundarySegment< dim >> meshIntersection_in,
    const short int & edgeID_in
)
```


### function ~PeriodicPlaneEdge

```cpp
~PeriodicPlaneEdge()
```


### function tag

```cpp
std::string tag() const
```


the string "i->j" where i is [source()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-source)->sID and j=[sink()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-sink)->sID

the string "i->j" where i is [source()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-source)->sID and j=[sink()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-sink)->sID


### function PeriodicPlaneEdge

```cpp
PeriodicPlaneEdge(
    const PeriodicPlanePatch< dim > *const patch_in,
    const std::shared_ptr< PeriodicPlaneNode< dim >> & source_in,
    const std::shared_ptr< PeriodicPlaneNode< dim >> & sink_in,
    const std::shared_ptr< const MeshBoundarySegment< dim >> meshIntersection_in,
    const short int & edgeID_in
)
```


### function ~PeriodicPlaneEdge

```cpp
~PeriodicPlaneEdge()
```


### function tag

```cpp
std::string tag() const
```


the string "i->j" where i is [source()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-source)->sID and j=[sink()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-sink)->sID

the string "i->j" where i is [source()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-source)->sID and j=[sink()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-sink)->sID


### function nextUntwinned

```cpp
PeriodicPlaneEdge< dim > * nextUntwinned() const
```


the string "i->j" where i is [source()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-source)->sID and j=[sink()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-sink)->sID


### function prevUntwinned

```cpp
PeriodicPlaneEdge< dim > * prevUntwinned() const
```


the string "i->j" where i is [source()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-source)->sID and j=[sink()](Classes/structmodel_1_1_periodic_plane_edge.md#variable-sink)->sID


### function trimPolygon

```cpp
template <typename T >
inline std::vector< std::pair< VectorLowerDim, const T *const  > > trimPolygon(
    const std::vector< std::pair< VectorLowerDim, const T *const >> & polyPoints
) const
```


### function periodicFacesInSameGrain

```cpp
static bool periodicFacesInSameGrain(
    const std::shared_ptr< const MeshBoundarySegment< dim >> meshIntersection_in
)
```


## Public Attributes Documentation

### variable patch

```cpp
const PeriodicPlanePatch< dim > *const patch;
```


### variable source

```cpp
const std::shared_ptr< PeriodicPlaneNode< dim > > source;
```


### variable sink

```cpp
const std::shared_ptr< PeriodicPlaneNode< dim > > sink;
```


### variable meshIntersection

```cpp
const std::shared_ptr< const MeshBoundarySegment< dim > > meshIntersection;
```


### variable edgeID

```cpp
const short int edgeID;
```


### variable deltaShift

```cpp
const VectorDim deltaShift;
```


### variable next

```cpp
PeriodicPlaneEdge< dim > * next;
```


### variable prev

```cpp
PeriodicPlaneEdge< dim > * prev;
```


### variable twin

```cpp
PeriodicPlaneEdge< dim > * twin;
```


### variable isPeriodicEdge

```cpp
const bool isPeriodicEdge;
```


### variable outNormal

```cpp
const VectorLowerDim outNormal;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000