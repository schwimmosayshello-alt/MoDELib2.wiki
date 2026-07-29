---

![Diagram](images/classmodel_1_1_dislocation_loop_node__inherit__graph.jpg)
title: model::DislocationLoopNode

---

# model::DislocationLoopNode



 [More...](#detailed-description)


`#include <DislocationLoopNode.h>`

Inherits from [model::LoopNode< DislocationLoopNode< dim > >](classmodel_1_1_loop_node), [model::SplineNode< DislocationLoopNode< dim >, dim, 0, Hermite >](classmodel_1_1_spline_node), [model::StaticID< Derived >](classmodel_1_1_static_i_d), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationLoopNode](classmodel_1_1_dislocation_loop_node)< dim > | **[DislocationLoopNodeType](classmodel_1_1_dislocation_loop_node#typedef-dislocationloopnodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationLoopNodeType](classmodel_1_1_dislocation_loop_node#typedef-dislocationloopnodetype) > | **[TraitsType](classmodel_1_1_dislocation_loop_node#typedef-traitstype)**  |
| typedef TraitsType::LoopNetworkType | **[LoopNetworkType](classmodel_1_1_dislocation_loop_node#typedef-loopnetworktype)**  |
| typedef TraitsType::LoopType | **[LoopType](classmodel_1_1_dislocation_loop_node#typedef-looptype)**  |
| typedef TraitsType::LoopNodeType | **[LoopNodeType](classmodel_1_1_dislocation_loop_node#typedef-loopnodetype)**  |
| typedef TraitsType::LoopLinkType | **[LoopLinkType](classmodel_1_1_dislocation_loop_node#typedef-looplinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](classmodel_1_1_dislocation_loop_node#typedef-networknodetype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](classmodel_1_1_dislocation_loop_node#typedef-networklinktype)**  |
| typedef TraitsType::FlowType | **[FlowType](classmodel_1_1_dislocation_loop_node#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](classmodel_1_1_dislocation_loop_node#typedef-vectordim)**  |
| typedef TraitsType::VectorLowerDim | **[VectorLowerDim](classmodel_1_1_dislocation_loop_node#typedef-vectorlowerdim)**  |
| typedef [SplineNode](classmodel_1_1_spline_node)< [DislocationLoopNode](classmodel_1_1_dislocation_loop_node)< dim >, dim, 0, [Hermite](structmodel_1_1_hermite) > | **[SplineNodeType](classmodel_1_1_dislocation_loop_node#typedef-splinenodetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLoopNode](classmodel_1_1_dislocation_loop_node#function-dislocationloopnode)**([LoopNetworkType](classmodel_1_1_dislocation_loop_node#typedef-loopnetworktype) * const , const std::shared_ptr< [LoopType](classmodel_1_1_dislocation_loop_node#typedef-looptype) > & , const std::shared_ptr< [NetworkNodeType](classmodel_1_1_dislocation_loop_node#typedef-networknodetype) > & , const [VectorDim](classmodel_1_1_dislocation_loop_node#typedef-vectordim) & , const std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim >> & , const std::pair< const std::shared_ptr< [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim >>, const std::shared_ptr< [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim >>> & ) |
| | **[DislocationLoopNode](classmodel_1_1_dislocation_loop_node#function-dislocationloopnode)**([LoopNetworkType](classmodel_1_1_dislocation_loop_node#typedef-loopnetworktype) * const , const std::shared_ptr< [LoopType](classmodel_1_1_dislocation_loop_node#typedef-looptype) > & , const std::shared_ptr< [NetworkNodeType](classmodel_1_1_dislocation_loop_node#typedef-networknodetype) > & , const [LoopLinkType](classmodel_1_1_dislocation_loop_node#typedef-looplinktype) * const ) |
| std::shared_ptr< [DislocationLoopNode](classmodel_1_1_dislocation_loop_node) > | **[clone](classmodel_1_1_dislocation_loop_node#function-clone)**(const std::shared_ptr< [LoopType](classmodel_1_1_dislocation_loop_node#typedef-looptype) > & , const std::shared_ptr< [NetworkNodeType](classmodel_1_1_dislocation_loop_node#typedef-networknodetype) > & ) const |
| const [DislocationLoopNodeType](classmodel_1_1_dislocation_loop_node#typedef-dislocationloopnodetype) * | **[periodicPrev](classmodel_1_1_dislocation_loop_node#function-periodicprev)**() const |
| const [DislocationLoopNodeType](classmodel_1_1_dislocation_loop_node#typedef-dislocationloopnodetype) * | **[periodicNext](classmodel_1_1_dislocation_loop_node#function-periodicnext)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopNodeType](classmodel_1_1_dislocation_loop_node#typedef-dislocationloopnodetype) * > | **[boundaryPrev](classmodel_1_1_dislocation_loop_node#function-boundaryprev)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopNodeType](classmodel_1_1_dislocation_loop_node#typedef-dislocationloopnodetype) * > | **[boundaryNext](classmodel_1_1_dislocation_loop_node#function-boundarynext)**() const |
| void | **[updateGeometry](classmodel_1_1_dislocation_loop_node#function-updategeometry)**() |
| void | **[updateConfinedGeometry](classmodel_1_1_dislocation_loop_node#function-updateconfinedgeometry)**() |
| void | **[set_P](classmodel_1_1_dislocation_loop_node#function-set-p)**(const [VectorDim](classmodel_1_1_dislocation_loop_node#typedef-vectordim) & ) |
| void | **[set_P](classmodel_1_1_dislocation_loop_node#function-set-p)**(const [VectorLowerDim](classmodel_1_1_dislocation_loop_node#typedef-vectorlowerdim) & ) |
| std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > > | **[periodicPlanePatch](classmodel_1_1_dislocation_loop_node#function-periodicplanepatch)**() const |
| std::pair< bool, size_t > | **[isRemovable](classmodel_1_1_dislocation_loop_node#function-isremovable)**(const double & Lmin, const double & Lmax, const double & relAreaTh) |
| bool | **[isMovableTo](classmodel_1_1_dislocation_loop_node#function-ismovableto)**(const [VectorDim](classmodel_1_1_dislocation_loop_node#typedef-vectordim) & X) const |
| bool | **[isContractableTo](classmodel_1_1_dislocation_loop_node#function-iscontractableto)**(const [LoopNodeType](classmodel_1_1_dislocation_loop_node#typedef-loopnodetype) *const other) const |
| bool | **[isGeometricallyRemovable](classmodel_1_1_dislocation_loop_node#function-isgeometricallyremovable)**(const double & Lmin, const double & Lmax, const double & relAreaTh) |
| void | **[initFromFile](classmodel_1_1_dislocation_loop_node#function-initfromfile)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseDislocationLoopNode](classmodel_1_1_dislocation_loop_node#variable-verbosedislocationloopnode)**  |
| const std::pair< const std::shared_ptr< [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > >, const std::shared_ptr< [PeriodicPlaneEdge](structmodel_1_1_periodic_plane_edge)< dim > > > | **[periodicPlaneEdge](classmodel_1_1_dislocation_loop_node#variable-periodicplaneedge)**  |

## Additional inherited members

**Public Types inherited from [model::LoopNode< DislocationLoopNode< dim > >](classmodel_1_1_loop_node)**

|                | Name           |
| -------------- | -------------- |
| typedef [NetworkBase](classmodel_1_1_network_base)< Derived, size_t > | **[NetworkBaseType](classmodel_1_1_loop_node#typedef-networkbasetype)**  |

**Public Functions inherited from [model::LoopNode< DislocationLoopNode< dim > >](classmodel_1_1_loop_node)**

|                | Name           |
| -------------- | -------------- |
| | **[LoopNode](classmodel_1_1_loop_node#function-loopnode)**([LoopNetworkType](classmodel_1_1_loop_node#typedef-loopnetworktype) *const loopNetwork_in, const std::shared_ptr< [LoopType](classmodel_1_1_loop_node#typedef-looptype) > & loop_in, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_loop_node#typedef-networknodetype) > & networkNode_in) |
| | **[~LoopNode](classmodel_1_1_loop_node#function-~loopnode)**() |
| void | **[resetLoop](classmodel_1_1_loop_node#function-resetloop)**(const std::shared_ptr< [LoopType](classmodel_1_1_loop_node#typedef-looptype) > & newLoop) |
| bool | **[isIsolated](classmodel_1_1_loop_node#function-isisolated)**() const |
| const std::shared_ptr< [LoopType](classmodel_1_1_loop_node#typedef-looptype) > & | **[loop](classmodel_1_1_loop_node#function-loop)**() const |
| size_t | **[gID](classmodel_1_1_loop_node#function-gid)**() const |
| void | **[addLoopLink](classmodel_1_1_loop_node#function-addlooplink)**([LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](classmodel_1_1_loop_node#function-removelooplink)**([LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) *const pL) |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_loop_node#function-tag)**() const |

**Public Attributes inherited from [model::LoopNode< DislocationLoopNode< dim > >](classmodel_1_1_loop_node)**

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [NetworkNodeType](classmodel_1_1_loop_node#typedef-networknodetype) > | **[networkNode](classmodel_1_1_loop_node#variable-networknode)**  |
| std::pair< [LoopNodeType](classmodel_1_1_loop_node#typedef-loopnodetype) *, [LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) * > | **[prev](classmodel_1_1_loop_node#variable-prev)**  |
| std::pair< [LoopNodeType](classmodel_1_1_loop_node#typedef-loopnodetype) *, [LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) * > | **[next](classmodel_1_1_loop_node#variable-next)**  |
| int | **[verboseLevel](classmodel_1_1_loop_node#variable-verboselevel)**  |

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
class model::DislocationLoopNode;
```

## Public Types Documentation

### typedef DislocationLoopNodeType

```cpp
typedef DislocationLoopNode<dim> model::DislocationLoopNode< dim >::DislocationLoopNodeType;
```


### typedef TraitsType

```cpp
typedef TypeTraits<DislocationLoopNodeType> model::DislocationLoopNode< dim >::TraitsType;
```


### typedef LoopNetworkType

```cpp
typedef TraitsType::LoopNetworkType model::DislocationLoopNode< dim >::LoopNetworkType;
```


### typedef LoopType

```cpp
typedef TraitsType::LoopType model::DislocationLoopNode< dim >::LoopType;
```


### typedef LoopNodeType

```cpp
typedef TraitsType::LoopNodeType model::DislocationLoopNode< dim >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef TraitsType::LoopLinkType model::DislocationLoopNode< dim >::LoopLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::DislocationLoopNode< dim >::NetworkNodeType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::DislocationLoopNode< dim >::NetworkLinkType;
```


### typedef FlowType

```cpp
typedef TraitsType::FlowType model::DislocationLoopNode< dim >::FlowType;
```


### typedef VectorDim

```cpp
typedef TraitsType::VectorDim model::DislocationLoopNode< dim >::VectorDim;
```


### typedef VectorLowerDim

```cpp
typedef TraitsType::VectorLowerDim model::DislocationLoopNode< dim >::VectorLowerDim;
```


### typedef SplineNodeType

```cpp
typedef SplineNode<DislocationLoopNode<dim>,dim,0,Hermite> model::DislocationLoopNode< dim >::SplineNodeType;
```


## Public Functions Documentation

### function DislocationLoopNode

```cpp
DislocationLoopNode(
    LoopNetworkType * const ,
    const std::shared_ptr< LoopType > & ,
    const std::shared_ptr< NetworkNodeType > & ,
    const VectorDim & ,
    const std::shared_ptr< PeriodicPlanePatch< dim >> & ,
    const std::pair< const std::shared_ptr< PeriodicPlaneEdge< dim >>, const std::shared_ptr< PeriodicPlaneEdge< dim >>> & 
)
```


### function DislocationLoopNode

```cpp
DislocationLoopNode(
    LoopNetworkType * const ,
    const std::shared_ptr< LoopType > & ,
    const std::shared_ptr< NetworkNodeType > & ,
    const LoopLinkType * const 
)
```


### function clone

```cpp
std::shared_ptr< DislocationLoopNode > clone(
    const std::shared_ptr< LoopType > & ,
    const std::shared_ptr< NetworkNodeType > & 
) const
```


### function periodicPrev

```cpp
const DislocationLoopNodeType * periodicPrev() const
```


### function periodicNext

```cpp
const DislocationLoopNodeType * periodicNext() const
```


### function boundaryPrev

```cpp
std::vector< DislocationLoopNodeType * > boundaryPrev() const
```


### function boundaryNext

```cpp
std::vector< DislocationLoopNodeType * > boundaryNext() const
```


### function updateGeometry

```cpp
void updateGeometry()
```


### function updateConfinedGeometry

```cpp
void updateConfinedGeometry()
```


### function set_P

```cpp
void set_P(
    const VectorDim & 
)
```


### function set_P

```cpp
void set_P(
    const VectorLowerDim & 
)
```


### function periodicPlanePatch

```cpp
std::shared_ptr< PeriodicPlanePatch< dim > > periodicPlanePatch() const
```


### function isRemovable

```cpp
std::pair< bool, size_t > isRemovable(
    const double & Lmin,
    const double & Lmax,
    const double & relAreaTh
)
```


### function isMovableTo

```cpp
bool isMovableTo(
    const VectorDim & X
) const
```


### function isContractableTo

```cpp
bool isContractableTo(
    const LoopNodeType *const other
) const
```


### function isGeometricallyRemovable

```cpp
bool isGeometricallyRemovable(
    const double & Lmin,
    const double & Lmax,
    const double & relAreaTh
)
```


### function initFromFile

```cpp
static void initFromFile(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable verboseDislocationLoopNode

```cpp
static int verboseDislocationLoopNode =0;
```


### variable periodicPlaneEdge

```cpp
const std::pair< const std::shared_ptr< PeriodicPlaneEdge< dim > >, const std::shared_ptr< PeriodicPlaneEdge< dim > > > periodicPlaneEdge;
```


-------------------------------

Updated on 2026-07-29 at 15:38:55 +0000
