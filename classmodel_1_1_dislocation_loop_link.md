---
title: model::DislocationLoopLink

---

# model::DislocationLoopLink



 [More...](#detailed-description)


`#include <DislocationLoopLink.h>`

Inherits from [model::LoopLink< DislocationLoopLink< dim > >](Classes/classmodel_1_1_loop_link.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationLoopLink](Classes/classmodel_1_1_dislocation_loop_link.md)< dim > > | **[TraitsType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-traitstype)**  |
| typedef [TraitsType::LoopNetworkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-loopnetworktype) | **[LoopNetworkType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-loopnetworktype)**  |
| typedef TraitsType::LoopType | **[LoopType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-looptype)**  |
| typedef TraitsType::LoopNodeType | **[LoopNodeType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-loopnodetype)**  |
| typedef [TraitsType::LoopLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-looplinktype) | **[LoopLinkType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-looplinktype)**  |
| typedef [TraitsType::NetworkNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networknodetype) | **[NetworkNodeType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-networknodetype)**  |
| typedef [TraitsType::NetworkLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networklinktype) | **[NetworkLinkType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-networklinktype)**  |
| typedef [TraitsType::FlowType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-flowtype) | **[FlowType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-flowtype)**  |
| typedef [TraitsType::VectorDim](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-vectordim) | **[VectorDim](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLoopLink](Classes/classmodel_1_1_dislocation_loop_link.md#function-dislocationlooplink)**(const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-loopnodetype) > & so, const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-loopnodetype) > & si, const std::shared_ptr< [LoopType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-looptype) > & pL) |
| bool | **[hasNetworkLink](Classes/classmodel_1_1_dislocation_loop_link.md#function-hasnetworklink)**() const |
| std::shared_ptr< [PeriodicPlanePatch](Classes/structmodel_1_1_periodic_plane_patch.md)< dim > > | **[periodicPlanePatch](Classes/classmodel_1_1_dislocation_loop_link.md#function-periodicplanepatch)**() const |
| [CatmullRomSplineSegment](Classes/classmodel_1_1_catmull_rom_spline_segment.md)< dim > | **[spline](Classes/classmodel_1_1_dislocation_loop_link.md#function-spline)**() const |
| const [LoopLinkType](Classes/classmodel_1_1_dislocation_loop_link.md#typedef-looplinktype) * | **[twinnedLink](Classes/classmodel_1_1_dislocation_loop_link.md#function-twinnedlink)**() const |
| void | **[initFromFile](Classes/classmodel_1_1_dislocation_loop_link.md#function-initfromfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseDislocationLoopLink](Classes/classmodel_1_1_dislocation_loop_link.md#variable-verbosedislocationlooplink)**  |

## Additional inherited members

**Public Types inherited from [model::LoopLink< DislocationLoopLink< dim > >](Classes/classmodel_1_1_loop_link.md)**

|                | Name           |
| -------------- | -------------- |
| typedef std::array< size_t, 3 > | **[KeyType](Classes/classmodel_1_1_loop_link.md#typedef-keytype)**  |

**Public Functions inherited from [model::LoopLink< DislocationLoopLink< dim > >](Classes/classmodel_1_1_loop_link.md)**

|                | Name           |
| -------------- | -------------- |
| [KeyType](Classes/classmodel_1_1_loop_link.md#typedef-keytype) | **[loopLinkKey](Classes/classmodel_1_1_loop_link.md#function-looplinkkey)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_link.md#typedef-looptype) > & loop, const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > & Ni, const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > & Nj) |
| | **[LoopLink](Classes/classmodel_1_1_loop_link.md#function-looplink)**(const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > & so, const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > & si, const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_link.md#typedef-looptype) > & pL) |
| | **[~LoopLink](Classes/classmodel_1_1_loop_link.md#function-~looplink)**() |
| const std::shared_ptr< [NetworkLinkType](Classes/classmodel_1_1_loop_link.md#typedef-networklinktype) > & | **[networkLink](Classes/classmodel_1_1_loop_link.md#function-networklink)**() const |
| Derived * | **[twin](Classes/classmodel_1_1_loop_link.md#function-twin)**() const |
| std::shared_ptr< [NetworkLinkType](Classes/classmodel_1_1_loop_link.md#typedef-networklinktype) > | **[getNetworkLink](Classes/classmodel_1_1_loop_link.md#function-getnetworklink)**() |
| void | **[resetNetworkLink](Classes/classmodel_1_1_loop_link.md#function-resetnetworklink)**() |
| const [FlowType](Classes/classmodel_1_1_loop_link.md#typedef-flowtype) & | **[flow](Classes/classmodel_1_1_loop_link.md#function-flow)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_loop_link.md#function-tag)**() const |

**Public Attributes inherited from [model::LoopLink< DislocationLoopLink< dim > >](Classes/classmodel_1_1_loop_link.md)**

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](Classes/classmodel_1_1_loop_link.md#variable-verboselevel)**  |
| const [KeyType](Classes/classmodel_1_1_loop_link.md#typedef-keytype) | **[key](Classes/classmodel_1_1_loop_link.md#variable-key)**  |
| const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > | **[source](Classes/classmodel_1_1_loop_link.md#variable-source)**  |
| const std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_link.md#typedef-loopnodetype) > | **[sink](Classes/classmodel_1_1_loop_link.md#variable-sink)**  |
| const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_link.md#typedef-looptype) > | **[loop](Classes/classmodel_1_1_loop_link.md#variable-loop)**  |
| Derived * | **[prev](Classes/classmodel_1_1_loop_link.md#variable-prev)**  |
| Derived * | **[next](Classes/classmodel_1_1_loop_link.md#variable-next)**  |

**Friends inherited from [model::LoopLink< DislocationLoopLink< dim > >](Classes/classmodel_1_1_loop_link.md)**

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](Classes/classmodel_1_1_loop_link.md#friend-operator<<)**(T & os, const [LoopLink](Classes/classmodel_1_1_loop_link.md)< Derived > & ll)  |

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


## Detailed Description

```cpp
template <int dim>
class model::DislocationLoopLink;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationLoopLink<dim> > model::DislocationLoopLink< dim >::TraitsType;
```


### typedef LoopNetworkType

```cpp
typedef TraitsType::LoopNetworkType model::DislocationLoopLink< dim >::LoopNetworkType;
```


### typedef LoopType

```cpp
typedef TraitsType::LoopType model::DislocationLoopLink< dim >::LoopType;
```


### typedef LoopNodeType

```cpp
typedef TraitsType::LoopNodeType model::DislocationLoopLink< dim >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef TraitsType::LoopLinkType model::DislocationLoopLink< dim >::LoopLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::DislocationLoopLink< dim >::NetworkNodeType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::DislocationLoopLink< dim >::NetworkLinkType;
```


### typedef FlowType

```cpp
typedef TraitsType::FlowType model::DislocationLoopLink< dim >::FlowType;
```


### typedef VectorDim

```cpp
typedef TraitsType::VectorDim model::DislocationLoopLink< dim >::VectorDim;
```


## Public Functions Documentation

### function DislocationLoopLink

```cpp
DislocationLoopLink(
    const std::shared_ptr< LoopNodeType > & so,
    const std::shared_ptr< LoopNodeType > & si,
    const std::shared_ptr< LoopType > & pL
)
```


### function hasNetworkLink

```cpp
bool hasNetworkLink() const
```


### function periodicPlanePatch

```cpp
std::shared_ptr< PeriodicPlanePatch< dim > > periodicPlanePatch() const
```


### function spline

```cpp
CatmullRomSplineSegment< dim > spline() const
```


### function twinnedLink

```cpp
const LoopLinkType * twinnedLink() const
```


### function initFromFile

```cpp
static void initFromFile(
    const std::string & fileName
)
```


## Public Attributes Documentation

### variable verboseDislocationLoopLink

```cpp
static int verboseDislocationLoopLink =0;
```


-------------------------------

Updated on 2026-07-21 at 19:07:54 +0000