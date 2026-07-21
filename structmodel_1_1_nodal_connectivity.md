---
title: model::NodalConnectivity

---

# model::NodalConnectivity



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > | **[PeriodicPlaneEdgeType](Classes/structmodel_1_1_nodal_connectivity.md#typedef-periodicplaneedgetype)**  |
| typedef [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > | **[PeriodicPlaneEdgeType](Classes/structmodel_1_1_nodal_connectivity.md#typedef-periodicplaneedgetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NodalConnectivity](Classes/structmodel_1_1_nodal_connectivity.md#function-nodalconnectivity)**() |
| | **[NodalConnectivity](Classes/structmodel_1_1_nodal_connectivity.md#function-nodalconnectivity)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [PeriodicPlaneEdgeType](Classes/structmodel_1_1_nodal_connectivity.md#typedef-periodicplaneedgetype) * | **[inEdge](Classes/structmodel_1_1_nodal_connectivity.md#variable-inedge)**  |
| [PeriodicPlaneEdgeType](Classes/structmodel_1_1_nodal_connectivity.md#typedef-periodicplaneedgetype) * | **[outEdge](Classes/structmodel_1_1_nodal_connectivity.md#variable-outedge)**  |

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

Updated on 2026-07-21 at 18:38:10 +0000