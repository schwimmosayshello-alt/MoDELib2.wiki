---
title: model::DislocationLoop

---

# model::DislocationLoop



 [More...](#detailed-description)


`#include <DislocationLoop.h>`

Inherits from [model::Loop< DislocationLoop< _dim > >](Classes/classmodel_1_1_loop.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md), [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md), std::set< TypeTraits< Derived >::LoopLinkType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationLoop](Classes/classmodel_1_1_dislocation_loop.md)< _dim > > | **[TraitsType](Classes/classmodel_1_1_dislocation_loop.md#typedef-traitstype)**  |
| typedef TraitsType::LoopNetworkType | **[LoopNetworkType](Classes/classmodel_1_1_dislocation_loop.md#typedef-loopnetworktype)**  |
| typedef TraitsType::LoopType | **[LoopType](Classes/classmodel_1_1_dislocation_loop.md#typedef-looptype)**  |
| typedef TraitsType::LoopNodeType | **[LoopNodeType](Classes/classmodel_1_1_dislocation_loop.md#typedef-loopnodetype)**  |
| typedef TraitsType::LoopLinkType | **[LoopLinkType](Classes/classmodel_1_1_dislocation_loop.md#typedef-looplinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](Classes/classmodel_1_1_dislocation_loop.md#typedef-networknodetype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](Classes/classmodel_1_1_dislocation_loop.md#typedef-networklinktype)**  |
| typedef TraitsType::FlowType | **[FlowType](Classes/classmodel_1_1_dislocation_loop.md#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim)**  |
| typedef TraitsType::MatrixDim | **[MatrixDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-matrixdim)**  |
| typedef TraitsType::GrainType | **[GrainType](Classes/classmodel_1_1_dislocation_loop.md#typedef-graintype)**  |
| typedef TraitsType::GlidePlaneType | **[GlidePlaneType](Classes/classmodel_1_1_dislocation_loop.md#typedef-glideplanetype)**  |
| typedef TraitsType::PeriodicGlidePlaneType | **[PeriodicGlidePlaneType](Classes/classmodel_1_1_dislocation_loop.md#typedef-periodicglideplanetype)**  |
| typedef TraitsType::ReciprocalLatticeDirectionType | **[ReciprocalLatticeDirectionType](Classes/classmodel_1_1_dislocation_loop.md#typedef-reciprocallatticedirectiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLoop](Classes/classmodel_1_1_dislocation_loop.md#function-dislocationloop)**([LoopNetworkType](Classes/classmodel_1_1_dislocation_loop.md#typedef-loopnetworktype) * const net, const [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) & B, const std::shared_ptr< [GlidePlaneType](Classes/classmodel_1_1_dislocation_loop.md#typedef-glideplanetype) > & glidePlane_in) |
| | **[~DislocationLoop](Classes/classmodel_1_1_dislocation_loop.md#function-~dislocationloop)**() |
| std::shared_ptr< [LoopType](Classes/classmodel_1_1_dislocation_loop.md#typedef-looptype) > | **[clone](Classes/classmodel_1_1_dislocation_loop.md#function-clone)**() const |
| const double & | **[slippedArea](Classes/classmodel_1_1_dislocation_loop.md#function-slippedarea)**() const |
| const double & | **[slippedAreaRate](Classes/classmodel_1_1_dislocation_loop.md#function-slippedarearate)**() const |
| const [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) & | **[rightHandedUnitNormal](Classes/classmodel_1_1_dislocation_loop.md#function-righthandedunitnormal)**() const |
| const [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) & | **[rightHandedUnitNormalOld](Classes/classmodel_1_1_dislocation_loop.md#function-righthandedunitnormalold)**() const |
| const [ReciprocalLatticeDirectionType](Classes/classmodel_1_1_dislocation_loop.md#typedef-reciprocallatticedirectiontype) & | **[rightHandedNormal](Classes/classmodel_1_1_dislocation_loop.md#function-righthandednormal)**() const |
| std::tuple< double, double, double, double > | **[loopLength](Classes/classmodel_1_1_dislocation_loop.md#function-looplength)**() const |
| std::shared_ptr< [SlipSystem](Classes/structmodel_1_1_slip_system.md) > | **[searchSlipSystem](Classes/classmodel_1_1_dislocation_loop.md#function-searchslipsystem)**() const |
| void | **[updateSlipSystem](Classes/classmodel_1_1_dislocation_loop.md#function-updateslipsystem)**() |
| void | **[updateGeometry](Classes/classmodel_1_1_dislocation_loop.md#function-updategeometry)**() |
| void | **[updateRates](Classes/classmodel_1_1_dislocation_loop.md#function-updaterates)**() |
| [MatrixDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/classmodel_1_1_dislocation_loop.md#function-averageplasticdistortion)**() const |
| [MatrixDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/classmodel_1_1_dislocation_loop.md#function-averageplasticdistortionrate)**() const |
| [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) | **[burgers](Classes/classmodel_1_1_dislocation_loop.md#function-burgers)**() const |
| const std::shared_ptr< [SlipSystem](Classes/structmodel_1_1_slip_system.md) > & | **[slipSystem](Classes/classmodel_1_1_dislocation_loop.md#function-slipsystem)**() const |
| bool | **[isVirtualBoundaryLoop](Classes/classmodel_1_1_dislocation_loop.md#function-isvirtualboundaryloop)**() const |
| double | **[solidAngle](Classes/classmodel_1_1_dislocation_loop.md#function-solidangle)**(const [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) & x) const |
| void | **[crossSlipBranches](Classes/classmodel_1_1_dislocation_loop.md#function-crossslipbranches)**(std::deque< std::pair< std::deque< std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_dislocation_loop.md#typedef-loopnodetype) >>, int >> & csNodes) const |
| const [DislocationLoopPatches](Classes/structmodel_1_1_dislocation_loop_patches.md)< _dim > & | **[patches](Classes/classmodel_1_1_dislocation_loop.md#function-patches)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [MeshedDislocationLoop](Classes/structmodel_1_1_meshed_dislocation_loop.md) > | **[meshed](Classes/classmodel_1_1_dislocation_loop.md#function-meshed)**(const double & meshSize, const double & localMeshSize) const |
| bool | **[flippedInsideOut](Classes/classmodel_1_1_dislocation_loop.md#function-flippedinsideout)**(const int & N, const double & areaThreshold) const |
| void | **[initFromFile](Classes/classmodel_1_1_dislocation_loop.md#function-initfromfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |
| double | **[planarSolidAngle](Classes/classmodel_1_1_dislocation_loop.md#function-planarsolidangle)**(const [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) & x, const [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) & planePoint, const [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) & rhN, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim), [VectorDim](Classes/classmodel_1_1_dislocation_loop.md#typedef-vectordim) >> & polygonSegments) |
| template <typename T \> <br>int | **[sgn](Classes/classmodel_1_1_dislocation_loop.md#function-sgn)**(const T & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseDislocationLoop](Classes/classmodel_1_1_dislocation_loop.md#variable-verbosedislocationloop)**  |
| const std::shared_ptr< [GlidePlaneType](Classes/classmodel_1_1_dislocation_loop.md#typedef-glideplanetype) > | **[glidePlane](Classes/classmodel_1_1_dislocation_loop.md#variable-glideplane)**  |
| const std::shared_ptr< [PeriodicGlidePlaneType](Classes/classmodel_1_1_dislocation_loop.md#typedef-periodicglideplanetype) > | **[periodicGlidePlane](Classes/classmodel_1_1_dislocation_loop.md#variable-periodicglideplane)**  |
| [DislocationLoopPatches](Classes/structmodel_1_1_dislocation_loop_patches.md)< _dim > | **[_patches](Classes/classmodel_1_1_dislocation_loop.md#variable--patches)**  |
| const [GrainType](Classes/classmodel_1_1_dislocation_loop.md#typedef-graintype) & | **[grain](Classes/classmodel_1_1_dislocation_loop.md#variable-grain)**  |
| const int | **[loopType](Classes/classmodel_1_1_dislocation_loop.md#variable-looptype)**  |

## Additional inherited members

**Public Types inherited from [model::Loop< DislocationLoop< _dim > >](Classes/classmodel_1_1_loop.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [NetworkBase](Classes/classmodel_1_1_network_base.md)< Derived, size_t > | **[NetworkBaseType](Classes/classmodel_1_1_loop.md#typedef-networkbasetype)**  |
| typedef std::set< [LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) * > | **[LoopLinkContainerType](Classes/classmodel_1_1_loop.md#typedef-looplinkcontainertype)**  |
| typedef std::deque< const [LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) * > | **[LoopLinkSequenceType](Classes/classmodel_1_1_loop.md#typedef-looplinksequencetype)**  |
| typedef std::deque< std::pair< std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop.md#typedef-loopnodetype) >, std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop.md#typedef-loopnodetype) > > > | **[LoopNodeSequenceType](Classes/classmodel_1_1_loop.md#typedef-loopnodesequencetype)**  |

**Public Functions inherited from [model::Loop< DislocationLoop< _dim > >](Classes/classmodel_1_1_loop.md)**

|                | Name           |
| -------------- | -------------- |
| | **[Loop](Classes/classmodel_1_1_loop.md#function-loop)**([LoopNetworkType](Classes/classmodel_1_1_loop.md#typedef-loopnetworktype) *const loopNetwork_in, const [FlowType](Classes/classmodel_1_1_loop.md#typedef-flowtype) & f) |
| | **[~Loop](Classes/classmodel_1_1_loop.md#function-~loop)**() |
| void | **[update](Classes/classmodel_1_1_loop.md#function-update)**() |
| const [FlowType](Classes/classmodel_1_1_loop.md#typedef-flowtype) & | **[flow](Classes/classmodel_1_1_loop.md#function-flow)**() const |
| [LoopLinkContainerType](Classes/classmodel_1_1_loop.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_loop.md#function-looplinks)**() |
| const [LoopLinkContainerType](Classes/classmodel_1_1_loop.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_loop.md#function-looplinks)**() const |
| void | **[addLoopLink](Classes/classmodel_1_1_loop.md#function-addlooplink)**([LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](Classes/classmodel_1_1_loop.md#function-removelooplink)**([LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) *const pL) |
| [LoopLinkSequenceType](Classes/classmodel_1_1_loop.md#typedef-looplinksequencetype) | **[linkSequence](Classes/classmodel_1_1_loop.md#function-linksequence)**() const |
| [LoopNodeSequenceType](Classes/classmodel_1_1_loop.md#typedef-loopnodesequencetype) | **[nodeSequence](Classes/classmodel_1_1_loop.md#function-nodesequence)**() const |
| std::deque< size_t > | **[nodeIDSequence](Classes/classmodel_1_1_loop.md#function-nodeidsequence)**() const |
| std::pair< bool, [LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) * > | **[linkStartingAt](Classes/classmodel_1_1_loop.md#function-linkstartingat)**(const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop.md#typedef-loopnodetype) > & Ni) const |
| bool | **[isLoop](Classes/classmodel_1_1_loop.md#function-isloop)**() const |
| bool | **[isIsolated](Classes/classmodel_1_1_loop.md#function-isisolated)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_loop.md#function-tag)**() const |
| void | **[printLoop](Classes/classmodel_1_1_loop.md#function-printloop)**() const |

**Public Attributes inherited from [model::Loop< DislocationLoop< _dim > >](Classes/classmodel_1_1_loop.md)**

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](Classes/classmodel_1_1_loop.md#variable-verboselevel)**  |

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
template <int _dim>
class model::DislocationLoop;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationLoop<_dim> > model::DislocationLoop< _dim >::TraitsType;
```


### typedef LoopNetworkType

```cpp
typedef TraitsType::LoopNetworkType model::DislocationLoop< _dim >::LoopNetworkType;
```


### typedef LoopType

```cpp
typedef TraitsType::LoopType model::DislocationLoop< _dim >::LoopType;
```


### typedef LoopNodeType

```cpp
typedef TraitsType::LoopNodeType model::DislocationLoop< _dim >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef TraitsType::LoopLinkType model::DislocationLoop< _dim >::LoopLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::DislocationLoop< _dim >::NetworkNodeType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::DislocationLoop< _dim >::NetworkLinkType;
```


### typedef FlowType

```cpp
typedef TraitsType::FlowType model::DislocationLoop< _dim >::FlowType;
```


### typedef VectorDim

```cpp
typedef TraitsType::VectorDim model::DislocationLoop< _dim >::VectorDim;
```


### typedef MatrixDim

```cpp
typedef TraitsType::MatrixDim model::DislocationLoop< _dim >::MatrixDim;
```


### typedef GrainType

```cpp
typedef TraitsType::GrainType model::DislocationLoop< _dim >::GrainType;
```


### typedef GlidePlaneType

```cpp
typedef TraitsType::GlidePlaneType model::DislocationLoop< _dim >::GlidePlaneType;
```


### typedef PeriodicGlidePlaneType

```cpp
typedef TraitsType::PeriodicGlidePlaneType model::DislocationLoop< _dim >::PeriodicGlidePlaneType;
```


### typedef ReciprocalLatticeDirectionType

```cpp
typedef TraitsType::ReciprocalLatticeDirectionType model::DislocationLoop< _dim >::ReciprocalLatticeDirectionType;
```


## Public Functions Documentation

### function DislocationLoop

```cpp
DislocationLoop(
    LoopNetworkType * const net,
    const VectorDim & B,
    const std::shared_ptr< GlidePlaneType > & glidePlane_in
)
```


### function ~DislocationLoop

```cpp
~DislocationLoop()
```


### function clone

```cpp
std::shared_ptr< LoopType > clone() const
```


### function slippedArea

```cpp
const double & slippedArea() const
```


### function slippedAreaRate

```cpp
const double & slippedAreaRate() const
```


### function rightHandedUnitNormal

```cpp
const VectorDim & rightHandedUnitNormal() const
```


### function rightHandedUnitNormalOld

```cpp
const VectorDim & rightHandedUnitNormalOld() const
```


### function rightHandedNormal

```cpp
const ReciprocalLatticeDirectionType & rightHandedNormal() const
```


### function loopLength

```cpp
std::tuple< double, double, double, double > loopLength() const
```


### function searchSlipSystem

```cpp
std::shared_ptr< SlipSystem > searchSlipSystem() const
```


### function updateSlipSystem

```cpp
void updateSlipSystem()
```


### function updateGeometry

```cpp
void updateGeometry()
```


### function updateRates

```cpp
void updateRates()
```


### function averagePlasticDistortion

```cpp
MatrixDim averagePlasticDistortion() const
```


### function averagePlasticDistortionRate

```cpp
MatrixDim averagePlasticDistortionRate() const
```


### function burgers

```cpp
VectorDim burgers() const
```


### function slipSystem

```cpp
const std::shared_ptr< SlipSystem > & slipSystem() const
```


### function isVirtualBoundaryLoop

```cpp
bool isVirtualBoundaryLoop() const
```


### function solidAngle

```cpp
double solidAngle(
    const VectorDim & x
) const
```


### function crossSlipBranches

```cpp
void crossSlipBranches(
    std::deque< std::pair< std::deque< std::shared_ptr< LoopNodeType >>, int >> & csNodes
) const
```


### function patches

```cpp
const DislocationLoopPatches< _dim > & patches() const
```


### function meshed

```cpp
std::vector< MeshedDislocationLoop > meshed(
    const double & meshSize,
    const double & localMeshSize
) const
```


### function flippedInsideOut

```cpp
bool flippedInsideOut(
    const int & N,
    const double & areaThreshold
) const
```


true if during the current time step This is meant to be called between [DislocationNetwork::moveNodes](Classes/classmodel_1_1_dislocation_network.md#function-movenodes) and [DislocationNetwork::updateGeometry](Classes/classmodel_1_1_dislocation_network.md#function-updategeometry), In this case, nodes have moved but right-handed normal has not been updated


### function initFromFile

```cpp
static void initFromFile(
    const std::string & fileName
)
```


### function planarSolidAngle

```cpp
static double planarSolidAngle(
    const VectorDim & x,
    const VectorDim & planePoint,
    const VectorDim & rhN,
    const std::vector< std::pair< VectorDim, VectorDim >> & polygonSegments
)
```


### function sgn

```cpp
template <typename T >
static int sgn(
    const T & val
)
```


## Public Attributes Documentation

### variable verboseDislocationLoop

```cpp
static int verboseDislocationLoop =0;
```


### variable glidePlane

```cpp
const std::shared_ptr< GlidePlaneType > glidePlane;
```


### variable periodicGlidePlane

```cpp
const std::shared_ptr< PeriodicGlidePlaneType > periodicGlidePlane;
```


### variable _patches

```cpp
DislocationLoopPatches< _dim > _patches;
```


### variable grain

```cpp
const GrainType & grain;
```


### variable loopType

```cpp
const int loopType;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000