---
title: model::NetworkNode

---

# model::NetworkNode



 [More...](#detailed-description)


`#include <NetworkNode.h>`

Inherits from [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::NetworkBase< Derived, size_t >](Classes/classmodel_1_1_network_base.md), std::set< TypeTraits< Derived >::LoopNodeType * >, std::map< size_t, std::tuple< Derived *const, TypeTraits< Derived >::NetworkLinkType *const > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Derived | **[NetworkNodeType](Classes/classmodel_1_1_network_node.md#typedef-networknodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopType](Classes/classmodel_1_1_network_node.md#typedef-looptype) | **[LoopType](Classes/classmodel_1_1_network_node.md#typedef-looptype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopLinkType](Classes/classmodel_1_1_network_node.md#typedef-looplinktype) | **[LoopLinkType](Classes/classmodel_1_1_network_node.md#typedef-looplinktype)**  |
| typedef std::set< [LoopLinkType](Classes/classmodel_1_1_network_node.md#typedef-looplinktype) * > | **[LoopLinkContainerType](Classes/classmodel_1_1_network_node.md#typedef-looplinkcontainertype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[NetworkLinkType](Classes/classmodel_1_1_network_node.md#typedef-networklinktype) | **[NetworkLinkType](Classes/classmodel_1_1_network_node.md#typedef-networklinktype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNetworkType](Classes/classmodel_1_1_network_node.md#typedef-loopnetworktype) | **[LoopNetworkType](Classes/classmodel_1_1_network_node.md#typedef-loopnetworktype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNodeType](Classes/classmodel_1_1_network_node.md#typedef-loopnodetype) | **[LoopNodeType](Classes/classmodel_1_1_network_node.md#typedef-loopnodetype)**  |
| typedef std::set< [LoopNodeType](Classes/classmodel_1_1_network_node.md#typedef-loopnodetype) * > | **[LoopNodeContainerType](Classes/classmodel_1_1_network_node.md#typedef-loopnodecontainertype)**  |
| typedef [NetworkBase](Classes/classmodel_1_1_network_base.md)< Derived, size_t > | **[NetworkBaseType](Classes/classmodel_1_1_network_node.md#typedef-networkbasetype)**  |
| typedef std::tuple< Derived *const,[NetworkLinkType](Classes/classmodel_1_1_network_node.md#typedef-networklinktype) *const  > | **[NeighborType](Classes/classmodel_1_1_network_node.md#typedef-neighbortype)**  |
| typedef std::map< size_t, [NeighborType](Classes/classmodel_1_1_network_node.md#typedef-neighbortype) > | **[NeighborContainerType](Classes/classmodel_1_1_network_node.md#typedef-neighborcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkNode](Classes/classmodel_1_1_network_node.md#function-networknode)**([LoopNetworkType](Classes/classmodel_1_1_network_node.md#typedef-loopnetworktype) *const loopNetwork_in) |
| | **[~NetworkNode](Classes/classmodel_1_1_network_node.md#function-~networknode)**() |
| [LoopLinkContainerType](Classes/classmodel_1_1_network_node.md#typedef-looplinkcontainertype) | **[outLoopLinks](Classes/classmodel_1_1_network_node.md#function-outlooplinks)**() const |
| [LoopLinkContainerType](Classes/classmodel_1_1_network_node.md#typedef-looplinkcontainertype) | **[inLoopLinks](Classes/classmodel_1_1_network_node.md#function-inlooplinks)**() const |
| std::set< size_t > | **[loopIDs](Classes/classmodel_1_1_network_node.md#function-loopids)**() const |
| std::set< [LoopType](Classes/classmodel_1_1_network_node.md#typedef-looptype) * > | **[loops](Classes/classmodel_1_1_network_node.md#function-loops)**() const |
| const [LoopNodeContainerType](Classes/classmodel_1_1_network_node.md#typedef-loopnodecontainertype) & | **[loopNodes](Classes/classmodel_1_1_network_node.md#function-loopnodes)**() const |
| [LoopNodeContainerType](Classes/classmodel_1_1_network_node.md#typedef-loopnodecontainertype) & | **[loopNodes](Classes/classmodel_1_1_network_node.md#function-loopnodes)**() |
| void | **[addLoopNode](Classes/classmodel_1_1_network_node.md#function-addloopnode)**([LoopNodeType](Classes/classmodel_1_1_network_node.md#typedef-loopnodetype) *const pN) |
| void | **[removeLoopNode](Classes/classmodel_1_1_network_node.md#function-removeloopnode)**([LoopNodeType](Classes/classmodel_1_1_network_node.md#typedef-loopnodetype) *const pN) |
| bool | **[isContractableTo](Classes/classmodel_1_1_network_node.md#function-iscontractableto)**(const std::shared_ptr< Derived > & ) const |
| size_t | **[gID](Classes/classmodel_1_1_network_node.md#function-gid)**() const |
| const [NeighborContainerType](Classes/classmodel_1_1_network_node.md#typedef-neighborcontainertype) & | **[neighbors](Classes/classmodel_1_1_network_node.md#function-neighbors)**() const |
| [NeighborContainerType](Classes/classmodel_1_1_network_node.md#typedef-neighborcontainertype) & | **[neighbors](Classes/classmodel_1_1_network_node.md#function-neighbors)**() |
| void | **[addToNeighborhood](Classes/classmodel_1_1_network_node.md#function-addtoneighborhood)**([NetworkLinkType](Classes/classmodel_1_1_network_node.md#typedef-networklinktype) *const pL) |
| void | **[removeFromNeighborhood](Classes/classmodel_1_1_network_node.md#function-removefromneighborhood)**([NetworkLinkType](Classes/classmodel_1_1_network_node.md#typedef-networklinktype) *const pL) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_network_node.md#function-tag)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[verboseLevel](Classes/classmodel_1_1_network_node.md#variable-verboselevel)**  |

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

Updated on 2026-07-19 at 19:11:58 +0000