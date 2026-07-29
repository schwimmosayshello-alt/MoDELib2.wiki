---

![Diagram](images/classmodel_1_1_dislocation_loop_link__inherit__graph.jpg)
title: model::DislocationLoopLink

---

# model::DislocationLoopLink



 [More...](#detailed-description)


`#include <DislocationLoopLink.h>`

Inherits from [model::LoopLink< DislocationLoopLink< dim > >](classmodel_1_1_loop_link), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationLoopLink](classmodel_1_1_dislocation_loop_link)< dim > > | **[TraitsType](classmodel_1_1_dislocation_loop_link#typedef-traitstype)**  |
| typedef [TraitsType::LoopNetworkType](structmodel_1_1_dislocation_network_traits_base#typedef-loopnetworktype) | **[LoopNetworkType](classmodel_1_1_dislocation_loop_link#typedef-loopnetworktype)**  |
| typedef TraitsType::LoopType | **[LoopType](classmodel_1_1_dislocation_loop_link#typedef-looptype)**  |
| typedef TraitsType::LoopNodeType | **[LoopNodeType](classmodel_1_1_dislocation_loop_link#typedef-loopnodetype)**  |
| typedef [TraitsType::LoopLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-looplinktype) | **[LoopLinkType](classmodel_1_1_dislocation_loop_link#typedef-looplinktype)**  |
| typedef [TraitsType::NetworkNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-networknodetype) | **[NetworkNodeType](classmodel_1_1_dislocation_loop_link#typedef-networknodetype)**  |
| typedef [TraitsType::NetworkLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-networklinktype) | **[NetworkLinkType](classmodel_1_1_dislocation_loop_link#typedef-networklinktype)**  |
| typedef [TraitsType::FlowType](structmodel_1_1_dislocation_network_traits_base#typedef-flowtype) | **[FlowType](classmodel_1_1_dislocation_loop_link#typedef-flowtype)**  |
| typedef [TraitsType::VectorDim](structmodel_1_1_dislocation_network_traits_base#typedef-vectordim) | **[VectorDim](classmodel_1_1_dislocation_loop_link#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLoopLink](classmodel_1_1_dislocation_loop_link#function-dislocationlooplink)**(const std::shared_ptr< [LoopNodeType](classmodel_1_1_dislocation_loop_link#typedef-loopnodetype) > & so, const std::shared_ptr< [LoopNodeType](classmodel_1_1_dislocation_loop_link#typedef-loopnodetype) > & si, const std::shared_ptr< [LoopType](classmodel_1_1_dislocation_loop_link#typedef-looptype) > & pL) |
| bool | **[hasNetworkLink](classmodel_1_1_dislocation_loop_link#function-hasnetworklink)**() const |
| std::shared_ptr< [PeriodicPlanePatch](structmodel_1_1_periodic_plane_patch)< dim > > | **[periodicPlanePatch](classmodel_1_1_dislocation_loop_link#function-periodicplanepatch)**() const |
| [CatmullRomSplineSegment](classmodel_1_1_catmull_rom_spline_segment)< dim > | **[spline](classmodel_1_1_dislocation_loop_link#function-spline)**() const |
| const [LoopLinkType](classmodel_1_1_dislocation_loop_link#typedef-looplinktype) * | **[twinnedLink](classmodel_1_1_dislocation_loop_link#function-twinnedlink)**() const |
| void | **[initFromFile](classmodel_1_1_dislocation_loop_link#function-initfromfile)**(const [std::string](triangle_8cpp#variable-string) & fileName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseDislocationLoopLink](classmodel_1_1_dislocation_loop_link#variable-verbosedislocationlooplink)**  |

## Additional inherited members

**Public Types inherited from [model::LoopLink< DislocationLoopLink< dim > >](classmodel_1_1_loop_link)**

|                | Name           |
| -------------- | -------------- |
| typedef std::array< size_t, 3 > | **[KeyType](classmodel_1_1_loop_link#typedef-keytype)**  |

**Public Functions inherited from [model::LoopLink< DislocationLoopLink< dim > >](classmodel_1_1_loop_link)**

|                | Name           |
| -------------- | -------------- |
| [KeyType](classmodel_1_1_loop_link#typedef-keytype) | **[loopLinkKey](classmodel_1_1_loop_link#function-looplinkkey)**(const std::shared_ptr< [LoopType](classmodel_1_1_loop_link#typedef-looptype) > & loop, const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > & Ni, const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > & Nj) |
| | **[LoopLink](classmodel_1_1_loop_link#function-looplink)**(const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > & so, const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > & si, const std::shared_ptr< [LoopType](classmodel_1_1_loop_link#typedef-looptype) > & pL) |
| | **[~LoopLink](classmodel_1_1_loop_link#function-~looplink)**() |
| const std::shared_ptr< [NetworkLinkType](classmodel_1_1_loop_link#typedef-networklinktype) > & | **[networkLink](classmodel_1_1_loop_link#function-networklink)**() const |
| Derived * | **[twin](classmodel_1_1_loop_link#function-twin)**() const |
| std::shared_ptr< [NetworkLinkType](classmodel_1_1_loop_link#typedef-networklinktype) > | **[getNetworkLink](classmodel_1_1_loop_link#function-getnetworklink)**() |
| void | **[resetNetworkLink](classmodel_1_1_loop_link#function-resetnetworklink)**() |
| const [FlowType](classmodel_1_1_loop_link#typedef-flowtype) & | **[flow](classmodel_1_1_loop_link#function-flow)**() const |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_loop_link#function-tag)**() const |

**Public Attributes inherited from [model::LoopLink< DislocationLoopLink< dim > >](classmodel_1_1_loop_link)**

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](classmodel_1_1_loop_link#variable-verboselevel)**  |
| const [KeyType](classmodel_1_1_loop_link#typedef-keytype) | **[key](classmodel_1_1_loop_link#variable-key)**  |
| const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > | **[source](classmodel_1_1_loop_link#variable-source)**  |
| const std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_link#typedef-loopnodetype) > | **[sink](classmodel_1_1_loop_link#variable-sink)**  |
| const std::shared_ptr< [LoopType](classmodel_1_1_loop_link#typedef-looptype) > | **[loop](classmodel_1_1_loop_link#variable-loop)**  |
| Derived * | **[prev](classmodel_1_1_loop_link#variable-prev)**  |
| Derived * | **[next](classmodel_1_1_loop_link#variable-next)**  |

**Friends inherited from [model::LoopLink< DislocationLoopLink< dim > >](classmodel_1_1_loop_link)**

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](classmodel_1_1_loop_link#friend-operator<<)**(T & os, const [LoopLink](classmodel_1_1_loop_link)< Derived > & ll)  |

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

Updated on 2026-07-29 at 15:48:48 +0000
