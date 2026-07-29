---

![Diagram](images/classmodel_1_1_dislocation_loop__inherit__graph.jpg)
title: model::DislocationLoop

---

# model::DislocationLoop



 [More...](#detailed-description)


`#include <DislocationLoop.h>`

Inherits from [model::Loop< DislocationLoop< _dim > >](classmodel_1_1_loop), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::StaticID< Derived >](classmodel_1_1_static_i_d), [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base), std::set< TypeTraits< Derived >::LoopLinkType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationLoop](classmodel_1_1_dislocation_loop)< _dim > > | **[TraitsType](classmodel_1_1_dislocation_loop#typedef-traitstype)**  |
| typedef TraitsType::LoopNetworkType | **[LoopNetworkType](classmodel_1_1_dislocation_loop#typedef-loopnetworktype)**  |
| typedef TraitsType::LoopType | **[LoopType](classmodel_1_1_dislocation_loop#typedef-looptype)**  |
| typedef TraitsType::LoopNodeType | **[LoopNodeType](classmodel_1_1_dislocation_loop#typedef-loopnodetype)**  |
| typedef TraitsType::LoopLinkType | **[LoopLinkType](classmodel_1_1_dislocation_loop#typedef-looplinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](classmodel_1_1_dislocation_loop#typedef-networknodetype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](classmodel_1_1_dislocation_loop#typedef-networklinktype)**  |
| typedef TraitsType::FlowType | **[FlowType](classmodel_1_1_dislocation_loop#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim)**  |
| typedef TraitsType::MatrixDim | **[MatrixDim](classmodel_1_1_dislocation_loop#typedef-matrixdim)**  |
| typedef TraitsType::GrainType | **[GrainType](classmodel_1_1_dislocation_loop#typedef-graintype)**  |
| typedef TraitsType::GlidePlaneType | **[GlidePlaneType](classmodel_1_1_dislocation_loop#typedef-glideplanetype)**  |
| typedef TraitsType::PeriodicGlidePlaneType | **[PeriodicGlidePlaneType](classmodel_1_1_dislocation_loop#typedef-periodicglideplanetype)**  |
| typedef TraitsType::ReciprocalLatticeDirectionType | **[ReciprocalLatticeDirectionType](classmodel_1_1_dislocation_loop#typedef-reciprocallatticedirectiontype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLoop](classmodel_1_1_dislocation_loop#function-dislocationloop)**([LoopNetworkType](classmodel_1_1_dislocation_loop#typedef-loopnetworktype) * const net, const [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) & B, const std::shared_ptr< [GlidePlaneType](classmodel_1_1_dislocation_loop#typedef-glideplanetype) > & glidePlane_in) |
| | **[~DislocationLoop](classmodel_1_1_dislocation_loop#function-~dislocationloop)**() |
| std::shared_ptr< [LoopType](classmodel_1_1_dislocation_loop#typedef-looptype) > | **[clone](classmodel_1_1_dislocation_loop#function-clone)**() const |
| const double & | **[slippedArea](classmodel_1_1_dislocation_loop#function-slippedarea)**() const |
| const double & | **[slippedAreaRate](classmodel_1_1_dislocation_loop#function-slippedarearate)**() const |
| const [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) & | **[rightHandedUnitNormal](classmodel_1_1_dislocation_loop#function-righthandedunitnormal)**() const |
| const [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) & | **[rightHandedUnitNormalOld](classmodel_1_1_dislocation_loop#function-righthandedunitnormalold)**() const |
| const [ReciprocalLatticeDirectionType](classmodel_1_1_dislocation_loop#typedef-reciprocallatticedirectiontype) & | **[rightHandedNormal](classmodel_1_1_dislocation_loop#function-righthandednormal)**() const |
| std::tuple< double, double, double, double > | **[loopLength](classmodel_1_1_dislocation_loop#function-looplength)**() const |
| std::shared_ptr< [SlipSystem](structmodel_1_1_slip_system) > | **[searchSlipSystem](classmodel_1_1_dislocation_loop#function-searchslipsystem)**() const |
| void | **[updateSlipSystem](classmodel_1_1_dislocation_loop#function-updateslipsystem)**() |
| void | **[updateGeometry](classmodel_1_1_dislocation_loop#function-updategeometry)**() |
| void | **[updateRates](classmodel_1_1_dislocation_loop#function-updaterates)**() |
| [MatrixDim](classmodel_1_1_dislocation_loop#typedef-matrixdim) | **[averagePlasticDistortion](classmodel_1_1_dislocation_loop#function-averageplasticdistortion)**() const |
| [MatrixDim](classmodel_1_1_dislocation_loop#typedef-matrixdim) | **[averagePlasticDistortionRate](classmodel_1_1_dislocation_loop#function-averageplasticdistortionrate)**() const |
| [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) | **[burgers](classmodel_1_1_dislocation_loop#function-burgers)**() const |
| const std::shared_ptr< [SlipSystem](structmodel_1_1_slip_system) > & | **[slipSystem](classmodel_1_1_dislocation_loop#function-slipsystem)**() const |
| bool | **[isVirtualBoundaryLoop](classmodel_1_1_dislocation_loop#function-isvirtualboundaryloop)**() const |
| double | **[solidAngle](classmodel_1_1_dislocation_loop#function-solidangle)**(const [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) & x) const |
| void | **[crossSlipBranches](classmodel_1_1_dislocation_loop#function-crossslipbranches)**(std::deque< std::pair< std::deque< std::shared_ptr< [LoopNodeType](classmodel_1_1_dislocation_loop#typedef-loopnodetype) >>, int >> & csNodes) const |
| const [DislocationLoopPatches](structmodel_1_1_dislocation_loop_patches)< _dim > & | **[patches](classmodel_1_1_dislocation_loop#function-patches)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [MeshedDislocationLoop](structmodel_1_1_meshed_dislocation_loop) > | **[meshed](classmodel_1_1_dislocation_loop#function-meshed)**(const double & meshSize, const double & localMeshSize) const |
| bool | **[flippedInsideOut](classmodel_1_1_dislocation_loop#function-flippedinsideout)**(const int & N, const double & areaThreshold) const |
| void | **[initFromFile](classmodel_1_1_dislocation_loop#function-initfromfile)**(const [std::string](triangle_8cpp#variable-string) & fileName) |
| double | **[planarSolidAngle](classmodel_1_1_dislocation_loop#function-planarsolidangle)**(const [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) & x, const [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) & planePoint, const [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) & rhN, const [std::vector](infinite_displacement_8m#function-vector)< std::pair< [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim), [VectorDim](classmodel_1_1_dislocation_loop#typedef-vectordim) >> & polygonSegments) |
| template <typename T \> <br>int | **[sgn](classmodel_1_1_dislocation_loop#function-sgn)**(const T & val) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseDislocationLoop](classmodel_1_1_dislocation_loop#variable-verbosedislocationloop)**  |
| const std::shared_ptr< [GlidePlaneType](classmodel_1_1_dislocation_loop#typedef-glideplanetype) > | **[glidePlane](classmodel_1_1_dislocation_loop#variable-glideplane)**  |
| const std::shared_ptr< [PeriodicGlidePlaneType](classmodel_1_1_dislocation_loop#typedef-periodicglideplanetype) > | **[periodicGlidePlane](classmodel_1_1_dislocation_loop#variable-periodicglideplane)**  |
| [DislocationLoopPatches](structmodel_1_1_dislocation_loop_patches)< _dim > | **[_patches](classmodel_1_1_dislocation_loop#variable--patches)**  |
| const [GrainType](classmodel_1_1_dislocation_loop#typedef-graintype) & | **[grain](classmodel_1_1_dislocation_loop#variable-grain)**  |
| const int | **[loopType](classmodel_1_1_dislocation_loop#variable-looptype)**  |

## Additional inherited members

**Public Types inherited from [model::Loop< DislocationLoop< _dim > >](classmodel_1_1_loop)**

|                | Name           |
| -------------- | -------------- |
| typedef [NetworkBase](classmodel_1_1_network_base)< Derived, size_t > | **[NetworkBaseType](classmodel_1_1_loop#typedef-networkbasetype)**  |
| typedef std::set< [LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) * > | **[LoopLinkContainerType](classmodel_1_1_loop#typedef-looplinkcontainertype)**  |
| typedef std::deque< const [LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) * > | **[LoopLinkSequenceType](classmodel_1_1_loop#typedef-looplinksequencetype)**  |
| typedef std::deque< std::pair< std::shared_ptr< [LoopNodeType](classmodel_1_1_loop#typedef-loopnodetype) >, std::shared_ptr< [LoopNodeType](classmodel_1_1_loop#typedef-loopnodetype) > > > | **[LoopNodeSequenceType](classmodel_1_1_loop#typedef-loopnodesequencetype)**  |

**Public Functions inherited from [model::Loop< DislocationLoop< _dim > >](classmodel_1_1_loop)**

|                | Name           |
| -------------- | -------------- |
| | **[Loop](classmodel_1_1_loop#function-loop)**([LoopNetworkType](classmodel_1_1_loop#typedef-loopnetworktype) *const loopNetwork_in, const [FlowType](classmodel_1_1_loop#typedef-flowtype) & f) |
| | **[~Loop](classmodel_1_1_loop#function-~loop)**() |
| void | **[update](classmodel_1_1_loop#function-update)**() |
| const [FlowType](classmodel_1_1_loop#typedef-flowtype) & | **[flow](classmodel_1_1_loop#function-flow)**() const |
| [LoopLinkContainerType](classmodel_1_1_loop#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_loop#function-looplinks)**() |
| const [LoopLinkContainerType](classmodel_1_1_loop#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_loop#function-looplinks)**() const |
| void | **[addLoopLink](classmodel_1_1_loop#function-addlooplink)**([LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](classmodel_1_1_loop#function-removelooplink)**([LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) *const pL) |
| [LoopLinkSequenceType](classmodel_1_1_loop#typedef-looplinksequencetype) | **[linkSequence](classmodel_1_1_loop#function-linksequence)**() const |
| [LoopNodeSequenceType](classmodel_1_1_loop#typedef-loopnodesequencetype) | **[nodeSequence](classmodel_1_1_loop#function-nodesequence)**() const |
| std::deque< size_t > | **[nodeIDSequence](classmodel_1_1_loop#function-nodeidsequence)**() const |
| std::pair< bool, [LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) * > | **[linkStartingAt](classmodel_1_1_loop#function-linkstartingat)**(const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop#typedef-loopnodetype) > & Ni) const |
| bool | **[isLoop](classmodel_1_1_loop#function-isloop)**() const |
| bool | **[isIsolated](classmodel_1_1_loop#function-isisolated)**() const |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_loop#function-tag)**() const |
| void | **[printLoop](classmodel_1_1_loop#function-printloop)**() const |

**Public Attributes inherited from [model::Loop< DislocationLoop< _dim > >](classmodel_1_1_loop)**

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](classmodel_1_1_loop#variable-verboselevel)**  |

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


true if during the current time step This is meant to be called between [DislocationNetwork::moveNodes](classmodel_1_1_dislocation_network#function-movenodes) and [DislocationNetwork::updateGeometry](classmodel_1_1_dislocation_network#function-updategeometry), In this case, nodes have moved but right-handed normal has not been updated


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

Updated on 2026-07-29 at 15:38:55 +0000
