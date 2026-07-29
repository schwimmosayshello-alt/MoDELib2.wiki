---

![Diagram](images/structmodel_1_1_dislocation_network_traits_base__coll__graph.jpg)
title: model::DislocationNetworkTraitsBase

---

# model::DislocationNetworkTraitsBase



 [More...](#detailed-description)


`#include <DislocationNetworkTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[MeshLocation](structmodel_1_1_dislocation_network_traits_base#enum-meshlocation)** { outsideMesh =-1, insideMesh =0, onMeshBoundary =1, onRegionBoundary =2} |
| typedef [DislocationNetwork](classmodel_1_1_dislocation_network)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LoopNetworkType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnetworktype)**  |
| typedef [DislocationLoop](classmodel_1_1_dislocation_loop)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LoopType](structmodel_1_1_dislocation_network_traits_base#typedef-looptype)**  |
| typedef [DislocationLoopNode](classmodel_1_1_dislocation_loop_node)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LoopNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnodetype)**  |
| typedef [DislocationLoopLink](classmodel_1_1_dislocation_loop_link)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LoopLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-looplinktype)**  |
| typedef [DislocationNode](classmodel_1_1_dislocation_node)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[NetworkNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-networknodetype)**  |
| typedef [DislocationSegment](classmodel_1_1_dislocation_segment)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[NetworkLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-networklinktype)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[LatticeVectorType](structmodel_1_1_dislocation_network_traits_base#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](classmodel_1_1_reciprocal_lattice_vector)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[ReciprocalLatticeVectorType](structmodel_1_1_dislocation_network_traits_base#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[ReciprocalLatticeDirectionType](structmodel_1_1_dislocation_network_traits_base#typedef-reciprocallatticedirectiontype)**  |
| typedef [RationalLatticeDirection](structmodel_1_1_rational_lattice_direction)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[RationalLatticeDirectionType](structmodel_1_1_dislocation_network_traits_base#typedef-rationallatticedirectiontype)**  |
| typedef [RationalLatticeDirectionType](structmodel_1_1_dislocation_network_traits_base#typedef-rationallatticedirectiontype) | **[FlowType](structmodel_1_1_dislocation_network_traits_base#typedef-flowtype)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim), 1 > | **[VectorDim](structmodel_1_1_dislocation_network_traits_base#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim)-1, 1 > | **[VectorLowerDim](structmodel_1_1_dislocation_network_traits_base#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim), [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[MatrixDim](structmodel_1_1_dislocation_network_traits_base#typedef-matrixdim)**  |
| typedef [Grain](classmodel_1_1_grain)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[GrainType](structmodel_1_1_dislocation_network_traits_base#typedef-graintype)**  |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[GlidePlaneType](structmodel_1_1_dislocation_network_traits_base#typedef-glideplanetype)**  |
| typedef [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< [dim](structmodel_1_1_dislocation_network_traits_base#variable-dim) > | **[PeriodicGlidePlaneType](structmodel_1_1_dislocation_network_traits_base#typedef-periodicglideplanetype)**  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_dislocation_network_traits_base#variable-dim)**  |

## Detailed Description

```cpp
template <int _dim>
struct model::DislocationNetworkTraitsBase;
```

## Public Types Documentation

### enum MeshLocation

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| outsideMesh | =-1|   |
| insideMesh | =0|   |
| onMeshBoundary | =1|   |
| onRegionBoundary | =2|   |




### typedef LoopNetworkType

```cpp
typedef DislocationNetwork<dim> model::DislocationNetworkTraitsBase< _dim >::LoopNetworkType;
```


### typedef LoopType

```cpp
typedef DislocationLoop<dim> model::DislocationNetworkTraitsBase< _dim >::LoopType;
```


### typedef LoopNodeType

```cpp
typedef DislocationLoopNode<dim> model::DislocationNetworkTraitsBase< _dim >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef DislocationLoopLink<dim> model::DislocationNetworkTraitsBase< _dim >::LoopLinkType;
```


### typedef NetworkNodeType

```cpp
typedef DislocationNode<dim> model::DislocationNetworkTraitsBase< _dim >::NetworkNodeType;
```


### typedef NetworkLinkType

```cpp
typedef DislocationSegment<dim> model::DislocationNetworkTraitsBase< _dim >::NetworkLinkType;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::DislocationNetworkTraitsBase< _dim >::LatticeVectorType;
```


### typedef ReciprocalLatticeVectorType

```cpp
typedef ReciprocalLatticeVector<dim> model::DislocationNetworkTraitsBase< _dim >::ReciprocalLatticeVectorType;
```


### typedef ReciprocalLatticeDirectionType

```cpp
typedef ReciprocalLatticeDirection<dim> model::DislocationNetworkTraitsBase< _dim >::ReciprocalLatticeDirectionType;
```


### typedef RationalLatticeDirectionType

```cpp
typedef RationalLatticeDirection<dim> model::DislocationNetworkTraitsBase< _dim >::RationalLatticeDirectionType;
```


### typedef FlowType

```cpp
typedef RationalLatticeDirectionType model::DislocationNetworkTraitsBase< _dim >::FlowType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DislocationNetworkTraitsBase< _dim >::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef Eigen::Matrix<double,dim-1,1> model::DislocationNetworkTraitsBase< _dim >::VectorLowerDim;
```


### typedef MatrixDim

```cpp
typedef Eigen::Matrix<double,dim,dim> model::DislocationNetworkTraitsBase< _dim >::MatrixDim;
```


### typedef GrainType

```cpp
typedef Grain<dim> model::DislocationNetworkTraitsBase< _dim >::GrainType;
```


### typedef GlidePlaneType

```cpp
typedef GlidePlane<dim> model::DislocationNetworkTraitsBase< _dim >::GlidePlaneType;
```


### typedef PeriodicGlidePlaneType

```cpp
typedef PeriodicGlidePlane<dim> model::DislocationNetworkTraitsBase< _dim >::PeriodicGlidePlaneType;
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =_dim;
```


-------------------------------

Updated on 2026-07-29 at 15:53:54 +0000
