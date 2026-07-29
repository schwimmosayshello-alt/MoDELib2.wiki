---

![Diagram](images/classmodel_1_1_loop_node__inherit__graph.jpg)
title: model::LoopNode

---

# model::LoopNode



 [More...](#detailed-description)


`#include <LoopNode.h>`

Inherits from [model::StaticID< Derived >](classmodel_1_1_static_i_d), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Derived | **[LoopNodeType](classmodel_1_1_loop_node#typedef-loopnodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) | **[LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopType](classmodel_1_1_loop_node#typedef-looptype) | **[LoopType](classmodel_1_1_loop_node#typedef-looptype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[NetworkNodeType](classmodel_1_1_loop_node#typedef-networknodetype) | **[NetworkNodeType](classmodel_1_1_loop_node#typedef-networknodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNetworkType](classmodel_1_1_loop_node#typedef-loopnetworktype) | **[LoopNetworkType](classmodel_1_1_loop_node#typedef-loopnetworktype)**  |
| typedef [NetworkBase](classmodel_1_1_network_base)< Derived, size_t > | **[NetworkBaseType](classmodel_1_1_loop_node#typedef-networkbasetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LoopNode](classmodel_1_1_loop_node#function-loopnode)**([LoopNetworkType](classmodel_1_1_loop_node#typedef-loopnetworktype) *const loopNetwork_in, const std::shared_ptr< [LoopType](classmodel_1_1_loop_node#typedef-looptype) > & loop_in, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_loop_node#typedef-networknodetype) > & networkNode_in) |
| | **[~LoopNode](classmodel_1_1_loop_node#function-~loopnode)**() |
| void | **[resetLoop](classmodel_1_1_loop_node#function-resetloop)**(const std::shared_ptr< [LoopType](classmodel_1_1_loop_node#typedef-looptype) > & newLoop) |
| bool | **[isIsolated](classmodel_1_1_loop_node#function-isisolated)**() const |
| const std::shared_ptr< [LoopType](classmodel_1_1_loop_node#typedef-looptype) > & | **[loop](classmodel_1_1_loop_node#function-loop)**() const |
| bool | **[isContractableTo](classmodel_1_1_loop_node#function-iscontractableto)**(const Derived *const other) const |
| size_t | **[gID](classmodel_1_1_loop_node#function-gid)**() const |
| void | **[addLoopLink](classmodel_1_1_loop_node#function-addlooplink)**([LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](classmodel_1_1_loop_node#function-removelooplink)**([LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) *const pL) |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_loop_node#function-tag)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [NetworkNodeType](classmodel_1_1_loop_node#typedef-networknodetype) > | **[networkNode](classmodel_1_1_loop_node#variable-networknode)**  |
| std::pair< [LoopNodeType](classmodel_1_1_loop_node#typedef-loopnodetype) *, [LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) * > | **[prev](classmodel_1_1_loop_node#variable-prev)**  |
| std::pair< [LoopNodeType](classmodel_1_1_loop_node#typedef-loopnodetype) *, [LoopLinkType](classmodel_1_1_loop_node#typedef-looplinktype) * > | **[next](classmodel_1_1_loop_node#variable-next)**  |
| int | **[verboseLevel](classmodel_1_1_loop_node#variable-verboselevel)**  |

## Additional inherited members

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

Updated on 2026-07-29 at 15:47:13 +0000
