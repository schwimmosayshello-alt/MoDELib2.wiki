---

![Diagram](images/classmodel_1_1_periodic_plane_node__inherit__graph.jpg)
title: model::PeriodicPlaneNode

---

# model::PeriodicPlaneNode



 [More...](#detailed-description)


`#include <PeriodicGlidePlane.h>`

Inherits from [model::StaticID< PeriodicPlaneNode< dim > >](classmodel_1_1_static_i_d), Eigen::Matrix< double, dim-1, 1 >, [model::StaticID< PeriodicPlaneNode< dim > >](classmodel_1_1_static_i_d), Eigen::Matrix< double, dim-1, 1 >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](classmodel_1_1_periodic_plane_node#typedef-vectorlowerdim)**  |
| typedef [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim > | **[PeriodicPlaneNodeType](classmodel_1_1_periodic_plane_node#typedef-periodicplanenodetype)**  |
| typedef [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > | **[PeriodicPlaneEdgeType](classmodel_1_1_periodic_plane_node#typedef-periodicplaneedgetype)**  |
| typedef [NodalConnectivity](structmodel_1_1_nodal_connectivity)< dim > | **[NodalConnectivityType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitytype)**  |
| typedef std::map< size_t, [NodalConnectivity](structmodel_1_1_nodal_connectivity)< dim > > | **[NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype)**  |
| typedef std::set< [PeriodicPlaneEdgeType](classmodel_1_1_periodic_plane_node#typedef-periodicplaneedgetype) * > | **[InOutEdgeContainerType](classmodel_1_1_periodic_plane_node#typedef-inoutedgecontainertype)**  |
| typedef [VectorLowerDim](classmodel_1_1_periodic_plane_node#typedef-vectorlowerdim) | **[KeyType](classmodel_1_1_periodic_plane_node#typedef-keytype)**  |
| typedef [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim-1, float > | **[CompareType](classmodel_1_1_periodic_plane_node#typedef-comparetype)**  |
| typedef Eigen::Matrix< double, dim-1, 1 > | **[VectorLowerDim](classmodel_1_1_periodic_plane_node#typedef-vectorlowerdim)**  |
| typedef [PeriodicPlaneNode](classmodel_1_1_periodic_plane_node)< dim > | **[PeriodicPlaneNodeType](classmodel_1_1_periodic_plane_node#typedef-periodicplanenodetype)**  |
| typedef [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > | **[PeriodicPlaneEdgeType](classmodel_1_1_periodic_plane_node#typedef-periodicplaneedgetype)**  |
| typedef [NodalConnectivity](structmodel_1_1_nodal_connectivity)< dim > | **[NodalConnectivityType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitytype)**  |
| typedef std::map< size_t, [NodalConnectivity](structmodel_1_1_nodal_connectivity)< dim > > | **[NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype)**  |
| typedef std::set< [PeriodicPlaneEdgeType](classmodel_1_1_periodic_plane_node#typedef-periodicplaneedgetype) * > | **[InOutEdgeContainerType](classmodel_1_1_periodic_plane_node#typedef-inoutedgecontainertype)**  |
| typedef [VectorLowerDim](classmodel_1_1_periodic_plane_node#typedef-vectorlowerdim) | **[KeyType](classmodel_1_1_periodic_plane_node#typedef-keytype)**  |
| typedef [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim-1, float > | **[CompareType](classmodel_1_1_periodic_plane_node#typedef-comparetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PeriodicPlaneNode](classmodel_1_1_periodic_plane_node#function-periodicplanenode)**([PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim > * const , const [VectorLowerDim](classmodel_1_1_periodic_plane_node#typedef-vectorlowerdim) & pos) |
| void | **[addLink](classmodel_1_1_periodic_plane_node#function-addlink)**([PeriodicPlaneEdgeType](classmodel_1_1_periodic_plane_node#typedef-periodicplaneedgetype) *const link) |
| void | **[removeLink](classmodel_1_1_periodic_plane_node#function-removelink)**([PeriodicPlaneEdgeType](classmodel_1_1_periodic_plane_node#typedef-periodicplaneedgetype) *const link) |
| const [NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype) & | **[patchConnectivities](classmodel_1_1_periodic_plane_node#function-patchconnectivities)**() const |
| [NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype) & | **[patchConnectivities](classmodel_1_1_periodic_plane_node#function-patchconnectivities)**() |
| const [NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype) & | **[neighborConnectivities](classmodel_1_1_periodic_plane_node#function-neighborconnectivities)**() const |
| [NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype) & | **[neighborConnectivities](classmodel_1_1_periodic_plane_node#function-neighborconnectivities)**() |
| [InOutEdgeContainerType](classmodel_1_1_periodic_plane_node#typedef-inoutedgecontainertype) | **[inEdges](classmodel_1_1_periodic_plane_node#function-inedges)**() const |
| [InOutEdgeContainerType](classmodel_1_1_periodic_plane_node#typedef-inoutedgecontainertype) | **[outEdges](classmodel_1_1_periodic_plane_node#function-outedges)**() const |
| | **[PeriodicPlaneNode](classmodel_1_1_periodic_plane_node#function-periodicplanenode)**([PeriodicPatchBoundary](structmodel_1_1_periodic_patch_boundary)< dim > * const , const [VectorLowerDim](classmodel_1_1_periodic_plane_node#typedef-vectorlowerdim) & pos) |
| void | **[addLink](classmodel_1_1_periodic_plane_node#function-addlink)**([PeriodicPlaneEdgeType](classmodel_1_1_periodic_plane_node#typedef-periodicplaneedgetype) *const link) |
| void | **[removeLink](classmodel_1_1_periodic_plane_node#function-removelink)**([PeriodicPlaneEdgeType](classmodel_1_1_periodic_plane_node#typedef-periodicplaneedgetype) *const link) |
| const [NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype) & | **[patchConnectivities](classmodel_1_1_periodic_plane_node#function-patchconnectivities)**() const |
| [NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype) & | **[patchConnectivities](classmodel_1_1_periodic_plane_node#function-patchconnectivities)**() |
| const [NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype) & | **[neighborConnectivities](classmodel_1_1_periodic_plane_node#function-neighborconnectivities)**() const |
| [NodalConnectivityContainerType](classmodel_1_1_periodic_plane_node#typedef-nodalconnectivitycontainertype) & | **[neighborConnectivities](classmodel_1_1_periodic_plane_node#function-neighborconnectivities)**() |
| [InOutEdgeContainerType](classmodel_1_1_periodic_plane_node#typedef-inoutedgecontainertype) | **[inEdges](classmodel_1_1_periodic_plane_node#function-inedges)**() const |
| [InOutEdgeContainerType](classmodel_1_1_periodic_plane_node#typedef-inoutedgecontainertype) | **[outEdges](classmodel_1_1_periodic_plane_node#function-outedges)**() const |

## Additional inherited members

**Public Functions inherited from [model::StaticID< PeriodicPlaneNode< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPlaneNode< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::StaticID< PeriodicPlaneNode< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< PeriodicPlaneNode< dim > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-08-04 at 19:58:18 +0000
