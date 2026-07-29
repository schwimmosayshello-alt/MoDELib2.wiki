---

![Diagram](images/classmodel_1_1_network_node__inherit__graph.jpg)
title: model::NetworkNode

---

# model::NetworkNode



 [More...](#detailed-description)


`#include <NetworkNode.h>`

Inherits from [model::StaticID< Derived >](classmodel_1_1_static_i_d), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::NetworkBase< Derived, size_t >](classmodel_1_1_network_base), std::set< TypeTraits< Derived >::LoopNodeType * >, std::map< size_t, std::tuple< Derived *const, TypeTraits< Derived >::NetworkLinkType *const > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Derived | **[NetworkNodeType](classmodel_1_1_network_node#typedef-networknodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopType](classmodel_1_1_network_node#typedef-looptype) | **[LoopType](classmodel_1_1_network_node#typedef-looptype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopLinkType](classmodel_1_1_network_node#typedef-looplinktype) | **[LoopLinkType](classmodel_1_1_network_node#typedef-looplinktype)**  |
| typedef std::set< [LoopLinkType](classmodel_1_1_network_node#typedef-looplinktype) * > | **[LoopLinkContainerType](classmodel_1_1_network_node#typedef-looplinkcontainertype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[NetworkLinkType](classmodel_1_1_network_node#typedef-networklinktype) | **[NetworkLinkType](classmodel_1_1_network_node#typedef-networklinktype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNetworkType](classmodel_1_1_network_node#typedef-loopnetworktype) | **[LoopNetworkType](classmodel_1_1_network_node#typedef-loopnetworktype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNodeType](classmodel_1_1_network_node#typedef-loopnodetype) | **[LoopNodeType](classmodel_1_1_network_node#typedef-loopnodetype)**  |
| typedef std::set< [LoopNodeType](classmodel_1_1_network_node#typedef-loopnodetype) * > | **[LoopNodeContainerType](classmodel_1_1_network_node#typedef-loopnodecontainertype)**  |
| typedef [NetworkBase](classmodel_1_1_network_base)< Derived, size_t > | **[NetworkBaseType](classmodel_1_1_network_node#typedef-networkbasetype)**  |
| typedef std::tuple< Derived *const,[NetworkLinkType](classmodel_1_1_network_node#typedef-networklinktype) *const  > | **[NeighborType](classmodel_1_1_network_node#typedef-neighbortype)**  |
| typedef std::map< size_t, [NeighborType](classmodel_1_1_network_node#typedef-neighbortype) > | **[NeighborContainerType](classmodel_1_1_network_node#typedef-neighborcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkNode](classmodel_1_1_network_node#function-networknode)**([LoopNetworkType](classmodel_1_1_network_node#typedef-loopnetworktype) *const loopNetwork_in) |
| | **[~NetworkNode](classmodel_1_1_network_node#function-~networknode)**() |
| [LoopLinkContainerType](classmodel_1_1_network_node#typedef-looplinkcontainertype) | **[outLoopLinks](classmodel_1_1_network_node#function-outlooplinks)**() const |
| [LoopLinkContainerType](classmodel_1_1_network_node#typedef-looplinkcontainertype) | **[inLoopLinks](classmodel_1_1_network_node#function-inlooplinks)**() const |
| std::set< size_t > | **[loopIDs](classmodel_1_1_network_node#function-loopids)**() const |
| std::set< [LoopType](classmodel_1_1_network_node#typedef-looptype) * > | **[loops](classmodel_1_1_network_node#function-loops)**() const |
| const [LoopNodeContainerType](classmodel_1_1_network_node#typedef-loopnodecontainertype) & | **[loopNodes](classmodel_1_1_network_node#function-loopnodes)**() const |
| [LoopNodeContainerType](classmodel_1_1_network_node#typedef-loopnodecontainertype) & | **[loopNodes](classmodel_1_1_network_node#function-loopnodes)**() |
| void | **[addLoopNode](classmodel_1_1_network_node#function-addloopnode)**([LoopNodeType](classmodel_1_1_network_node#typedef-loopnodetype) *const pN) |
| void | **[removeLoopNode](classmodel_1_1_network_node#function-removeloopnode)**([LoopNodeType](classmodel_1_1_network_node#typedef-loopnodetype) *const pN) |
| bool | **[isContractableTo](classmodel_1_1_network_node#function-iscontractableto)**(const std::shared_ptr< Derived > & ) const |
| size_t | **[gID](classmodel_1_1_network_node#function-gid)**() const |
| const [NeighborContainerType](classmodel_1_1_network_node#typedef-neighborcontainertype) & | **[neighbors](classmodel_1_1_network_node#function-neighbors)**() const |
| [NeighborContainerType](classmodel_1_1_network_node#typedef-neighborcontainertype) & | **[neighbors](classmodel_1_1_network_node#function-neighbors)**() |
| void | **[addToNeighborhood](classmodel_1_1_network_node#function-addtoneighborhood)**([NetworkLinkType](classmodel_1_1_network_node#typedef-networklinktype) *const pL) |
| void | **[removeFromNeighborhood](classmodel_1_1_network_node#function-removefromneighborhood)**([NetworkLinkType](classmodel_1_1_network_node#typedef-networklinktype) *const pL) |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_network_node#function-tag)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](classmodel_1_1_network_node#variable-verboselevel)**  |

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
class model::NetworkNode;
```

## Public Types Documentation

### typedef NetworkNodeType

```cpp
typedef Derived model::NetworkNode< Derived >::NetworkNodeType;
```


### typedef LoopType

```cpp
typedef TypeTraits<Derived>::LoopType model::NetworkNode< Derived >::LoopType;
```


### typedef LoopLinkType

```cpp
typedef TypeTraits<Derived>::LoopLinkType model::NetworkNode< Derived >::LoopLinkType;
```


### typedef LoopLinkContainerType

```cpp
typedef std::set<LoopLinkType*> model::NetworkNode< Derived >::LoopLinkContainerType;
```


### typedef NetworkLinkType

```cpp
typedef TypeTraits<Derived>::NetworkLinkType model::NetworkNode< Derived >::NetworkLinkType;
```


### typedef LoopNetworkType

```cpp
typedef TypeTraits<Derived>::LoopNetworkType model::NetworkNode< Derived >::LoopNetworkType;
```


### typedef LoopNodeType

```cpp
typedef TypeTraits<Derived>::LoopNodeType model::NetworkNode< Derived >::LoopNodeType;
```


### typedef LoopNodeContainerType

```cpp
typedef std::set<LoopNodeType*> model::NetworkNode< Derived >::LoopNodeContainerType;
```


### typedef NetworkBaseType

```cpp
typedef NetworkBase<Derived,size_t> model::NetworkNode< Derived >::NetworkBaseType;
```


### typedef NeighborType

```cpp
typedef std::tuple<Derived* const ,NetworkLinkType* const> model::NetworkNode< Derived >::NeighborType;
```


### typedef NeighborContainerType

```cpp
typedef std::map<size_t,NeighborType> model::NetworkNode< Derived >::NeighborContainerType;
```


## Public Functions Documentation

### function NetworkNode

```cpp
inline NetworkNode(
    LoopNetworkType *const loopNetwork_in
)
```


### function ~NetworkNode

```cpp
inline ~NetworkNode()
```


### function outLoopLinks

```cpp
inline LoopLinkContainerType outLoopLinks() const
```


### function inLoopLinks

```cpp
inline LoopLinkContainerType inLoopLinks() const
```


### function loopIDs

```cpp
inline std::set< size_t > loopIDs() const
```


### function loops

```cpp
inline std::set< LoopType * > loops() const
```


### function loopNodes

```cpp
inline const LoopNodeContainerType & loopNodes() const
```


### function loopNodes

```cpp
inline LoopNodeContainerType & loopNodes()
```


### function addLoopNode

```cpp
inline void addLoopNode(
    LoopNodeType *const pN
)
```


### function removeLoopNode

```cpp
inline void removeLoopNode(
    LoopNodeType *const pN
)
```


### function isContractableTo

```cpp
inline bool isContractableTo(
    const std::shared_ptr< Derived > & 
) const
```


### function gID

```cpp
inline size_t gID() const
```


The NetworkComponent::snID() of the component containing this.


### function neighbors

```cpp
inline const NeighborContainerType & neighbors() const
```


### function neighbors

```cpp
inline NeighborContainerType & neighbors()
```


### function addToNeighborhood

```cpp
inline void addToNeighborhood(
    NetworkLinkType *const pL
)
```


pLa pointer to a LinkType edge


### function removeFromNeighborhood

```cpp
inline void removeFromNeighborhood(
    NetworkLinkType *const pL
)
```


### function tag

```cpp
inline std::string tag() const
```


the string "i" where i is this->sID


## Public Attributes Documentation

### variable verboseLevel

```cpp
static int verboseLevel =0;
```


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
