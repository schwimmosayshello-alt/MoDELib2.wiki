---
title: model::LoopNetwork

---

# model::LoopNetwork



 [More...](#detailed-description)


`#include <LoopNetwork.h>`

Inherits from [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](Classes/structmodel_1_1_weak_ptr_factory.md), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopNodeType >](Classes/structmodel_1_1_weak_ptr_factory.md), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkNodeType >](Classes/structmodel_1_1_weak_ptr_factory.md), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkLinkType >](Classes/structmodel_1_1_weak_ptr_factory.md), std::map< TypeTraits< Derived >::LoopLinkType::KeyType, TypeTraits< Derived >::LoopLinkType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) | **[LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[NetworkNodeType](Classes/classmodel_1_1_loop_network.md#typedef-networknodetype) | **[NetworkNodeType](Classes/classmodel_1_1_loop_network.md#typedef-networknodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopLinkType](Classes/classmodel_1_1_loop_network.md#typedef-looplinktype) | **[LoopLinkType](Classes/classmodel_1_1_loop_network.md#typedef-looplinktype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[NetworkLinkType](Classes/classmodel_1_1_loop_network.md#typedef-networklinktype) | **[NetworkLinkType](Classes/classmodel_1_1_loop_network.md#typedef-networklinktype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopType](Classes/classmodel_1_1_loop_network.md#typedef-looptype) | **[LoopType](Classes/classmodel_1_1_loop_network.md#typedef-looptype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[FlowType](Classes/classmodel_1_1_loop_network.md#typedef-flowtype) | **[FlowType](Classes/classmodel_1_1_loop_network.md#typedef-flowtype)**  |
| typedef [WeakPtrFactory](Classes/structmodel_1_1_weak_ptr_factory.md)< Derived, [LoopType](Classes/classmodel_1_1_loop_network.md#typedef-looptype) > | **[LoopContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopcontainertype)**  |
| typedef std::map< typename LoopLinkType::KeyType, [LoopLinkType](Classes/classmodel_1_1_loop_network.md#typedef-looplinktype) > | **[LoopLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-looplinkcontainertype)**  |
| typedef [WeakPtrFactory](Classes/structmodel_1_1_weak_ptr_factory.md)< Derived, [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) > | **[LoopNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodecontainertype)**  |
| typedef [WeakPtrFactory](Classes/structmodel_1_1_weak_ptr_factory.md)< Derived, [NetworkNodeType](Classes/classmodel_1_1_loop_network.md#typedef-networknodetype) > | **[NetworkNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networknodecontainertype)**  |
| typedef [WeakPtrFactory](Classes/structmodel_1_1_weak_ptr_factory.md)< Derived, [NetworkLinkType](Classes/classmodel_1_1_loop_network.md#typedef-networklinktype) > | **[NetworkLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networklinkcontainertype)**  |
| typedef [LoopNodeContainerType::SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype)**  |
| typedef [NetworkNodeContainerType::SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [LoopContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopcontainertype) & | **[loops](Classes/classmodel_1_1_loop_network.md#function-loops)**() const |
| [LoopContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopcontainertype) & | **[loops](Classes/classmodel_1_1_loop_network.md#function-loops)**() |
| const [LoopNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodecontainertype) & | **[loopNodes](Classes/classmodel_1_1_loop_network.md#function-loopnodes)**() const |
| [LoopNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodecontainertype) & | **[loopNodes](Classes/classmodel_1_1_loop_network.md#function-loopnodes)**() |
| const [NetworkNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networknodecontainertype) & | **[networkNodes](Classes/classmodel_1_1_loop_network.md#function-networknodes)**() const |
| [NetworkNodeContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networknodecontainertype) & | **[networkNodes](Classes/classmodel_1_1_loop_network.md#function-networknodes)**() |
| [LoopLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_loop_network.md#function-looplinks)**() |
| const [LoopLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_loop_network.md#function-looplinks)**() const |
| [NetworkLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networklinkcontainertype) & | **[networkLinks](Classes/classmodel_1_1_loop_network.md#function-networklinks)**() |
| const [NetworkLinkContainerType](Classes/classmodel_1_1_loop_network.md#typedef-networklinkcontainertype) & | **[networkLinks](Classes/classmodel_1_1_loop_network.md#function-networklinks)**() const |
| void | **[insertLoop](Classes/classmodel_1_1_loop_network.md#function-insertloop)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_network.md#typedef-looptype) > & loop, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) >> nodes) |
| void | **[insertLoop](Classes/classmodel_1_1_loop_network.md#function-insertloop)**(const std::shared_ptr< [LoopType](Classes/classmodel_1_1_loop_network.md#typedef-looptype) > & loop, const std::deque< std::shared_ptr< [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) >> nodes) |
| void | **[deleteLoop](Classes/classmodel_1_1_loop_network.md#function-deleteloop)**(const size_t & loopID) |
| [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) | **[expandNetworkLink](Classes/classmodel_1_1_loop_network.md#function-expandnetworklink)**(const std::shared_ptr< [NetworkLinkType](Classes/classmodel_1_1_loop_network.md#typedef-networklinktype) > & Lij, const [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) & networkNode) |
| [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) | **[expandLoopLink](Classes/classmodel_1_1_loop_network.md#function-expandlooplink)**(const [LoopLinkType](Classes/classmodel_1_1_loop_network.md#typedef-looplinktype) & Lij, const [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) & loopNode) |
| void | **[removeNetworkNode](Classes/classmodel_1_1_loop_network.md#function-removenetworknode)**(const size_t & nodeID) |
| void | **[removeNetworkNode](Classes/classmodel_1_1_loop_network.md#function-removenetworknode)**(const [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) & node) |
| void | **[removeLoopNode](Classes/classmodel_1_1_loop_network.md#function-removeloopnode)**(const size_t & nodeID) |
| void | **[removeLoopNode](Classes/classmodel_1_1_loop_network.md#function-removeloopnode)**(const [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) & node) |
| bool | **[contractLoopNodes](Classes/classmodel_1_1_loop_network.md#function-contractloopnodes)**(const [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) *const Ni, const [LoopNodeType](Classes/classmodel_1_1_loop_network.md#typedef-loopnodetype) *const Nj) |
| bool | **[contractLoopNodes](Classes/classmodel_1_1_loop_network.md#function-contractloopnodes)**(const [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) & Ni, const [SharedLoopNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharedloopnodeptrtype) & Nj) |
| bool | **[contractNetworkNodes](Classes/classmodel_1_1_loop_network.md#function-contractnetworknodes)**(const [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) & Ni, const [SharedNetworkNodePtrType](Classes/classmodel_1_1_loop_network.md#typedef-sharednetworknodeptrtype) & Nj) |
| void | **[printLoops](Classes/classmodel_1_1_loop_network.md#function-printloops)**() const |
| void | **[printLoopNodes](Classes/classmodel_1_1_loop_network.md#function-printloopnodes)**() const |
| void | **[printNetworkNodes](Classes/classmodel_1_1_loop_network.md#function-printnetworknodes)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](Classes/classmodel_1_1_loop_network.md#variable-verboselevel)**  |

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

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[create](Classes/structmodel_1_1_weak_ptr_factory.md#function-create)**(const Args &... args) |
| [SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[get](Classes/structmodel_1_1_weak_ptr_factory.md#function-get)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| const ValueType & | **[getRef](Classes/structmodel_1_1_weak_ptr_factory.md#function-getref)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[clone](Classes/structmodel_1_1_weak_ptr_factory.md#function-clone)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key, const Args &... args) |

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopNodeType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopNodeType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[create](Classes/structmodel_1_1_weak_ptr_factory.md#function-create)**(const Args &... args) |
| [SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[get](Classes/structmodel_1_1_weak_ptr_factory.md#function-get)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| const ValueType & | **[getRef](Classes/structmodel_1_1_weak_ptr_factory.md#function-getref)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[clone](Classes/structmodel_1_1_weak_ptr_factory.md#function-clone)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key, const Args &... args) |

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkNodeType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkNodeType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[create](Classes/structmodel_1_1_weak_ptr_factory.md#function-create)**(const Args &... args) |
| [SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[get](Classes/structmodel_1_1_weak_ptr_factory.md#function-get)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| const ValueType & | **[getRef](Classes/structmodel_1_1_weak_ptr_factory.md#function-getref)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[clone](Classes/structmodel_1_1_weak_ptr_factory.md#function-clone)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key, const Args &... args) |

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkLinkType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkLinkType >](Classes/structmodel_1_1_weak_ptr_factory.md)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[create](Classes/structmodel_1_1_weak_ptr_factory.md#function-create)**(const Args &... args) |
| [SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[get](Classes/structmodel_1_1_weak_ptr_factory.md#function-get)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| const ValueType & | **[getRef](Classes/structmodel_1_1_weak_ptr_factory.md#function-getref)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-sharedptrtype) | **[clone](Classes/structmodel_1_1_weak_ptr_factory.md#function-clone)**(const [KeyType](Classes/structmodel_1_1_weak_ptr_factory.md#typedef-keytype) & key, const Args &... args) |


## Detailed Description

```cpp
template <typename Derived >
class model::LoopNetwork;
```

## Public Types Documentation

### typedef LoopNodeType

```cpp
typedef TypeTraits<Derived>::LoopNodeType model::LoopNetwork< Derived >::LoopNodeType;
```


### typedef NetworkNodeType

```cpp
typedef TypeTraits<Derived>::NetworkNodeType model::LoopNetwork< Derived >::NetworkNodeType;
```


### typedef LoopLinkType

```cpp
typedef TypeTraits<Derived>::LoopLinkType model::LoopNetwork< Derived >::LoopLinkType;
```


### typedef NetworkLinkType

```cpp
typedef TypeTraits<Derived>::NetworkLinkType model::LoopNetwork< Derived >::NetworkLinkType;
```


### typedef LoopType

```cpp
typedef TypeTraits<Derived>::LoopType model::LoopNetwork< Derived >::LoopType;
```


### typedef FlowType

```cpp
typedef TypeTraits<Derived>::FlowType model::LoopNetwork< Derived >::FlowType;
```


### typedef LoopContainerType

```cpp
typedef WeakPtrFactory<Derived,LoopType> model::LoopNetwork< Derived >::LoopContainerType;
```


### typedef LoopLinkContainerType

```cpp
typedef std::map<typename LoopLinkType::KeyType,LoopLinkType> model::LoopNetwork< Derived >::LoopLinkContainerType;
```


### typedef LoopNodeContainerType

```cpp
typedef WeakPtrFactory<Derived,LoopNodeType> model::LoopNetwork< Derived >::LoopNodeContainerType;
```


### typedef NetworkNodeContainerType

```cpp
typedef WeakPtrFactory<Derived,NetworkNodeType> model::LoopNetwork< Derived >::NetworkNodeContainerType;
```


### typedef NetworkLinkContainerType

```cpp
typedef WeakPtrFactory<Derived,NetworkLinkType> model::LoopNetwork< Derived >::NetworkLinkContainerType;
```


### typedef SharedLoopNodePtrType

```cpp
typedef LoopNodeContainerType::SharedPtrType model::LoopNetwork< Derived >::SharedLoopNodePtrType;
```


### typedef SharedNetworkNodePtrType

```cpp
typedef NetworkNodeContainerType::SharedPtrType model::LoopNetwork< Derived >::SharedNetworkNodePtrType;
```


## Public Functions Documentation

### function loops

```cpp
inline const LoopContainerType & loops() const
```


### function loops

```cpp
inline LoopContainerType & loops()
```


### function loopNodes

```cpp
inline const LoopNodeContainerType & loopNodes() const
```


### function loopNodes

```cpp
inline LoopNodeContainerType & loopNodes()
```


### function networkNodes

```cpp
inline const NetworkNodeContainerType & networkNodes() const
```


### function networkNodes

```cpp
inline NetworkNodeContainerType & networkNodes()
```


### function loopLinks

```cpp
inline LoopLinkContainerType & loopLinks()
```


### function loopLinks

```cpp
inline const LoopLinkContainerType & loopLinks() const
```


### function networkLinks

```cpp
inline NetworkLinkContainerType & networkLinks()
```


### function networkLinks

```cpp
inline const NetworkLinkContainerType & networkLinks() const
```


### function insertLoop

```cpp
inline void insertLoop(
    const std::shared_ptr< LoopType > & loop,
    const std::vector< std::shared_ptr< LoopNodeType >> nodes
)
```


nodesin the loop 

[loopInput][Loop](Classes/classmodel_1_1_loop.md) constructor arguments


Inserts a [Loop](Classes/classmodel_1_1_loop.md) connecting the sequence of nodes, The loop constructor arguments loopInput are forwarded to the loop constructor.


### function insertLoop

```cpp
inline void insertLoop(
    const std::shared_ptr< LoopType > & loop,
    const std::deque< std::shared_ptr< LoopNodeType >> nodes
)
```


nodesin the loop 

[loopInput][Loop](Classes/classmodel_1_1_loop.md) constructor arguments


Inserts a [Loop](Classes/classmodel_1_1_loop.md) connecting the sequence of nodes, The loop constructor arguments loopInput are forwarded to the loop constructor.


### function deleteLoop

```cpp
inline void deleteLoop(
    const size_t & loopID
)
```


### function expandNetworkLink

```cpp
inline SharedNetworkNodePtrType expandNetworkLink(
    const std::shared_ptr< NetworkLinkType > & Lij,
    const SharedNetworkNodePtrType & networkNode
)
```


### function expandLoopLink

```cpp
inline SharedLoopNodePtrType expandLoopLink(
    const LoopLinkType & Lij,
    const SharedLoopNodePtrType & loopNode
)
```


### function removeNetworkNode

```cpp
inline void removeNetworkNode(
    const size_t & nodeID
)
```


### function removeNetworkNode

```cpp
inline void removeNetworkNode(
    const SharedNetworkNodePtrType & node
)
```


### function removeLoopNode

```cpp
inline void removeLoopNode(
    const size_t & nodeID
)
```


### function removeLoopNode

```cpp
inline void removeLoopNode(
    const SharedLoopNodePtrType & node
)
```


### function contractLoopNodes

```cpp
inline bool contractLoopNodes(
    const LoopNodeType *const Ni,
    const LoopNodeType *const Nj
)
```


### function contractLoopNodes

```cpp
inline bool contractLoopNodes(
    const SharedLoopNodePtrType & Ni,
    const SharedLoopNodePtrType & Nj
)
```


### function contractNetworkNodes

```cpp
inline bool contractNetworkNodes(
    const SharedNetworkNodePtrType & Ni,
    const SharedNetworkNodePtrType & Nj
)
```


### function printLoops

```cpp
inline void printLoops() const
```


### function printLoopNodes

```cpp
inline void printLoopNodes() const
```


### function printNetworkNodes

```cpp
inline void printNetworkNodes() const
```


## Public Attributes Documentation

### variable verboseLevel

```cpp
static int verboseLevel =0;
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000