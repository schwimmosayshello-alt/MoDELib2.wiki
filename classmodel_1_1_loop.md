---
title: model::Loop

---

# model::Loop



 [More...](#detailed-description)


`#include <Loop.h>`

Inherits from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md), [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md), std::set< TypeTraits< Derived >::LoopLinkType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNetworkType](Classes/classmodel_1_1_loop.md#typedef-loopnetworktype) | **[LoopNetworkType](Classes/classmodel_1_1_loop.md#typedef-loopnetworktype)**  |
| typedef [NetworkBase](Classes/classmodel_1_1_network_base.md)< Derived, size_t > | **[NetworkBaseType](Classes/classmodel_1_1_loop.md#typedef-networkbasetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNodeType](Classes/classmodel_1_1_loop.md#typedef-loopnodetype) | **[LoopNodeType](Classes/classmodel_1_1_loop.md#typedef-loopnodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) | **[LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype)**  |
| typedef std::set< [LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) * > | **[LoopLinkContainerType](Classes/classmodel_1_1_loop.md#typedef-looplinkcontainertype)**  |
| typedef std::deque< const [LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) * > | **[LoopLinkSequenceType](Classes/classmodel_1_1_loop.md#typedef-looplinksequencetype)**  |
| typedef std::deque< std::pair< std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop.md#typedef-loopnodetype) >, std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop.md#typedef-loopnodetype) > > > | **[LoopNodeSequenceType](Classes/classmodel_1_1_loop.md#typedef-loopnodesequencetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [LoopLinkType](Classes/classmodel_1_1_loop.md#typedef-looplinktype) >::[FlowType](Classes/classmodel_1_1_loop.md#typedef-flowtype) | **[FlowType](Classes/classmodel_1_1_loop.md#typedef-flowtype)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](Classes/classmodel_1_1_loop.md#variable-verboselevel)**  |

## Additional inherited members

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
template <typename Derived >
class model::Loop;
```

## Public Types Documentation

### typedef LoopNetworkType

```cpp
typedef TypeTraits<Derived>::LoopNetworkType model::Loop< Derived >::LoopNetworkType;
```


### typedef NetworkBaseType

```cpp
typedef NetworkBase<Derived,size_t> model::Loop< Derived >::NetworkBaseType;
```


### typedef LoopNodeType

```cpp
typedef TypeTraits<Derived>::LoopNodeType model::Loop< Derived >::LoopNodeType;
```


### typedef LoopLinkType

```cpp
typedef TypeTraits<Derived>::LoopLinkType model::Loop< Derived >::LoopLinkType;
```


### typedef LoopLinkContainerType

```cpp
typedef std::set<LoopLinkType*> model::Loop< Derived >::LoopLinkContainerType;
```


### typedef LoopLinkSequenceType

```cpp
typedef std::deque<const LoopLinkType*> model::Loop< Derived >::LoopLinkSequenceType;
```


### typedef LoopNodeSequenceType

```cpp
typedef std::deque<std::pair<std::shared_ptr<LoopNodeType>,std::shared_ptr<LoopNodeType> > > model::Loop< Derived >::LoopNodeSequenceType;
```


### typedef FlowType

```cpp
typedef TypeTraits<LoopLinkType>::FlowType model::Loop< Derived >::FlowType;
```


## Public Functions Documentation

### function Loop

```cpp
inline Loop(
    LoopNetworkType *const loopNetwork_in,
    const FlowType & f
)
```


### function ~Loop

```cpp
inline ~Loop()
```


### function update

```cpp
inline void update()
```


### function flow

```cpp
inline const FlowType & flow() const
```


### function loopLinks

```cpp
inline LoopLinkContainerType & loopLinks()
```


### function loopLinks

```cpp
inline const LoopLinkContainerType & loopLinks() const
```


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


### function linkSequence

```cpp
inline LoopLinkSequenceType linkSequence() const
```


### function nodeSequence

```cpp
inline LoopNodeSequenceType nodeSequence() const
```


### function nodeIDSequence

```cpp
inline std::deque< size_t > nodeIDSequence() const
```


### function linkStartingAt

```cpp
inline std::pair< bool, LoopLinkType * > linkStartingAt(
    const std::shared_ptr< LoopNodeType > & Ni
) const
```


### function isLoop

```cpp
inline bool isLoop() const
```


### function isIsolated

```cpp
inline bool isIsolated() const
```


### function tag

```cpp
inline std::string tag() const
```


the string "i->j" where i is source()->sID and j=sink()->sID


### function printLoop

```cpp
inline void printLoop() const
```


## Public Attributes Documentation

### variable verboseLevel

```cpp
static int verboseLevel =0;
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000