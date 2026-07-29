---

![Diagram](images/classmodel_1_1_loop_network__inherit__graph.jpg)
title: model::LoopNetwork

---

# model::LoopNetwork



 [More...](#detailed-description)


`#include <LoopNetwork.h>`

Inherits from [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](structmodel_1_1_weak_ptr_factory), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopNodeType >](structmodel_1_1_weak_ptr_factory), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkNodeType >](structmodel_1_1_weak_ptr_factory), [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkLinkType >](structmodel_1_1_weak_ptr_factory), std::map< TypeTraits< Derived >::LoopLinkType::KeyType, TypeTraits< Derived >::LoopLinkType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) | **[LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[NetworkNodeType](classmodel_1_1_loop_network#typedef-networknodetype) | **[NetworkNodeType](classmodel_1_1_loop_network#typedef-networknodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopLinkType](classmodel_1_1_loop_network#typedef-looplinktype) | **[LoopLinkType](classmodel_1_1_loop_network#typedef-looplinktype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[NetworkLinkType](classmodel_1_1_loop_network#typedef-networklinktype) | **[NetworkLinkType](classmodel_1_1_loop_network#typedef-networklinktype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopType](classmodel_1_1_loop_network#typedef-looptype) | **[LoopType](classmodel_1_1_loop_network#typedef-looptype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[FlowType](classmodel_1_1_loop_network#typedef-flowtype) | **[FlowType](classmodel_1_1_loop_network#typedef-flowtype)**  |
| typedef [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)< Derived, [LoopType](classmodel_1_1_loop_network#typedef-looptype) > | **[LoopContainerType](classmodel_1_1_loop_network#typedef-loopcontainertype)**  |
| typedef std::map< typename LoopLinkType::KeyType, [LoopLinkType](classmodel_1_1_loop_network#typedef-looplinktype) > | **[LoopLinkContainerType](classmodel_1_1_loop_network#typedef-looplinkcontainertype)**  |
| typedef [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)< Derived, [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) > | **[LoopNodeContainerType](classmodel_1_1_loop_network#typedef-loopnodecontainertype)**  |
| typedef [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)< Derived, [NetworkNodeType](classmodel_1_1_loop_network#typedef-networknodetype) > | **[NetworkNodeContainerType](classmodel_1_1_loop_network#typedef-networknodecontainertype)**  |
| typedef [WeakPtrFactory](structmodel_1_1_weak_ptr_factory)< Derived, [NetworkLinkType](classmodel_1_1_loop_network#typedef-networklinktype) > | **[NetworkLinkContainerType](classmodel_1_1_loop_network#typedef-networklinkcontainertype)**  |
| typedef [LoopNodeContainerType::SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype)**  |
| typedef [NetworkNodeContainerType::SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [LoopContainerType](classmodel_1_1_loop_network#typedef-loopcontainertype) & | **[loops](classmodel_1_1_loop_network#function-loops)**() const |
| [LoopContainerType](classmodel_1_1_loop_network#typedef-loopcontainertype) & | **[loops](classmodel_1_1_loop_network#function-loops)**() |
| const [LoopNodeContainerType](classmodel_1_1_loop_network#typedef-loopnodecontainertype) & | **[loopNodes](classmodel_1_1_loop_network#function-loopnodes)**() const |
| [LoopNodeContainerType](classmodel_1_1_loop_network#typedef-loopnodecontainertype) & | **[loopNodes](classmodel_1_1_loop_network#function-loopnodes)**() |
| const [NetworkNodeContainerType](classmodel_1_1_loop_network#typedef-networknodecontainertype) & | **[networkNodes](classmodel_1_1_loop_network#function-networknodes)**() const |
| [NetworkNodeContainerType](classmodel_1_1_loop_network#typedef-networknodecontainertype) & | **[networkNodes](classmodel_1_1_loop_network#function-networknodes)**() |
| [LoopLinkContainerType](classmodel_1_1_loop_network#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_loop_network#function-looplinks)**() |
| const [LoopLinkContainerType](classmodel_1_1_loop_network#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_loop_network#function-looplinks)**() const |
| [NetworkLinkContainerType](classmodel_1_1_loop_network#typedef-networklinkcontainertype) & | **[networkLinks](classmodel_1_1_loop_network#function-networklinks)**() |
| const [NetworkLinkContainerType](classmodel_1_1_loop_network#typedef-networklinkcontainertype) & | **[networkLinks](classmodel_1_1_loop_network#function-networklinks)**() const |
| void | **[insertLoop](classmodel_1_1_loop_network#function-insertloop)**(const std::shared_ptr< [LoopType](classmodel_1_1_loop_network#typedef-looptype) > & loop, const [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) >> nodes) |
| void | **[insertLoop](classmodel_1_1_loop_network#function-insertloop)**(const std::shared_ptr< [LoopType](classmodel_1_1_loop_network#typedef-looptype) > & loop, const std::deque< std::shared_ptr< [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) >> nodes) |
| void | **[deleteLoop](classmodel_1_1_loop_network#function-deleteloop)**(const size_t & loopID) |
| [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) | **[expandNetworkLink](classmodel_1_1_loop_network#function-expandnetworklink)**(const std::shared_ptr< [NetworkLinkType](classmodel_1_1_loop_network#typedef-networklinktype) > & Lij, const [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) & networkNode) |
| [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) | **[expandLoopLink](classmodel_1_1_loop_network#function-expandlooplink)**(const [LoopLinkType](classmodel_1_1_loop_network#typedef-looplinktype) & Lij, const [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) & loopNode) |
| void | **[removeNetworkNode](classmodel_1_1_loop_network#function-removenetworknode)**(const size_t & nodeID) |
| void | **[removeNetworkNode](classmodel_1_1_loop_network#function-removenetworknode)**(const [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) & node) |
| void | **[removeLoopNode](classmodel_1_1_loop_network#function-removeloopnode)**(const size_t & nodeID) |
| void | **[removeLoopNode](classmodel_1_1_loop_network#function-removeloopnode)**(const [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) & node) |
| bool | **[contractLoopNodes](classmodel_1_1_loop_network#function-contractloopnodes)**(const [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) *const Ni, const [LoopNodeType](classmodel_1_1_loop_network#typedef-loopnodetype) *const Nj) |
| bool | **[contractLoopNodes](classmodel_1_1_loop_network#function-contractloopnodes)**(const [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) & Ni, const [SharedLoopNodePtrType](classmodel_1_1_loop_network#typedef-sharedloopnodeptrtype) & Nj) |
| bool | **[contractNetworkNodes](classmodel_1_1_loop_network#function-contractnetworknodes)**(const [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) & Ni, const [SharedNetworkNodePtrType](classmodel_1_1_loop_network#typedef-sharednetworknodeptrtype) & Nj) |
| void | **[printLoops](classmodel_1_1_loop_network#function-printloops)**() const |
| void | **[printLoopNodes](classmodel_1_1_loop_network#function-printloopnodes)**() const |
| void | **[printNetworkNodes](classmodel_1_1_loop_network#function-printnetworknodes)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](classmodel_1_1_loop_network#variable-verboselevel)**  |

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

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[create](structmodel_1_1_weak_ptr_factory#function-create)**(const Args &... args) |
| [SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[get](structmodel_1_1_weak_ptr_factory#function-get)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| const ValueType & | **[getRef](structmodel_1_1_weak_ptr_factory#function-getref)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[clone](structmodel_1_1_weak_ptr_factory#function-clone)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key, const Args &... args) |

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopNodeType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::LoopNodeType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[create](structmodel_1_1_weak_ptr_factory#function-create)**(const Args &... args) |
| [SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[get](structmodel_1_1_weak_ptr_factory#function-get)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| const ValueType & | **[getRef](structmodel_1_1_weak_ptr_factory#function-getref)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[clone](structmodel_1_1_weak_ptr_factory#function-clone)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key, const Args &... args) |

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkNodeType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkNodeType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[create](structmodel_1_1_weak_ptr_factory#function-create)**(const Args &... args) |
| [SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[get](structmodel_1_1_weak_ptr_factory#function-get)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| const ValueType & | **[getRef](structmodel_1_1_weak_ptr_factory#function-getref)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[clone](structmodel_1_1_weak_ptr_factory#function-clone)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key, const Args &... args) |

**Public Types inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkLinkType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| typedef ValueType::KeyType | **[KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype)**  |
| typedef std::weak_ptr< ValueType > | **[WeakPtrType](structmodel_1_1_weak_ptr_factory#typedef-weakptrtype)**  |
| typedef std::shared_ptr< ValueType > | **[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype)**  |

**Public Functions inherited from [model::WeakPtrFactory< Derived, TypeTraits< Derived >::NetworkLinkType >](structmodel_1_1_weak_ptr_factory)**

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[create](structmodel_1_1_weak_ptr_factory#function-create)**(const Args &... args) |
| [SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[get](structmodel_1_1_weak_ptr_factory#function-get)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| const ValueType & | **[getRef](structmodel_1_1_weak_ptr_factory#function-getref)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key) const |
| template <typename... Args\> <br>[SharedPtrType](structmodel_1_1_weak_ptr_factory#typedef-sharedptrtype) | **[clone](structmodel_1_1_weak_ptr_factory#function-clone)**(const [KeyType](structmodel_1_1_weak_ptr_factory#typedef-keytype) & key, const Args &... args) |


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

[loopInput][Loop](classmodel_1_1_loop) constructor arguments


Inserts a [Loop](classmodel_1_1_loop) connecting the sequence of nodes, The loop constructor arguments loopInput are forwarded to the loop constructor.


### function insertLoop

```cpp
inline void insertLoop(
    const std::shared_ptr< LoopType > & loop,
    const std::deque< std::shared_ptr< LoopNodeType >> nodes
)
```


nodesin the loop 

[loopInput][Loop](classmodel_1_1_loop) constructor arguments


Inserts a [Loop](classmodel_1_1_loop) connecting the sequence of nodes, The loop constructor arguments loopInput are forwarded to the loop constructor.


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

Updated on 2026-07-29 at 15:47:13 +0000
