---

![Diagram](images/structmodel_1_1_nodal_connectivity__coll__graph.jpg)
title: model::NodalConnectivity

---

# model::NodalConnectivity



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > | **[PeriodicPlaneEdgeType](structmodel_1_1_nodal_connectivity#typedef-periodicplaneedgetype)**  |
| typedef [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > | **[PeriodicPlaneEdgeType](structmodel_1_1_nodal_connectivity#typedef-periodicplaneedgetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NodalConnectivity](structmodel_1_1_nodal_connectivity#function-nodalconnectivity)**() |
| | **[NodalConnectivity](structmodel_1_1_nodal_connectivity#function-nodalconnectivity)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PeriodicPlaneEdgeType](structmodel_1_1_nodal_connectivity#typedef-periodicplaneedgetype) * | **[inEdge](structmodel_1_1_nodal_connectivity#variable-inedge)**  |
| [PeriodicPlaneEdgeType](structmodel_1_1_nodal_connectivity#typedef-periodicplaneedgetype) * | **[outEdge](structmodel_1_1_nodal_connectivity#variable-outedge)**  |

## Detailed Description

```cpp
template <int dim>
struct model::NodalConnectivity;
```

## Public Types Documentation

### typedef PeriodicPlaneEdgeType

```cpp
typedef PeriodicPlaneEdge<dim> model::NodalConnectivity< dim >::PeriodicPlaneEdgeType;
```


### typedef PeriodicPlaneEdgeType

```cpp
typedef PeriodicPlaneEdge<dim> model::NodalConnectivity< dim >::PeriodicPlaneEdgeType;
```


## Public Functions Documentation

### function NodalConnectivity

```cpp
inline NodalConnectivity()
```


### function NodalConnectivity

```cpp
inline NodalConnectivity()
```


## Public Attributes Documentation

### variable inEdge

```cpp
PeriodicPlaneEdgeType * inEdge;
```


### variable outEdge

```cpp
PeriodicPlaneEdgeType * outEdge;
```


-------------------------------

Updated on 2026-10-02 at 16:59:02 +0000
