---

![Diagram](images/classmodel_1_1_loop__inherit__graph.jpg)
title: model::Loop

---

# model::Loop



 [More...](#detailed-description)


`#include <Loop.h>`

Inherits from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::StaticID< Derived >](classmodel_1_1_static_i_d), [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base), std::set< TypeTraits< Derived >::LoopLinkType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNetworkType](classmodel_1_1_loop#typedef-loopnetworktype) | **[LoopNetworkType](classmodel_1_1_loop#typedef-loopnetworktype)**  |
| typedef [NetworkBase](classmodel_1_1_network_base)< Derived, size_t > | **[NetworkBaseType](classmodel_1_1_loop#typedef-networkbasetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNodeType](classmodel_1_1_loop#typedef-loopnodetype) | **[LoopNodeType](classmodel_1_1_loop#typedef-loopnodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) | **[LoopLinkType](classmodel_1_1_loop#typedef-looplinktype)**  |
| typedef std::set< [LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) * > | **[LoopLinkContainerType](classmodel_1_1_loop#typedef-looplinkcontainertype)**  |
| typedef std::deque< const [LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) * > | **[LoopLinkSequenceType](classmodel_1_1_loop#typedef-looplinksequencetype)**  |
| typedef std::deque< std::pair< std::shared_ptr< [LoopNodeType](classmodel_1_1_loop#typedef-loopnodetype) >, std::shared_ptr< [LoopNodeType](classmodel_1_1_loop#typedef-loopnodetype) > > > | **[LoopNodeSequenceType](classmodel_1_1_loop#typedef-loopnodesequencetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [LoopLinkType](classmodel_1_1_loop#typedef-looplinktype) >::[FlowType](classmodel_1_1_loop#typedef-flowtype) | **[FlowType](classmodel_1_1_loop#typedef-flowtype)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](classmodel_1_1_loop#variable-verboselevel)**  |

## Additional inherited members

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

Updated on 2026-07-29 at 15:48:49 +0000
