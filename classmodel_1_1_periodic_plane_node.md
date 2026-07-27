---
title: model::PeriodicPlaneNode

---

# model::PeriodicPlaneNode



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

Inherits from [model::StaticID< PeriodicPlaneNode< dim > >](Classes/classmodel_1_1_static_i_d.md), Eigen::Matrix< double, dim-1, 1 >, [model::StaticID< PeriodicPlaneNode< dim > >](Classes/classmodel_1_1_static_i_d.md), Eigen::Matrix< double, dim-1, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/classmodel_1_1_periodic_plane_node.md#typedef-vectorlowerdim)**  |
| typedef [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim > | **[PeriodicPlaneNodeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplanenodetype)**  |
| typedef [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > | **[PeriodicPlaneEdgeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplaneedgetype)**  |
| typedef [NodalConnectivity](Classes/structmodel_1_1_nodal_connectivity.md)< dim > | **[NodalConnectivityType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitytype)**  |
| typedef std::map< size_t, [NodalConnectivity](Classes/structmodel_1_1_nodal_connectivity.md)< dim > > | **[NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype)**  |
| typedef std::set< [PeriodicPlaneEdgeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplaneedgetype) * > | **[InOutEdgeContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-inoutedgecontainertype)**  |
| typedef [VectorLowerDim](Classes/classmodel_1_1_periodic_plane_node.md#typedef-vectorlowerdim) | **[KeyType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-keytype)**  |
| typedef [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim-1, float > | **[CompareType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-comparetype)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](Classes/classmodel_1_1_periodic_plane_node.md#typedef-vectorlowerdim)**  |
| typedef [PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md)< dim > | **[PeriodicPlaneNodeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplanenodetype)**  |
| typedef [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > | **[PeriodicPlaneEdgeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplaneedgetype)**  |
| typedef [NodalConnectivity](Classes/structmodel_1_1_nodal_connectivity.md)< dim > | **[NodalConnectivityType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitytype)**  |
| typedef std::map< size_t, [NodalConnectivity](Classes/structmodel_1_1_nodal_connectivity.md)< dim > > | **[NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype)**  |
| typedef std::set< [PeriodicPlaneEdgeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplaneedgetype) * > | **[InOutEdgeContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-inoutedgecontainertype)**  |
| typedef [VectorLowerDim](Classes/classmodel_1_1_periodic_plane_node.md#typedef-vectorlowerdim) | **[KeyType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-keytype)**  |
| typedef [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim-1, float > | **[CompareType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-comparetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md#function-periodicplanenode)**([PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim > * const , const [VectorLowerDim](Classes/classmodel_1_1_periodic_plane_node.md#typedef-vectorlowerdim) & pos) |
| void | **[addLink](Classes/classmodel_1_1_periodic_plane_node.md#function-addlink)**([PeriodicPlaneEdgeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplaneedgetype) *const link) |
| void | **[removeLink](Classes/classmodel_1_1_periodic_plane_node.md#function-removelink)**([PeriodicPlaneEdgeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplaneedgetype) *const link) |
| const [NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype) & | **[patchConnectivities](Classes/classmodel_1_1_periodic_plane_node.md#function-patchconnectivities)**() const |
| [NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype) & | **[patchConnectivities](Classes/classmodel_1_1_periodic_plane_node.md#function-patchconnectivities)**() |
| const [NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype) & | **[neighborConnectivities](Classes/classmodel_1_1_periodic_plane_node.md#function-neighborconnectivities)**() const |
| [NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype) & | **[neighborConnectivities](Classes/classmodel_1_1_periodic_plane_node.md#function-neighborconnectivities)**() |
| [InOutEdgeContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-inoutedgecontainertype) | **[inEdges](Classes/classmodel_1_1_periodic_plane_node.md#function-inedges)**() const |
| [InOutEdgeContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-inoutedgecontainertype) | **[outEdges](Classes/classmodel_1_1_periodic_plane_node.md#function-outedges)**() const |
| | **[PeriodicPlaneNode](Classes/classmodel_1_1_periodic_plane_node.md#function-periodicplanenode)**([PeriodicPatchBoundary](Classes/structmodel_1_1_periodic_patch_boundary.md)< dim > * const , const [VectorLowerDim](Classes/classmodel_1_1_periodic_plane_node.md#typedef-vectorlowerdim) & pos) |
| void | **[addLink](Classes/classmodel_1_1_periodic_plane_node.md#function-addlink)**([PeriodicPlaneEdgeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplaneedgetype) *const link) |
| void | **[removeLink](Classes/classmodel_1_1_periodic_plane_node.md#function-removelink)**([PeriodicPlaneEdgeType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-periodicplaneedgetype) *const link) |
| const [NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype) & | **[patchConnectivities](Classes/classmodel_1_1_periodic_plane_node.md#function-patchconnectivities)**() const |
| [NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype) & | **[patchConnectivities](Classes/classmodel_1_1_periodic_plane_node.md#function-patchconnectivities)**() |
| const [NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype) & | **[neighborConnectivities](Classes/classmodel_1_1_periodic_plane_node.md#function-neighborconnectivities)**() const |
| [NodalConnectivityContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-nodalconnectivitycontainertype) & | **[neighborConnectivities](Classes/classmodel_1_1_periodic_plane_node.md#function-neighborconnectivities)**() |
| [InOutEdgeContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-inoutedgecontainertype) | **[inEdges](Classes/classmodel_1_1_periodic_plane_node.md#function-inedges)**() const |
| [InOutEdgeContainerType](Classes/classmodel_1_1_periodic_plane_node.md#typedef-inoutedgecontainertype) | **[outEdges](Classes/classmodel_1_1_periodic_plane_node.md#function-outedges)**() const |

## Additional inherited members

**Public Functions inherited from [model::StaticID< PeriodicPlaneNode< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPlaneNode< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::StaticID< PeriodicPlaneNode< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPlaneNode< dim > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <int dim>
class model::PeriodicPlaneNode;
```

## Public Types Documentation

### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicPlaneNode< dim >::VectorLowerDim;
```


### typedef PeriodicPlaneNodeType

```cpp
typedef PeriodicPlaneNode<dim> model::PeriodicPlaneNode< dim >::PeriodicPlaneNodeType;
```


### typedef PeriodicPlaneEdgeType

```cpp
typedef PeriodicPlaneEdge<dim> model::PeriodicPlaneNode< dim >::PeriodicPlaneEdgeType;
```


### typedef NodalConnectivityType

```cpp
typedef NodalConnectivity<dim> model::PeriodicPlaneNode< dim >::NodalConnectivityType;
```


### typedef NodalConnectivityContainerType

```cpp
typedef std::map<size_t,NodalConnectivity<dim> > model::PeriodicPlaneNode< dim >::NodalConnectivityContainerType;
```


### typedef InOutEdgeContainerType

```cpp
typedef std::set<PeriodicPlaneEdgeType*> model::PeriodicPlaneNode< dim >::InOutEdgeContainerType;
```


### typedef KeyType

```cpp
typedef VectorLowerDim model::PeriodicPlaneNode< dim >::KeyType;
```


### typedef CompareType

```cpp
typedef CompareVectorsByComponent<double,dim-1,float> model::PeriodicPlaneNode< dim >::CompareType;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::PeriodicPlaneNode< dim >::VectorLowerDim;
```


### typedef PeriodicPlaneNodeType

```cpp
typedef PeriodicPlaneNode<dim> model::PeriodicPlaneNode< dim >::PeriodicPlaneNodeType;
```


### typedef PeriodicPlaneEdgeType

```cpp
typedef PeriodicPlaneEdge<dim> model::PeriodicPlaneNode< dim >::PeriodicPlaneEdgeType;
```


### typedef NodalConnectivityType

```cpp
typedef NodalConnectivity<dim> model::PeriodicPlaneNode< dim >::NodalConnectivityType;
```


### typedef NodalConnectivityContainerType

```cpp
typedef std::map<size_t,NodalConnectivity<dim> > model::PeriodicPlaneNode< dim >::NodalConnectivityContainerType;
```


### typedef InOutEdgeContainerType

```cpp
typedef std::set<PeriodicPlaneEdgeType*> model::PeriodicPlaneNode< dim >::InOutEdgeContainerType;
```


### typedef KeyType

```cpp
typedef VectorLowerDim model::PeriodicPlaneNode< dim >::KeyType;
```


### typedef CompareType

```cpp
typedef CompareVectorsByComponent<double,dim-1,float> model::PeriodicPlaneNode< dim >::CompareType;
```


## Public Functions Documentation

### function PeriodicPlaneNode

```cpp
PeriodicPlaneNode(
    PeriodicPatchBoundary< dim > * const ,
    const VectorLowerDim & pos
)
```


### function addLink

```cpp
void addLink(
    PeriodicPlaneEdgeType *const link
)
```


### function removeLink

```cpp
void removeLink(
    PeriodicPlaneEdgeType *const link
)
```


### function patchConnectivities

```cpp
const NodalConnectivityContainerType & patchConnectivities() const
```


### function patchConnectivities

```cpp
NodalConnectivityContainerType & patchConnectivities()
```


### function neighborConnectivities

```cpp
const NodalConnectivityContainerType & neighborConnectivities() const
```


### function neighborConnectivities

```cpp
NodalConnectivityContainerType & neighborConnectivities()
```


### function inEdges

```cpp
InOutEdgeContainerType inEdges() const
```


### function outEdges

```cpp
InOutEdgeContainerType outEdges() const
```


### function PeriodicPlaneNode

```cpp
PeriodicPlaneNode(
    PeriodicPatchBoundary< dim > * const ,
    const VectorLowerDim & pos
)
```


### function addLink

```cpp
void addLink(
    PeriodicPlaneEdgeType *const link
)
```


### function removeLink

```cpp
void removeLink(
    PeriodicPlaneEdgeType *const link
)
```


### function patchConnectivities

```cpp
const NodalConnectivityContainerType & patchConnectivities() const
```


### function patchConnectivities

```cpp
NodalConnectivityContainerType & patchConnectivities()
```


### function neighborConnectivities

```cpp
const NodalConnectivityContainerType & neighborConnectivities() const
```


### function neighborConnectivities

```cpp
NodalConnectivityContainerType & neighborConnectivities()
```


### function inEdges

```cpp
InOutEdgeContainerType inEdges() const
```


### function outEdges

```cpp
InOutEdgeContainerType outEdges() const
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000