---
title: model::NetworkLink

---

# model::NetworkLink



 [More...](#detailed-description)


`#include <NetworkLink.h>`

Inherits from [model::StaticID< Derived >](Classes/classmodel_1_1_static_i_d.md), [model::CRTP< Derived >](Classes/classmodel_1_1_c_r_t_p.md), [model::NetworkBase< Derived, std::pair< size_t, size_t > >](Classes/classmodel_1_1_network_base.md), std::set< TypeTraits< Derived >::LoopLinkType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNodeType](Classes/classmodel_1_1_network_link.md#typedef-loopnodetype) | **[LoopNodeType](Classes/classmodel_1_1_network_link.md#typedef-loopnodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) | **[NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopLinkType](Classes/classmodel_1_1_network_link.md#typedef-looplinktype) | **[LoopLinkType](Classes/classmodel_1_1_network_link.md#typedef-looplinktype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopType](Classes/classmodel_1_1_network_link.md#typedef-looptype) | **[LoopType](Classes/classmodel_1_1_network_link.md#typedef-looptype)**  |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< Derived >::[LoopNetworkType](Classes/classmodel_1_1_network_link.md#typedef-loopnetworktype) | **[LoopNetworkType](Classes/classmodel_1_1_network_link.md#typedef-loopnetworktype)**  |
| typedef [NetworkBase](Classes/classmodel_1_1_network_base.md)< Derived, std::pair< size_t, size_t > > | **[NetworkBaseType](Classes/classmodel_1_1_network_link.md#typedef-networkbasetype)**  |
| typedef std::set< [LoopLinkType](Classes/classmodel_1_1_network_link.md#typedef-looplinktype) * > | **[LoopLinkContainerType](Classes/classmodel_1_1_network_link.md#typedef-looplinkcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkLink](Classes/classmodel_1_1_network_link.md#function-networklink)**([LoopNetworkType](Classes/classmodel_1_1_network_link.md#typedef-loopnetworktype) *const loopNetwork, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > & nI, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > & nJ) |
| | **[~NetworkLink](Classes/classmodel_1_1_network_link.md#function-~networklink)**() |
| std::set< [LoopType](Classes/classmodel_1_1_network_link.md#typedef-looptype) * > | **[loops](Classes/classmodel_1_1_network_link.md#function-loops)**() const |
| std::set< size_t > | **[loopIDs](Classes/classmodel_1_1_network_link.md#function-loopids)**() const |
| [LoopLinkContainerType](Classes/classmodel_1_1_network_link.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_network_link.md#function-looplinks)**() |
| const [LoopLinkContainerType](Classes/classmodel_1_1_network_link.md#typedef-looplinkcontainertype) & | **[loopLinks](Classes/classmodel_1_1_network_link.md#function-looplinks)**() const |
| void | **[addLoopLink](Classes/classmodel_1_1_network_link.md#function-addlooplink)**([LoopLinkType](Classes/classmodel_1_1_network_link.md#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](Classes/classmodel_1_1_network_link.md#function-removelooplink)**([LoopLinkType](Classes/classmodel_1_1_network_link.md#typedef-looplinktype) *const pL) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/classmodel_1_1_network_link.md#function-tag)**() const |
| [NetworkBaseType::KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[getKey](Classes/classmodel_1_1_network_link.md#function-getkey)**(const [LoopLinkType](Classes/classmodel_1_1_network_link.md#typedef-looplinktype) *const pL) |
| [NetworkBaseType::KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[getKey](Classes/classmodel_1_1_network_link.md#function-getkey)**(const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > & Ni, const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > & Nj) |
| [NetworkBaseType::KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[getKey](Classes/classmodel_1_1_network_link.md#function-getkey)**(const size_t & i, const size_t & j) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > | **[source](Classes/classmodel_1_1_network_link.md#variable-source)**  |
| const std::shared_ptr< [NetworkNodeType](Classes/classmodel_1_1_network_link.md#typedef-networknodetype) > | **[sink](Classes/classmodel_1_1_network_link.md#variable-sink)**  |
| int | **[verboseLevel](Classes/classmodel_1_1_network_link.md#variable-verboselevel)**  |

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

**Public Types inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](Classes/classmodel_1_1_network_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef _KeyType | **[KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype)**  |

**Public Functions inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](Classes/classmodel_1_1_network_base.md)**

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

**Public Attributes inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](Classes/classmodel_1_1_network_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[key](Classes/classmodel_1_1_network_base.md#variable-key)**  |


## Detailed Description

```cpp
template <typename Derived >
class model::NetworkLink;
```

## Public Types Documentation

### typedef LoopNodeType

```cpp
typedef TypeTraits<Derived>::LoopNodeType model::NetworkLink< Derived >::LoopNodeType;
```


### typedef NetworkNodeType

```cpp
typedef TypeTraits<Derived>::NetworkNodeType model::NetworkLink< Derived >::NetworkNodeType;
```


### typedef LoopLinkType

```cpp
typedef TypeTraits<Derived>::LoopLinkType model::NetworkLink< Derived >::LoopLinkType;
```


### typedef LoopType

```cpp
typedef TypeTraits<Derived>::LoopType model::NetworkLink< Derived >::LoopType;
```


### typedef LoopNetworkType

```cpp
typedef TypeTraits<Derived>::LoopNetworkType model::NetworkLink< Derived >::LoopNetworkType;
```


### typedef NetworkBaseType

```cpp
typedef NetworkBase<Derived,std::pair<size_t,size_t> > model::NetworkLink< Derived >::NetworkBaseType;
```


### typedef LoopLinkContainerType

```cpp
typedef std::set<LoopLinkType*> model::NetworkLink< Derived >::LoopLinkContainerType;
```


## Public Functions Documentation

### function NetworkLink

```cpp
inline NetworkLink(
    LoopNetworkType *const loopNetwork,
    const std::shared_ptr< NetworkNodeType > & nI,
    const std::shared_ptr< NetworkNodeType > & nJ
)
```


### function ~NetworkLink

```cpp
inline ~NetworkLink()
```


### function loops

```cpp
inline std::set< LoopType * > loops() const
```


### function loopIDs

```cpp
inline std::set< size_t > loopIDs() const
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


### function tag

```cpp
inline std::string tag() const
```


### function getKey

```cpp
static inline NetworkBaseType::KeyType getKey(
    const LoopLinkType *const pL
)
```


### function getKey

```cpp
static inline NetworkBaseType::KeyType getKey(
    const std::shared_ptr< NetworkNodeType > & Ni,
    const std::shared_ptr< NetworkNodeType > & Nj
)
```


### function getKey

```cpp
static inline NetworkBaseType::KeyType getKey(
    const size_t & i,
    const size_t & j
)
```


## Public Attributes Documentation

### variable source

```cpp
const std::shared_ptr< NetworkNodeType > source;
```


### variable sink

```cpp
const std::shared_ptr< NetworkNodeType > sink;
```


### variable verboseLevel

```cpp
static int verboseLevel =0;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000