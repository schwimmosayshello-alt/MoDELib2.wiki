---
title: model::DislocationNode

---

# model::DislocationNode



 [More...](#detailed-description)


`#include <DislocationNode.h>`

Inherits from [model::NetworkNode< DislocationNode< dim > >](Classes/classmodel_1_1_network_node.md), [model::SplineNode< DislocationNode< dim >, dim, 0, Hermite >](Classes/classmodel_1_1_spline_node.md), [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md), std::set< TypeTraits< Derived >::LoopNodeType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationLoop](Classes/classmodel_1_1_dislocation_loop.md)< dim > > | **[TraitsType](Classes/classmodel_1_1_dislocation_node.md#typedef-traitstype)**  |
| typedef TraitsType::LoopNetworkType | **[LoopNetworkType](Classes/classmodel_1_1_dislocation_node.md#typedef-loopnetworktype)**  |
| typedef [TraitsType::LoopType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looptype) | **[LoopType](Classes/classmodel_1_1_dislocation_node.md#typedef-looptype)**  |
| typedef [TraitsType::LoopNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnodetype) | **[LoopNodeType](Classes/classmodel_1_1_dislocation_node.md#typedef-loopnodetype)**  |
| typedef [TraitsType::LoopLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looplinktype) | **[LoopLinkType](Classes/classmodel_1_1_dislocation_node.md#typedef-looplinktype)**  |
| typedef [TraitsType::NetworkNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networknodetype) | **[NetworkNodeType](Classes/classmodel_1_1_dislocation_node.md#typedef-networknodetype)**  |
| typedef [TraitsType::NetworkLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networklinktype) | **[NetworkLinkType](Classes/classmodel_1_1_dislocation_node.md#typedef-networklinktype)**  |
| typedef [TraitsType::FlowType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-flowtype) | **[FlowType](Classes/classmodel_1_1_dislocation_node.md#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim)**  |
| typedef [SplineNode](Classes/classmodel_1_1_spline_node.md)< [DislocationNode](Classes/classmodel_1_1_dislocation_node.md)< dim >, dim, 0, [Hermite](Classes/structmodel_1_1_hermite.md) > | **[SplineNodeType](Classes/classmodel_1_1_dislocation_node.md#typedef-splinenodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [NetworkNodeType](Classes/classmodel_1_1_dislocation_node.md#typedef-networknodetype) >::[MeshLocation](Classes/classmodel_1_1_dislocation_node.md#typedef-meshlocation) | **[MeshLocation](Classes/classmodel_1_1_dislocation_node.md#typedef-meshlocation)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) > | **[VectorOfNormalsType](Classes/classmodel_1_1_dislocation_node.md#typedef-vectorofnormalstype)**  |
| typedef [GlidePlane](Classes/structmodel_1_1_glide_plane.md)< dim > | **[GlidePlaneType](Classes/classmodel_1_1_dislocation_node.md#typedef-glideplanetype)**  |
| typedef std::set< const [GlidePlaneType](Classes/classmodel_1_1_dislocation_node.md#typedef-glideplanetype) * > | **[GlidePlaneContainerType](Classes/classmodel_1_1_dislocation_node.md#typedef-glideplanecontainertype)**  |
| typedef [PlanarMeshFace](Classes/structmodel_1_1_planar_mesh_face.md)< dim > | **[PlanarMeshFaceType](Classes/classmodel_1_1_dislocation_node.md#typedef-planarmeshfacetype)**  |
| typedef std::set< const [PlanarMeshFaceType](Classes/classmodel_1_1_dislocation_node.md#typedef-planarmeshfacetype) * > | **[PlanarMeshFaceContainerType](Classes/classmodel_1_1_dislocation_node.md#typedef-planarmeshfacecontainertype)**  |
| typedef [Grain](Classes/classmodel_1_1_grain.md)< dim > | **[GrainType](Classes/classmodel_1_1_dislocation_node.md#typedef-graintype)**  |
| typedef std::set< const [GrainType](Classes/classmodel_1_1_dislocation_node.md#typedef-graintype) * > | **[GrainContainerType](Classes/classmodel_1_1_dislocation_node.md#typedef-graincontainertype)**  |
| typedef Eigen::Array< double, 1, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< dim >::mSize > | **[ClimbVelocityScalarType](Classes/classmodel_1_1_dislocation_node.md#typedef-climbvelocityscalartype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationNode](Classes/classmodel_1_1_dislocation_node.md#function-dislocationnode)**([LoopNetworkType](Classes/classmodel_1_1_dislocation_node.md#typedef-loopnetworktype) * const net, const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & P, const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & V, const [ClimbVelocityScalarType](Classes/classmodel_1_1_dislocation_node.md#typedef-climbvelocityscalartype) & cvs, const double & vrc) |
| | **[DislocationNode](Classes/classmodel_1_1_dislocation_node.md#function-dislocationnode)**([LoopNetworkType](Classes/classmodel_1_1_dislocation_node.md#typedef-loopnetworktype) * const net, const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & P) |
| | **[~DislocationNode](Classes/classmodel_1_1_dislocation_node.md#function-~dislocationnode)**() |
| std::shared_ptr< [DislocationNode](Classes/classmodel_1_1_dislocation_node.md) > | **[clone](Classes/classmodel_1_1_dislocation_node.md#function-clone)**() const |
| const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > * | **[get_includingSimplex](Classes/classmodel_1_1_dislocation_node.md#function-get-includingsimplex)**(const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & X, const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > * const guess) const |
| const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > * | **[includingSimplex](Classes/classmodel_1_1_dislocation_node.md#function-includingsimplex)**() const |
| bool | **[isMovableTo](Classes/classmodel_1_1_dislocation_node.md#function-ismovableto)**(const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & X) const |
| const double & | **[velocityReduction](Classes/classmodel_1_1_dislocation_node.md#function-velocityreduction)**() const |
| bool | **[isBoundaryNode](Classes/classmodel_1_1_dislocation_node.md#function-isboundarynode)**() const |
| bool | **[isGrainBoundaryNode](Classes/classmodel_1_1_dislocation_node.md#function-isgrainboundarynode)**() const |
| void | **[updateGeometry](Classes/classmodel_1_1_dislocation_node.md#function-updategeometry)**() |
| bool | **[set_P](Classes/classmodel_1_1_dislocation_node.md#function-set-p)**(const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & ) |
| bool | **[trySet_P](Classes/classmodel_1_1_dislocation_node.md#function-tryset-p)**(const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & ) |
| const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & | **[get_V](Classes/classmodel_1_1_dislocation_node.md#function-get-v)**() const |
| std::set< [LoopType](Classes/classmodel_1_1_dislocation_node.md#typedef-looptype) * > | **[sessileLoops](Classes/classmodel_1_1_dislocation_node.md#function-sessileloops)**() const |
| [MeshLocation](Classes/classmodel_1_1_dislocation_node.md#typedef-meshlocation) | **[meshLocation](Classes/classmodel_1_1_dislocation_node.md#function-meshlocation)**() const |
| void | **[set_V](Classes/classmodel_1_1_dislocation_node.md#function-set-v)**(const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & vNew, const bool & isClimbingStep) |
| void | **[projectVelocity](Classes/classmodel_1_1_dislocation_node.md#function-projectvelocity)**(const bool & isClimbingStep) |
| [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) | **[invariantDirectionOfMotion](Classes/classmodel_1_1_dislocation_node.md#function-invariantdirectionofmotion)**() const |
| [GlidePlaneContainerType](Classes/classmodel_1_1_dislocation_node.md#typedef-glideplanecontainertype) | **[glidePlanes](Classes/classmodel_1_1_dislocation_node.md#function-glideplanes)**() const |
| [PlanarMeshFaceContainerType](Classes/classmodel_1_1_dislocation_node.md#typedef-planarmeshfacecontainertype) | **[meshFaces](Classes/classmodel_1_1_dislocation_node.md#function-meshfaces)**() const |
| bool | **[isOnExternalBoundary](Classes/classmodel_1_1_dislocation_node.md#function-isonexternalboundary)**() const |
| bool | **[isOnInternalBoundary](Classes/classmodel_1_1_dislocation_node.md#function-isoninternalboundary)**() const |
| bool | **[isOnBoundary](Classes/classmodel_1_1_dislocation_node.md#function-isonboundary)**() const |
| [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) | **[bndNormal](Classes/classmodel_1_1_dislocation_node.md#function-bndnormal)**() const |
| [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) | **[snapToGlidePlanesinPeriodic](Classes/classmodel_1_1_dislocation_node.md#function-snaptoglideplanesinperiodic)**(const [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) & P) const |
| [GrainContainerType](Classes/classmodel_1_1_dislocation_node.md#typedef-graincontainertype) | **[grains](Classes/classmodel_1_1_dislocation_node.md#function-grains)**() const |
| [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) | **[climbDirection](Classes/classmodel_1_1_dislocation_node.md#function-climbdirection)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > * | **[p_Simplex](Classes/classmodel_1_1_dislocation_node.md#variable-p-simplex)**  |
| [ClimbVelocityScalarType](Classes/classmodel_1_1_dislocation_node.md#typedef-climbvelocityscalartype) | **[climbVelocityScalar](Classes/classmodel_1_1_dislocation_node.md#variable-climbvelocityscalar)**  |
| [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) | **[velocity](Classes/classmodel_1_1_dislocation_node.md#variable-velocity)**  |
| [VectorDim](Classes/classmodel_1_1_dislocation_node.md#typedef-vectordim) | **[vOld](Classes/classmodel_1_1_dislocation_node.md#variable-vold)**  |
| double | **[velocityReductionCoeff](Classes/classmodel_1_1_dislocation_node.md#variable-velocityreductioncoeff)** <br>The previous velocity vector of *this PlanarDislocationNode.  |
| int | **[totalCappedNodes](Classes/classmodel_1_1_dislocation_node.md#variable-totalcappednodes)**  |

## Additional inherited members

**Public Types inherited from [model::NetworkNode< DislocationNode< dim > >](Classes/classmodel_1_1_network_node.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::set< [LoopLinkType](Classes/classmodel_1_1_network_node.md#typedef-looplinktype) * > | **[LoopLinkContainerType](Classes/classmodel_1_1_network_node.md#typedef-looplinkcontainertype)**  |
| typedef std::set< [LoopNodeType](Classes/classmodel_1_1_network_node.md#typedef-loopnodetype) * > | **[LoopNodeContainerType](Classes/classmodel_1_1_network_node.md#typedef-loopnodecontainertype)**  |
| typedef [NetworkBase](Classes/classmodel_1_1_network_base.md)< Derived, size_t > | **[NetworkBaseType](Classes/classmodel_1_1_network_node.md#typedef-networkbasetype)**  |
| typedef std::tuple< Derived *const,[NetworkLinkType](Classes/classmodel_1_1_network_node.md#typedef-networklinktype) *const  > | **[NeighborType](Classes/classmodel_1_1_network_node.md#typedef-neighbortype)**  |
| typedef std::map< size_t, [NeighborType](Classes/classmodel_1_1_network_node.md#typedef-neighbortype) > | **[NeighborContainerType](Classes/classmodel_1_1_network_node.md#typedef-neighborcontainertype)**  |

**Public Functions inherited from [model::NetworkNode< DislocationNode< dim > >](Classes/classmodel_1_1_network_node.md)**

|                | Name           |
| -------------- | -------------- |
| | **[NetworkNode](Classes/classmodel_1_1_network_node.md#function-networknode)**([LoopNetworkType](Classes/classmodel_1_1_network_node.md#typedef-loopnetworktype) *const loopNetwork_in) |
| | **[~NetworkNode](Classes/classmodel_1_1_network_node.md#function-~networknode)**() |
| [LoopLinkContainerType](Classes/classmodel_1_1_network_node.md#typedef-looplinkcontainertype) | **[outLoopLinks](Classes/classmodel_1_1_network_node.md#function-outlooplinks)**() const |
| [LoopLinkContainerType](Classes/classmodel_1_1_network_node.md#typedef-looplinkcontainertype) | **[inLoopLinks](Classes/classmodel_1_1_network_node.md#function-inlooplinks)**() const |
| std::set< size_t > | **[loopIDs](Classes/classmodel_1_1_network_node.md#function-loopids)**() const |
| std::set< [LoopType](Classes/classmodel_1_1_network_node.md#typedef-looptype) * > | **[loops](Classes/classmodel_1_1_network_node.md#function-loops)**() const |
| const [LoopNodeContainerType](Classes/classmodel_1_1_network_node.md#typedef-loopnodecontainertype) & | **[loopNodes](Classes/classmodel_1_1_network_node.md#function-loopnodes)**() const |
| [LoopNodeContainerType](Classes/classmodel_1_1_network_node.md#typedef-loopnodecontainertype) & | **[loopNodes](Classes/classmodel_1_1_network_node.md#function-loopnodes)**() |
| void | **[addLoopNode](Classes/classmodel_1_1_network_node.md#function-addloopnode)**([LoopNodeType](Classes/classmodel_1_1_network_node.md#typedef-loopnodetype) *const pN) |
| void | **[removeLoopNode](Classes/classmodel_1_1_network_node.md#function-removeloopnode)**([LoopNodeType](Classes/classmodel_1_1_network_node.md#typedef-loopnodetype) *const pN) |
| bool | **[isContractableTo](Classes/classmodel_1_1_network_node.md#function-iscontractableto)**(const std::shared_ptr< Derived > & ) const |
| size_t | **[gID](Classes/classmodel_1_1_network_node.md#function-gid)**() const |
| const [NeighborContainerType](Classes/classmodel_1_1_network_node.md#typedef-neighborcontainertype) & | **[neighbors](Classes/classmodel_1_1_network_node.md#function-neighbors)**() const |
| [NeighborContainerType](Classes/classmodel_1_1_network_node.md#typedef-neighborcontainertype) & | **[neighbors](Classes/classmodel_1_1_network_node.md#function-neighbors)**() |
| void | **[addToNeighborhood](Classes/classmodel_1_1_network_node.md#function-addtoneighborhood)**([NetworkLinkType](Classes/classmodel_1_1_network_node.md#typedef-networklinktype) *const pL) |
| void | **[removeFromNeighborhood](Classes/classmodel_1_1_network_node.md#function-removefromneighborhood)**([NetworkLinkType](Classes/classmodel_1_1_network_node.md#typedef-networklinktype) *const pL) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_network_node.md#function-tag)**() const |

**Public Attributes inherited from [model::NetworkNode< DislocationNode< dim > >](Classes/classmodel_1_1_network_node.md)**

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](Classes/classmodel_1_1_network_node.md#variable-verboselevel)**  |

**Public Functions inherited from [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)**

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](Classes/classmodel_1_1_c_r_t_p.md#function-crtp)**()<br>The default constructor.  |

**Protected Functions inherited from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**()<br>[A](Classes/class_a.md) reference to the derived object.  |
| Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**()<br>[A](Classes/class_a.md) pointer to the derived object.  |
| const Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**() const<br>[A](Classes/class_a.md) reference to the const derived object.  |
| const Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**() const<br>[A](Classes/class_a.md) pointer to the const derived object.  |

**Public Types inherited from [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef _KeyType | **[KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype)**  |

**Public Functions inherited from [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[NetworkBase](Classes/classmodel_1_1_network_base.md#function-networkbase)**(const [NetworkBase](Classes/classmodel_1_1_network_base.md)< LoopNetworkType, [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) > & ) =delete |
| [NetworkBase](Classes/classmodel_1_1_network_base.md) & | **[operator=](Classes/classmodel_1_1_network_base.md#function-operator=)**(const [NetworkBase](Classes/classmodel_1_1_network_base.md)< LoopNetworkType, [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) > & other) =delete |
| | **[NetworkBase](Classes/classmodel_1_1_network_base.md#function-networkbase)**(LoopNetworkType *const metwork_in, WeakPtrContainerType *const wpc, const [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) & key_in) |
| | **[~NetworkBase](Classes/classmodel_1_1_network_base.md#function-~networkbase)**() |
| const LoopNetworkType & | **[network](Classes/classmodel_1_1_network_base.md#function-network)**() const |
| LoopNetworkType & | **[network](Classes/classmodel_1_1_network_base.md#function-network)**() |
| LoopNetworkType * | **[p_network](Classes/classmodel_1_1_network_base.md#function-p-network)**() const |
| size_t | **[networkID](Classes/classmodel_1_1_network_base.md#function-networkid)**() const |

**Public Attributes inherited from [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[key](Classes/classmodel_1_1_network_base.md#variable-key)**  |


## Detailed Description

```cpp
template <int dim>
class model::DislocationNode;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationLoop<dim> > model::DislocationNode< dim >::TraitsType;
```


### typedef LoopNetworkType

```cpp
typedef TraitsType::LoopNetworkType model::DislocationNode< dim >::LoopNetworkType;
```


### typedef LoopType

```cpp
typedef TraitsType::LoopType model::DislocationNode< dim >::LoopType;
```


### typedef LoopNodeType

```cpp
typedef TraitsType::LoopNodeType model::DislocationNode< dim >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef TraitsType::LoopLinkType model::DislocationNode< dim >::LoopLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::DislocationNode< dim >::NetworkNodeType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::DislocationNode< dim >::NetworkLinkType;
```


### typedef FlowType

```cpp
typedef TraitsType::FlowType model::DislocationNode< dim >::FlowType;
```


### typedef VectorDim

```cpp
typedef TraitsType::VectorDim model::DislocationNode< dim >::VectorDim;
```


### typedef SplineNodeType

```cpp
typedef SplineNode<DislocationNode<dim>,dim,0,Hermite> model::DislocationNode< dim >::SplineNodeType;
```


### typedef MeshLocation

```cpp
typedef TypeTraits<NetworkNodeType>::MeshLocation model::DislocationNode< dim >::MeshLocation;
```


### typedef VectorOfNormalsType

```cpp
typedef std::vector<VectorDim> model::DislocationNode< dim >::VectorOfNormalsType;
```


### typedef GlidePlaneType

```cpp
typedef GlidePlane<dim> model::DislocationNode< dim >::GlidePlaneType;
```


### typedef GlidePlaneContainerType

```cpp
typedef std::set<const GlidePlaneType *> model::DislocationNode< dim >::GlidePlaneContainerType;
```


### typedef PlanarMeshFaceType

```cpp
typedef PlanarMeshFace<dim> model::DislocationNode< dim >::PlanarMeshFaceType;
```


### typedef PlanarMeshFaceContainerType

```cpp
typedef std::set<const PlanarMeshFaceType *> model::DislocationNode< dim >::PlanarMeshFaceContainerType;
```


### typedef GrainType

```cpp
typedef Grain<dim> model::DislocationNode< dim >::GrainType;
```


### typedef GrainContainerType

```cpp
typedef std::set<const GrainType*> model::DislocationNode< dim >::GrainContainerType;
```


### typedef ClimbVelocityScalarType

```cpp
typedef Eigen::Array<double,1,ClusterDynamicsParameters<dim>::mSize> model::DislocationNode< dim >::ClimbVelocityScalarType;
```


## Public Functions Documentation

### function DislocationNode

```cpp
DislocationNode(
    LoopNetworkType * const net,
    const VectorDim & P,
    const VectorDim & V,
    const ClimbVelocityScalarType & cvs,
    const double & vrc
)
```


### function DislocationNode

```cpp
DislocationNode(
    LoopNetworkType * const net,
    const VectorDim & P
)
```


### function ~DislocationNode

```cpp
~DislocationNode()
```


### function clone

```cpp
std::shared_ptr< DislocationNode > clone() const
```


### function get_includingSimplex

```cpp
const Simplex< dim, dim > * get_includingSimplex(
    const VectorDim & X,
    const Simplex< dim, dim > * const guess
) const
```


### function includingSimplex

```cpp
const Simplex< dim, dim > * includingSimplex() const
```


[A](Classes/class_a.md) pointer to the const [Simplex](Classes/classmodel_1_1_simplex.md) imcluding *this PlanarDislocationNode


### function isMovableTo

```cpp
bool isMovableTo(
    const VectorDim & X
) const
```


### function velocityReduction

```cpp
const double & velocityReduction() const
```


### function isBoundaryNode

```cpp
bool isBoundaryNode() const
```


### function isGrainBoundaryNode

```cpp
bool isGrainBoundaryNode() const
```


### function updateGeometry

```cpp
void updateGeometry()
```


### function set_P

```cpp
bool set_P(
    const VectorDim & 
)
```


### function trySet_P

```cpp
bool trySet_P(
    const VectorDim & 
)
```


### function get_V

```cpp
const VectorDim & get_V() const
```


The nodal velocity vector


### function sessileLoops

```cpp
std::set< LoopType * > sessileLoops() const
```


### function meshLocation

```cpp
MeshLocation meshLocation() const
```


the position of *this relative to the bonudary: 1 = inside mesh 2 = on mesh boundary


### function set_V

```cpp
void set_V(
    const VectorDim & vNew,
    const bool & isClimbingStep
)
```


### function projectVelocity

```cpp
void projectVelocity(
    const bool & isClimbingStep
)
```


### function invariantDirectionOfMotion

```cpp
VectorDim invariantDirectionOfMotion() const
```


the direction of alignment if all links connected to this node are geometrically aligned. Otherwise it returns the zero vector.


### function glidePlanes

```cpp
GlidePlaneContainerType glidePlanes() const
```


### function meshFaces

```cpp
PlanarMeshFaceContainerType meshFaces() const
```


### function isOnExternalBoundary

```cpp
bool isOnExternalBoundary() const
```


_isOnExternalBoundarySegment.


### function isOnInternalBoundary

```cpp
bool isOnInternalBoundary() const
```


### function isOnBoundary

```cpp
bool isOnBoundary() const
```


### function bndNormal

```cpp
VectorDim bndNormal() const
```


### function snapToGlidePlanesinPeriodic

```cpp
VectorDim snapToGlidePlanesinPeriodic(
    const VectorDim & P
) const
```


### function grains

```cpp
GrainContainerType grains() const
```


### function climbDirection

```cpp
VectorDim climbDirection() const
```


## Public Attributes Documentation

### variable p_Simplex

```cpp
const Simplex< dim, dim > * p_Simplex;
```


### variable climbVelocityScalar

```cpp
ClimbVelocityScalarType climbVelocityScalar;
```


### variable velocity

```cpp
VectorDim velocity;
```


### variable vOld

```cpp
VectorDim vOld;
```


### variable velocityReductionCoeff

```cpp
double velocityReductionCoeff;
```

The previous velocity vector of *this PlanarDislocationNode. 

### variable totalCappedNodes

```cpp
static int totalCappedNodes =0;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000