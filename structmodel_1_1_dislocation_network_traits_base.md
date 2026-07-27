---
title: model::DislocationNetworkTraitsBase

---

# model::DislocationNetworkTraitsBase



 [More...](#detailed-description)


`#include <DislocationNetworkTraits.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[MeshLocation](Classes/structmodel_1_1_dislocation_network_traits_base.md#enum-meshlocation)** { outsideMesh =-1, insideMesh =0, onMeshBoundary =1, onRegionBoundary =2} |
| typedef [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LoopNetworkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnetworktype)**  |
| typedef [DislocationLoop](Classes/classmodel_1_1_dislocation_loop.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LoopType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looptype)**  |
| typedef [DislocationLoopNode](Classes/classmodel_1_1_dislocation_loop_node.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LoopNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnodetype)**  |
| typedef [DislocationLoopLink](Classes/classmodel_1_1_dislocation_loop_link.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LoopLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looplinktype)**  |
| typedef [DislocationNode](Classes/classmodel_1_1_dislocation_node.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[NetworkNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networknodetype)**  |
| typedef [DislocationSegment](Classes/classmodel_1_1_dislocation_segment.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[NetworkLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networklinktype)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[LatticeVectorType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-latticevectortype)**  |
| typedef [ReciprocalLatticeVector](Classes/classmodel_1_1_reciprocal_lattice_vector.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[ReciprocalLatticeVectorType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-reciprocallatticevectortype)**  |
| typedef [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[ReciprocalLatticeDirectionType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-reciprocallatticedirectiontype)**  |
| typedef [RationalLatticeDirection](Classes/structmodel_1_1_rational_lattice_direction.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[RationalLatticeDirectionType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-rationallatticedirectiontype)**  |
| typedef [RationalLatticeDirectionType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-rationallatticedirectiontype) | **[FlowType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-flowtype)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim), 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-vectordim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim)-1, 1 > | **[VectorLowerDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-vectorlowerdim)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim), [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[MatrixDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-matrixdim)**  |
| typedef [Grain](Classes/classmodel_1_1_grain.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[GrainType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-graintype)**  |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[GlidePlaneType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-glideplanetype)**  |
| typedef [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< [dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim) > | **[PeriodicGlidePlaneType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-periodicglideplanetype)**  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_dislocation_network_traits_base.md#variable-dim)**  |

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

Updated on 2026-07-27 at 18:56:10 +0000