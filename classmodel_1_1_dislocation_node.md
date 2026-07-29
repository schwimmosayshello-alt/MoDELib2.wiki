---

![Diagram](images/classmodel_1_1_dislocation_node__inherit__graph.jpg)
title: model::DislocationNode

---

# model::DislocationNode



 [More...](#detailed-description)


`#include <DislocationNode.h>`

Inherits from [model::NetworkNode< DislocationNode< dim > >](classmodel_1_1_network_node), [model::SplineNode< DislocationNode< dim >, dim, 0, Hermite >](classmodel_1_1_spline_node), [model::StaticID< Derived >](classmodel_1_1_static_i_d), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base), std::set< TypeTraits< Derived >::LoopNodeType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationLoop](classmodel_1_1_dislocation_loop)< dim > > | **[TraitsType](classmodel_1_1_dislocation_node#typedef-traitstype)**  |
| typedef TraitsType::LoopNetworkType | **[LoopNetworkType](classmodel_1_1_dislocation_node#typedef-loopnetworktype)**  |
| typedef [TraitsType::LoopType](structmodel_1_1_dislocation_network_traits_base#typedef-looptype) | **[LoopType](classmodel_1_1_dislocation_node#typedef-looptype)**  |
| typedef [TraitsType::LoopNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnodetype) | **[LoopNodeType](classmodel_1_1_dislocation_node#typedef-loopnodetype)**  |
| typedef [TraitsType::LoopLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-looplinktype) | **[LoopLinkType](classmodel_1_1_dislocation_node#typedef-looplinktype)**  |
| typedef [TraitsType::NetworkNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-networknodetype) | **[NetworkNodeType](classmodel_1_1_dislocation_node#typedef-networknodetype)**  |
| typedef [TraitsType::NetworkLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-networklinktype) | **[NetworkLinkType](classmodel_1_1_dislocation_node#typedef-networklinktype)**  |
| typedef [TraitsType::FlowType](structmodel_1_1_dislocation_network_traits_base#typedef-flowtype) | **[FlowType](classmodel_1_1_dislocation_node#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim)**  |
| typedef [SplineNode](classmodel_1_1_spline_node)< [DislocationNode](classmodel_1_1_dislocation_node)< dim >, dim, 0, [Hermite](structmodel_1_1_hermite) > | **[SplineNodeType](classmodel_1_1_dislocation_node#typedef-splinenodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [NetworkNodeType](classmodel_1_1_dislocation_node#typedef-networknodetype) >::[MeshLocation](classmodel_1_1_dislocation_node#typedef-meshlocation) | **[MeshLocation](classmodel_1_1_dislocation_node#typedef-meshlocation)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) > | **[VectorOfNormalsType](classmodel_1_1_dislocation_node#typedef-vectorofnormalstype)**  |
| typedef [GlidePlane](structmodel_1_1_glide_plane)< dim > | **[GlidePlaneType](classmodel_1_1_dislocation_node#typedef-glideplanetype)**  |
| typedef std::set< const [GlidePlaneType](classmodel_1_1_dislocation_node#typedef-glideplanetype) * > | **[GlidePlaneContainerType](classmodel_1_1_dislocation_node#typedef-glideplanecontainertype)**  |
| typedef [PlanarMeshFace](structmodel_1_1_planar_mesh_face)< dim > | **[PlanarMeshFaceType](classmodel_1_1_dislocation_node#typedef-planarmeshfacetype)**  |
| typedef std::set< const [PlanarMeshFaceType](classmodel_1_1_dislocation_node#typedef-planarmeshfacetype) * > | **[PlanarMeshFaceContainerType](classmodel_1_1_dislocation_node#typedef-planarmeshfacecontainertype)**  |
| typedef [Grain](classmodel_1_1_grain)< dim > | **[GrainType](classmodel_1_1_dislocation_node#typedef-graintype)**  |
| typedef std::set< const [GrainType](classmodel_1_1_dislocation_node#typedef-graintype) * > | **[GrainContainerType](classmodel_1_1_dislocation_node#typedef-graincontainertype)**  |
| typedef Eigen::Array< double, 1, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< dim >::mSize > | **[ClimbVelocityScalarType](classmodel_1_1_dislocation_node#typedef-climbvelocityscalartype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationNode](classmodel_1_1_dislocation_node#function-dislocationnode)**([LoopNetworkType](classmodel_1_1_dislocation_node#typedef-loopnetworktype) * const net, const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & P, const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & V, const [ClimbVelocityScalarType](classmodel_1_1_dislocation_node#typedef-climbvelocityscalartype) & cvs, const double & vrc) |
| | **[DislocationNode](classmodel_1_1_dislocation_node#function-dislocationnode)**([LoopNetworkType](classmodel_1_1_dislocation_node#typedef-loopnetworktype) * const net, const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & P) |
| | **[~DislocationNode](classmodel_1_1_dislocation_node#function-~dislocationnode)**() |
| std::shared_ptr< [DislocationNode](classmodel_1_1_dislocation_node) > | **[clone](classmodel_1_1_dislocation_node#function-clone)**() const |
| const [Simplex](classmodel_1_1_simplex)< dim, dim > * | **[get_includingSimplex](classmodel_1_1_dislocation_node#function-get-includingsimplex)**(const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & X, const [Simplex](classmodel_1_1_simplex)< dim, dim > * const guess) const |
| const [Simplex](classmodel_1_1_simplex)< dim, dim > * | **[includingSimplex](classmodel_1_1_dislocation_node#function-includingsimplex)**() const |
| bool | **[isMovableTo](classmodel_1_1_dislocation_node#function-ismovableto)**(const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & X) const |
| const double & | **[velocityReduction](classmodel_1_1_dislocation_node#function-velocityreduction)**() const |
| bool | **[isBoundaryNode](classmodel_1_1_dislocation_node#function-isboundarynode)**() const |
| bool | **[isGrainBoundaryNode](classmodel_1_1_dislocation_node#function-isgrainboundarynode)**() const |
| void | **[updateGeometry](classmodel_1_1_dislocation_node#function-updategeometry)**() |
| bool | **[set_P](classmodel_1_1_dislocation_node#function-set-p)**(const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & ) |
| bool | **[trySet_P](classmodel_1_1_dislocation_node#function-tryset-p)**(const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & ) |
| const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & | **[get_V](classmodel_1_1_dislocation_node#function-get-v)**() const |
| std::set< [LoopType](classmodel_1_1_dislocation_node#typedef-looptype) * > | **[sessileLoops](classmodel_1_1_dislocation_node#function-sessileloops)**() const |
| [MeshLocation](classmodel_1_1_dislocation_node#typedef-meshlocation) | **[meshLocation](classmodel_1_1_dislocation_node#function-meshlocation)**() const |
| void | **[set_V](classmodel_1_1_dislocation_node#function-set-v)**(const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & vNew, const bool & isClimbingStep) |
| void | **[projectVelocity](classmodel_1_1_dislocation_node#function-projectvelocity)**(const bool & isClimbingStep) |
| [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) | **[invariantDirectionOfMotion](classmodel_1_1_dislocation_node#function-invariantdirectionofmotion)**() const |
| [GlidePlaneContainerType](classmodel_1_1_dislocation_node#typedef-glideplanecontainertype) | **[glidePlanes](classmodel_1_1_dislocation_node#function-glideplanes)**() const |
| [PlanarMeshFaceContainerType](classmodel_1_1_dislocation_node#typedef-planarmeshfacecontainertype) | **[meshFaces](classmodel_1_1_dislocation_node#function-meshfaces)**() const |
| bool | **[isOnExternalBoundary](classmodel_1_1_dislocation_node#function-isonexternalboundary)**() const |
| bool | **[isOnInternalBoundary](classmodel_1_1_dislocation_node#function-isoninternalboundary)**() const |
| bool | **[isOnBoundary](classmodel_1_1_dislocation_node#function-isonboundary)**() const |
| [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) | **[bndNormal](classmodel_1_1_dislocation_node#function-bndnormal)**() const |
| [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) | **[snapToGlidePlanesinPeriodic](classmodel_1_1_dislocation_node#function-snaptoglideplanesinperiodic)**(const [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) & P) const |
| [GrainContainerType](classmodel_1_1_dislocation_node#typedef-graincontainertype) | **[grains](classmodel_1_1_dislocation_node#function-grains)**() const |
| [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) | **[climbDirection](classmodel_1_1_dislocation_node#function-climbdirection)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [Simplex](classmodel_1_1_simplex)< dim, dim > * | **[p_Simplex](classmodel_1_1_dislocation_node#variable-p-simplex)**  |
| [ClimbVelocityScalarType](classmodel_1_1_dislocation_node#typedef-climbvelocityscalartype) | **[climbVelocityScalar](classmodel_1_1_dislocation_node#variable-climbvelocityscalar)**  |
| [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) | **[velocity](classmodel_1_1_dislocation_node#variable-velocity)**  |
| [VectorDim](classmodel_1_1_dislocation_node#typedef-vectordim) | **[vOld](classmodel_1_1_dislocation_node#variable-vold)**  |
| double | **[velocityReductionCoeff](classmodel_1_1_dislocation_node#variable-velocityreductioncoeff)** <br>The previous velocity vector of *this PlanarDislocationNode.  |
| int | **[totalCappedNodes](classmodel_1_1_dislocation_node#variable-totalcappednodes)**  |

## Additional inherited members

**Public Types inherited from [model::NetworkNode< DislocationNode< dim > >](classmodel_1_1_network_node)**

|                | Name           |
| -------------- | -------------- |
| typedef std::set< [LoopLinkType](classmodel_1_1_network_node#typedef-looplinktype) * > | **[LoopLinkContainerType](classmodel_1_1_network_node#typedef-looplinkcontainertype)**  |
| typedef std::set< [LoopNodeType](classmodel_1_1_network_node#typedef-loopnodetype) * > | **[LoopNodeContainerType](classmodel_1_1_network_node#typedef-loopnodecontainertype)**  |
| typedef [NetworkBase](classmodel_1_1_network_base)< Derived, size_t > | **[NetworkBaseType](classmodel_1_1_network_node#typedef-networkbasetype)**  |
| typedef std::tuple< Derived *const,[NetworkLinkType](classmodel_1_1_network_node#typedef-networklinktype) *const  > | **[NeighborType](classmodel_1_1_network_node#typedef-neighbortype)**  |
| typedef std::map< size_t, [NeighborType](classmodel_1_1_network_node#typedef-neighbortype) > | **[NeighborContainerType](classmodel_1_1_network_node#typedef-neighborcontainertype)**  |

**Public Functions inherited from [model::NetworkNode< DislocationNode< dim > >](classmodel_1_1_network_node)**

|                | Name           |
| -------------- | -------------- |
| | **[NetworkNode](classmodel_1_1_network_node#function-networknode)**([LoopNetworkType](classmodel_1_1_network_node#typedef-loopnetworktype) *const loopNetwork_in) |
| | **[~NetworkNode](classmodel_1_1_network_node#function-~networknode)**() |
| [LoopLinkContainerType](classmodel_1_1_network_node#typedef-looplinkcontainertype) | **[outLoopLinks](classmodel_1_1_network_node#function-outlooplinks)**() const |
| [LoopLinkContainerType](classmodel_1_1_network_node#typedef-looplinkcontainertype) | **[inLoopLinks](classmodel_1_1_network_node#function-inlooplinks)**() const |
| std::set< size_t > | **[loopIDs](classmodel_1_1_network_node#function-loopids)**() const |
| std::set< [LoopType](classmodel_1_1_network_node#typedef-looptype) * > | **[loops](classmodel_1_1_network_node#function-loops)**() const |
| const [LoopNodeContainerType](classmodel_1_1_network_node#typedef-loopnodecontainertype) & | **[loopNodes](classmodel_1_1_network_node#function-loopnodes)**() const |
| [LoopNodeContainerType](classmodel_1_1_network_node#typedef-loopnodecontainertype) & | **[loopNodes](classmodel_1_1_network_node#function-loopnodes)**() |
| void | **[addLoopNode](classmodel_1_1_network_node#function-addloopnode)**([LoopNodeType](classmodel_1_1_network_node#typedef-loopnodetype) *const pN) |
| void | **[removeLoopNode](classmodel_1_1_network_node#function-removeloopnode)**([LoopNodeType](classmodel_1_1_network_node#typedef-loopnodetype) *const pN) |
| bool | **[isContractableTo](classmodel_1_1_network_node#function-iscontractableto)**(const std::shared_ptr< Derived > & ) const |
| size_t | **[gID](classmodel_1_1_network_node#function-gid)**() const |
| const [NeighborContainerType](classmodel_1_1_network_node#typedef-neighborcontainertype) & | **[neighbors](classmodel_1_1_network_node#function-neighbors)**() const |
| [NeighborContainerType](classmodel_1_1_network_node#typedef-neighborcontainertype) & | **[neighbors](classmodel_1_1_network_node#function-neighbors)**() |
| void | **[addToNeighborhood](classmodel_1_1_network_node#function-addtoneighborhood)**([NetworkLinkType](classmodel_1_1_network_node#typedef-networklinktype) *const pL) |
| void | **[removeFromNeighborhood](classmodel_1_1_network_node#function-removefromneighborhood)**([NetworkLinkType](classmodel_1_1_network_node#typedef-networklinktype) *const pL) |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_network_node#function-tag)**() const |

**Public Attributes inherited from [model::NetworkNode< DislocationNode< dim > >](classmodel_1_1_network_node)**

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](classmodel_1_1_network_node#variable-verboselevel)**  |

**Public Functions inherited from [model::StaticID< Derived >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< Derived >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |

**Public Functions inherited from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)**

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](classmodel_1_1_c_r_t_p#function-crtp)**()<br>The default constructor.  |

**Protected Functions inherited from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**()<br>[A](class_a) reference to the derived object.  |
| Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**()<br>[A](class_a) pointer to the derived object.  |
| const Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**() const<br>[A](class_a) reference to the const derived object.  |
| const Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**() const<br>[A](class_a) pointer to the const derived object.  |

**Public Types inherited from [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base)**

|                | Name           |
| -------------- | -------------- |
| typedef _KeyType | **[KeyType](classmodel_1_1_network_base#typedef-keytype)**  |

**Public Functions inherited from [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base)**

|                | Name           |
| -------------- | -------------- |
| | **[NetworkBase](classmodel_1_1_network_base#function-networkbase)**(const [NetworkBase](classmodel_1_1_network_base)< LoopNetworkType, [KeyType](classmodel_1_1_network_base#typedef-keytype) > & ) =delete |
| [NetworkBase](classmodel_1_1_network_base) & | **[operator=](classmodel_1_1_network_base#function-operator=)**(const [NetworkBase](classmodel_1_1_network_base)< LoopNetworkType, [KeyType](classmodel_1_1_network_base#typedef-keytype) > & other) =delete |
| | **[NetworkBase](classmodel_1_1_network_base#function-networkbase)**(LoopNetworkType *const metwork_in, WeakPtrContainerType *const wpc, const [KeyType](classmodel_1_1_network_base#typedef-keytype) & key_in) |
| | **[~NetworkBase](classmodel_1_1_network_base#function-~networkbase)**() |
| const LoopNetworkType & | **[network](classmodel_1_1_network_base#function-network)**() const |
| LoopNetworkType & | **[network](classmodel_1_1_network_base#function-network)**() |
| LoopNetworkType * | **[p_network](classmodel_1_1_network_base#function-p-network)**() const |
| size_t | **[networkID](classmodel_1_1_network_base#function-networkid)**() const |

**Public Attributes inherited from [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base)**

|                | Name           |
| -------------- | -------------- |
| const [KeyType](classmodel_1_1_network_base#typedef-keytype) | **[key](classmodel_1_1_network_base#variable-key)**  |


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


[A](class_a) pointer to the const [Simplex](classmodel_1_1_simplex) imcluding *this PlanarDislocationNode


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

Updated on 2026-07-29 at 15:38:55 +0000
