---
title: model::LoopNode

---

# model::LoopNode



 [More...](#detailed-description)


`#include <LoopNode.h>`

Inherits from [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Derived | **[LoopNodeType](Classes/classmodel_1_1_loop_node.md#typedef-loopnodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) | **[LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopType](Classes/classmodel_1_1_loop_node.md#typedef-looptype) | **[LoopType](Classes/classmodel_1_1_loop_node.md#typedef-looptype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[NetworkNodeType](Classes/classmodel_1_1_loop_node.md#typedef-networknodetype) | **[NetworkNodeType](Classes/classmodel_1_1_loop_node.md#typedef-networknodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNetworkType](Classes/classmodel_1_1_loop_node.md#typedef-loopnetworktype) | **[LoopNetworkType](Classes/classmodel_1_1_loop_node.md#typedef-loopnetworktype)**  |
| typedef [NetworkBase](Classes/classmodel_1_1_network_base.md)< Derived, size_t > | **[NetworkBaseType](Classes/classmodel_1_1_loop_node.md#typedef-networkbasetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LoopNode](Classes/classmodel_1_1_loop_node.md#function-loopnode)**([LoopNetworkType](Classes/classmodel_1_1_loop_node.md#typedef-loopnetworktype) *const loopNetwork_in, const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_node.md#typedef-looptype) > & loop_in, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_loop_node.md#typedef-networknodetype) > & networkNode_in) |
| | **[~LoopNode](Classes/classmodel_1_1_loop_node.md#function-~loopnode)**() |
| void | **[resetLoop](Classes/classmodel_1_1_loop_node.md#function-resetloop)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_node.md#typedef-looptype) > & newLoop) |
| bool | **[isIsolated](Classes/classmodel_1_1_loop_node.md#function-isisolated)**() const |
| const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_node.md#typedef-looptype) > & | **[loop](Classes/classmodel_1_1_loop_node.md#function-loop)**() const |
| bool | **[isContractableTo](Classes/classmodel_1_1_loop_node.md#function-iscontractableto)**(const Derived *const other) const |
| size_t | **[gID](Classes/classmodel_1_1_loop_node.md#function-gid)**() const |
| void | **[addLoopLink](Classes/classmodel_1_1_loop_node.md#function-addlooplink)**([LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](Classes/classmodel_1_1_loop_node.md#function-removelooplink)**([LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) *const pL) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_loop_node.md#function-tag)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_loop_node.md#typedef-networknodetype) > | **[networkNode](Classes/classmodel_1_1_loop_node.md#variable-networknode)**  |
| std::pair< [LoopNodeType](Classes/classmodel_1_1_loop_node.md#typedef-loopnodetype) *, [LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) * > | **[prev](Classes/classmodel_1_1_loop_node.md#variable-prev)**  |
| std::pair< [LoopNodeType](Classes/classmodel_1_1_loop_node.md#typedef-loopnodetype) *, [LoopLinkType](Classes/classmodel_1_1_loop_node.md#typedef-looplinktype) * > | **[next](Classes/classmodel_1_1_loop_node.md#variable-next)**  |
| int | **[verboseLevel](Classes/classmodel_1_1_loop_node.md#variable-verboselevel)**  |

## Additional inherited members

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
template <typename Derived >
class model::LoopNode;
```

## Public Types Documentation

### typedef LoopNodeType

```cpp
typedef Derived model::LoopNode< Derived >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef TypeTraits<Derived>::LoopLinkType model::LoopNode< Derived >::LoopLinkType;
```


### typedef LoopType

```cpp
typedef TypeTraits<Derived>::LoopType model::LoopNode< Derived >::LoopType;
```


### typedef NetworkNodeType

```cpp
typedef TypeTraits<Derived>::NetworkNodeType model::LoopNode< Derived >::NetworkNodeType;
```


### typedef LoopNetworkType

```cpp
typedef TypeTraits<Derived>::LoopNetworkType model::LoopNode< Derived >::LoopNetworkType;
```


### typedef NetworkBaseType

```cpp
typedef NetworkBase<Derived,size_t> model::LoopNode< Derived >::NetworkBaseType;
```


## Public Functions Documentation

### function LoopNode

```cpp
inline LoopNode(
    LoopNetworkType *const loopNetwork_in,
    const std::shared_ptr< LoopType > & loop_in,
    const std::shared_ptr< NetworkNodeType > & networkNode_in
)
```


### function ~LoopNode

```cpp
inline ~LoopNode()
```


### function resetLoop

```cpp
inline void resetLoop(
    const std::shared_ptr< LoopType > & newLoop
)
```


### function isIsolated

```cpp
inline bool isIsolated() const
```


### function loop

```cpp
inline const std::shared_ptr< LoopType > & loop() const
```


### function isContractableTo

```cpp
inline bool isContractableTo(
    const Derived *const other
) const
```


### function gID

```cpp
inline size_t gID() const
```


The NetworkComponent::snID() of the component containing this.


### function addLoopLink

```cpp
inline void addLoopLink(
    LoopLinkType *const pL
)
```


### function removeLoopLink

```cpp
inline void removeLoopLink(
    LoopLinkType *const pL
)
```


### function tag

```cpp
inline std::string tag() const
```


the string "i" where i is this->sID


## Public Attributes Documentation

### variable networkNode

```cpp
std::shared_ptr< NetworkNodeType > networkNode;
```


### variable prev

```cpp
std::pair< LoopNodeType *, LoopLinkType * > prev;
```


### variable next

```cpp
std::pair< LoopNodeType *, LoopLinkType * > next;
```


### variable verboseLevel

```cpp
static int verboseLevel =0;
```


-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000