---

![Diagram](images/structmodel_1_1_periodic_plane_edge__coll__graph.jpg)
title: model::PeriodicPlaneEdge

---

# model::PeriodicPlaneEdge



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_plane_edge#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_periodic_plane_edge#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](structmodel_1_1_periodic_plane_edge#typedef-vectorlowerdim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge#function-periodicplaneedge)**(const [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > *const patch_in, const std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >> & source_in, const std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >> & sink_in, const std::shared_ptr< const [MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment)< dim >> meshIntersection_in, const short int & edgeID_in) |
| | **[~PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge#function-~periodicplaneedge)**() |
| [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_periodic_plane_edge#function-tag)**() const |
| | **[PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge#function-periodicplaneedge)**(const [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > *const patch_in, const std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >> & source_in, const std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim >> & sink_in, const std::shared_ptr< const [MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment)< dim >> meshIntersection_in, const short int & edgeID_in) |
| | **[~PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge#function-~periodicplaneedge)**() |
| [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_periodic_plane_edge#function-tag)**() const |
| [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * | **[nextUntwinned](structmodel_1_1_periodic_plane_edge#function-nextuntwinned)**() const |
| [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * | **[prevUntwinned](structmodel_1_1_periodic_plane_edge#function-prevuntwinned)**() const |
| template <typename T \> <br>[std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorLowerDim](structmodel_1_1_periodic_plane_edge#typedef-vectorlowerdim), const T *const  > > | **[trimPolygon](structmodel_1_1_periodic_plane_edge#function-trimpolygon)**(const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorLowerDim](structmodel_1_1_periodic_plane_edge#typedef-vectorlowerdim), const T *const >> & polyPoints) const |
| bool | **[periodicFacesInSameGrain](structmodel_1_1_periodic_plane_edge#function-periodicfacesinsamegrain)**(const std::shared_ptr< const [MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment)< dim >> meshIntersection_in) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > *const | **[patch](structmodel_1_1_periodic_plane_edge#variable-patch)**  |
| const std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim > > | **[source](structmodel_1_1_periodic_plane_edge#variable-source)**  |
| const std::shared_ptr< [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim > > | **[sink](structmodel_1_1_periodic_plane_edge#variable-sink)**  |
| const std::shared_ptr< const [MeshBoundarySegment](classmodel_1_1_mesh_boundary_segment)< dim > > | **[meshIntersection](structmodel_1_1_periodic_plane_edge#variable-meshintersection)**  |
| const short int | **[edgeID](structmodel_1_1_periodic_plane_edge#variable-edgeid)**  |
| const [VectorDim](structmodel_1_1_periodic_plane_edge#typedef-vectordim) | **[deltaShift](structmodel_1_1_periodic_plane_edge#variable-deltashift)**  |
| [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * | **[next](structmodel_1_1_periodic_plane_edge#variable-next)**  |
| [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * | **[prev](structmodel_1_1_periodic_plane_edge#variable-prev)**  |
| [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > * | **[twin](structmodel_1_1_periodic_plane_edge#variable-twin)**  |
| const bool | **[isPeriodicEdge](structmodel_1_1_periodic_plane_edge#variable-isperiodicedge)**  |
| const [VectorLowerDim](structmodel_1_1_periodic_plane_edge#typedef-vectorlowerdim) | **[outNormal](structmodel_1_1_periodic_plane_edge#variable-outnormal)**  |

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


the string "i->j" where i is [source()](structmodel_1_1_periodic_plane_edge#variable-source)->sID and j=[sink()](structmodel_1_1_periodic_plane_edge#variable-sink)->sID

the string "i->j" where i is [source()](structmodel_1_1_periodic_plane_edge#variable-source)->sID and j=[sink()](structmodel_1_1_periodic_plane_edge#variable-sink)->sID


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


the string "i->j" where i is [source()](structmodel_1_1_periodic_plane_edge#variable-source)->sID and j=[sink()](structmodel_1_1_periodic_plane_edge#variable-sink)->sID

the string "i->j" where i is [source()](structmodel_1_1_periodic_plane_edge#variable-source)->sID and j=[sink()](structmodel_1_1_periodic_plane_edge#variable-sink)->sID


### function nextUntwinned

```cpp
PeriodicPlaneEdge< dim > * nextUntwinned() const
```


the string "i->j" where i is [source()](structmodel_1_1_periodic_plane_edge#variable-source)->sID and j=[sink()](structmodel_1_1_periodic_plane_edge#variable-sink)->sID


### function prevUntwinned

```cpp
PeriodicPlaneEdge< dim > * prevUntwinned() const
```


the string "i->j" where i is [source()](structmodel_1_1_periodic_plane_edge#variable-source)->sID and j=[sink()](structmodel_1_1_periodic_plane_edge#variable-sink)->sID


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

Updated on 2026-07-29 at 15:56:19 +0000
