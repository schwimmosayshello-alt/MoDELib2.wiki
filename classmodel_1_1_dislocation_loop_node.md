---
title: model::DislocationLoopNode

---

# model::DislocationLoopNode



 [More...](#detailed-description)


`#include <DislocationLoopNode.h>`

Inherits from [model::LoopNode< DislocationLoopNode< dim > >](Classes/classmodel_1_1_loop_node.md), [model::SplineNode< DislocationLoopNode< dim >, dim, 0, Hermite >](Classes/classmodel_1_1_spline_node.md), [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [DislocationLoopNode](Classes/classmodel_1_1_dislocation_loop_node.md)< dim > | **[DislocationLoopNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-dislocationloopnodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationLoopNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-dislocationloopnodetype) > | **[TraitsType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-traitstype)**  |
| typedef TraitsType::LoopNetworkType | **[LoopNetworkType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-loopnetworktype)**  |
| typedef TraitsType::LoopType | **[LoopType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-looptype)**  |
| typedef TraitsType::LoopNodeType | **[LoopNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-loopnodetype)**  |
| typedef TraitsType::LoopLinkType | **[LoopLinkType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-looplinktype)**  |
| typedef TraitsType::NetworkNodeType | **[NetworkNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-networknodetype)**  |
| typedef TraitsType::NetworkLinkType | **[NetworkLinkType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-networklinktype)**  |
| typedef TraitsType::FlowType | **[FlowType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-flowtype)**  |
| typedef TraitsType::VectorDim | **[VectorDim](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-vectordim)**  |
| typedef TraitsType::VectorLowerDim | **[VectorLowerDim](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-vectorlowerdim)**  |
| typedef [SplineNode](Classes/classmodel_1_1_spline_node.md)< [DislocationLoopNode](Classes/classmodel_1_1_dislocation_loop_node.md)< dim >, dim, 0, [Hermite](Classes/structmodel_1_1_hermite.md) > | **[SplineNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-splinenodetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLoopNode](Classes/classmodel_1_1_dislocation_loop_node.md#function-dislocationloopnode)**([LoopNetworkType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-loopnetworktype) * const , const std::shared_ptr< [LoopType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-looptype) > & , const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-networknodetype) > & , const [VectorDim](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-vectordim) & , const std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim >> & , const std::pair< const std::shared_ptr< [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim >>, const std::shared_ptr< [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim >>> & ) |
| | **[DislocationLoopNode](Classes/classmodel_1_1_dislocation_loop_node.md#function-dislocationloopnode)**([LoopNetworkType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-loopnetworktype) * const , const std::shared_ptr< [LoopType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-looptype) > & , const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-networknodetype) > & , const [LoopLinkType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-looplinktype) * const ) |
| std::shared_ptr< [DislocationLoopNode](Classes/classmodel_1_1_dislocation_loop_node.md) > | **[clone](Classes/classmodel_1_1_dislocation_loop_node.md#function-clone)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-looptype) > & , const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-networknodetype) > & ) const |
| const [DislocationLoopNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-dislocationloopnodetype) * | **[periodicPrev](Classes/classmodel_1_1_dislocation_loop_node.md#function-periodicprev)**() const |
| const [DislocationLoopNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-dislocationloopnodetype) * | **[periodicNext](Classes/classmodel_1_1_dislocation_loop_node.md#function-periodicnext)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-dislocationloopnodetype) * > | **[boundaryPrev](Classes/classmodel_1_1_dislocation_loop_node.md#function-boundaryprev)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-dislocationloopnodetype) * > | **[boundaryNext](Classes/classmodel_1_1_dislocation_loop_node.md#function-boundarynext)**() const |
| void | **[updateGeometry](Classes/classmodel_1_1_dislocation_loop_node.md#function-updategeometry)**() |
| void | **[updateConfinedGeometry](Classes/classmodel_1_1_dislocation_loop_node.md#function-updateconfinedgeometry)**() |
| void | **[set_P](Classes/classmodel_1_1_dislocation_loop_node.md#function-set-p)**(const [VectorDim](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-vectordim) & ) |
| void | **[set_P](Classes/classmodel_1_1_dislocation_loop_node.md#function-set-p)**(const [VectorLowerDim](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-vectorlowerdim) & ) |
| std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > > | **[periodicPlanePatch](Classes/classmodel_1_1_dislocation_loop_node.md#function-periodicplanepatch)**() const |
| std::pair< bool, size_t > | **[isRemovable](Classes/classmodel_1_1_dislocation_loop_node.md#function-isremovable)**(const double & Lmin, const double & Lmax, const double & relAreaTh) |
| bool | **[isMovableTo](Classes/classmodel_1_1_dislocation_loop_node.md#function-ismovableto)**(const [VectorDim](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-vectordim) & X) const |
| bool | **[isContractableTo](Classes/classmodel_1_1_dislocation_loop_node.md#function-iscontractableto)**(const [LoopNodeType](Classes/classmodel_1_1_dislocation_loop_node.md#typedef-loopnodetype) *const other) const |
| bool | **[isGeometricallyRemovable](Classes/classmodel_1_1_dislocation_loop_node.md#function-isgeometricallyremovable)**(const double & Lmin, const double & Lmax, const double & relAreaTh) |
| void | **[initFromFile](Classes/classmodel_1_1_dislocation_loop_node.md#function-initfromfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseDislocationLoopNode](Classes/classmodel_1_1_dislocation_loop_node.md#variable-verbosedislocationloopnode)**  |
| const std::pair< const std::shared_ptr< [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > >, const std::shared_ptr< [PeriodicPlaneEdge](Classes/structmodel_1_1_periodic_plane_edge.md)< dim > > > | **[periodicPlaneEdge](Classes/classmodel_1_1_dislocation_loop_node.md#variable-periodicplaneedge)**  |

## Additional inherited members

**Public Types inherited from [model::LoopNode< DislocationLoopNode< dim > >](Classes/classmodel_1_1_loop_node.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [NetworkBase](Classes/classmodel_1_1_network_base.md)< Derived, size_t > | **[NetworkBaseType](Classes/classmodel_1_1_loop_node.md#typedef-networkbasetype)**  |

**Public Functions inherited from [model::LoopNode< DislocationLoopNode< dim > >](Classes/classmodel_1_1_loop_node.md)**

|                | Name           |
| -------------- | -------------- |
| | **[LoopNode](Classes/classmodel_1_1_loop_node.md#function-loopnode)**([LoopNetworkType](Classes/classmodel_1_1_loop_node.md#typedef-loopnetworktype) *const loopNetwork_in, const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_node.md#typedef-looptype) > & loop_in, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_loop_node.md#typedef-networknodetype) > & networkNode_in) |
| | **[~LoopNode](Classes/classmodel_1_1_loop_node.md#function-~loopnode)**() |
| void | **[resetLoop](Classes/classmodel_1_1_loop_node.md#function-resetloop)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_node.md#typedef-looptype) > & newLoop) |
| bool | **[isIsolated](Classes/classmodel_1_1_loop_node.md#function-isisolated)**() const |
| const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_node.md#typedef-looptype) > & | **[loop](Classes/classmodel_1_1_loop_node.md#function-loop)**() const |
| size_t | **[gID](Classes/classmodel_1_1_loop_node.md#function-gid)**() const |
| void | **[addLoopLink](Classes/classmodel_1_1_loop_node.md#function-addlooplink)**([LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](Classes/classmodel_1_1_loop_node.md#function-removelooplink)**([LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) *const pL) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_loop_node.md#function-tag)**() const |

**Public Attributes inherited from [model::LoopNode< DislocationLoopNode< dim > >](Classes/classmodel_1_1_loop_node.md)**

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_loop_node.md#typedef-networknodetype) > | **[networkNode](Classes/classmodel_1_1_loop_node.md#variable-networknode)**  |
| std::pair< [LoopNodeType](Classes/classmodel_1_1_loop_node.md#typedef-loopnodetype) *, [LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) * > | **[prev](Classes/classmodel_1_1_loop_node.md#variable-prev)**  |
| std::pair< [LoopNodeType](Classes/classmodel_1_1_loop_node.md#typedef-loopnodetype) *, [LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) * > | **[next](Classes/classmodel_1_1_loop_node.md#variable-next)**  |
| int | **[verboseLevel](Classes/classmodel_1_1_loop_node.md#variable-verboselevel)**  |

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

Updated on 2026-07-21 at 19:07:54 +0000