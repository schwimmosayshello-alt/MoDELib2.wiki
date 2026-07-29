---

![Diagram](images/classmodel_1_1_network_link__inherit__graph.jpg)
title: model::NetworkLink

---

# model::NetworkLink



 [More...](#detailed-description)


`#include <NetworkLink.h>`

Inherits from [model::StaticID< Derived >](classmodel_1_1_static_i_d), [model::CRTP< Derived >](classmodel_1_1_c_r_t_p), [model::NetworkBase< Derived, std::pair< size_t, size_t > >](classmodel_1_1_network_base), std::set< TypeTraits< Derived >::LoopLinkType * >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNodeType](classmodel_1_1_network_link#typedef-loopnodetype) | **[LoopNodeType](classmodel_1_1_network_link#typedef-loopnodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) | **[NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopLinkType](classmodel_1_1_network_link#typedef-looplinktype) | **[LoopLinkType](classmodel_1_1_network_link#typedef-looplinktype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopType](classmodel_1_1_network_link#typedef-looptype) | **[LoopType](classmodel_1_1_network_link#typedef-looptype)**  |
| typedef [TypeTraits](structmodel_1_1_type_traits)< Derived >::[LoopNetworkType](classmodel_1_1_network_link#typedef-loopnetworktype) | **[LoopNetworkType](classmodel_1_1_network_link#typedef-loopnetworktype)**  |
| typedef [NetworkBase](classmodel_1_1_network_base)< Derived, std::pair< size_t, size_t > > | **[NetworkBaseType](classmodel_1_1_network_link#typedef-networkbasetype)**  |
| typedef std::set< [LoopLinkType](classmodel_1_1_network_link#typedef-looplinktype) * > | **[LoopLinkContainerType](classmodel_1_1_network_link#typedef-looplinkcontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkLink](classmodel_1_1_network_link#function-networklink)**([LoopNetworkType](classmodel_1_1_network_link#typedef-loopnetworktype) *const loopNetwork, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > & nI, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > & nJ) |
| | **[~NetworkLink](classmodel_1_1_network_link#function-~networklink)**() |
| std::set< [LoopType](classmodel_1_1_network_link#typedef-looptype) * > | **[loops](classmodel_1_1_network_link#function-loops)**() const |
| std::set< size_t > | **[loopIDs](classmodel_1_1_network_link#function-loopids)**() const |
| [LoopLinkContainerType](classmodel_1_1_network_link#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_network_link#function-looplinks)**() |
| const [LoopLinkContainerType](classmodel_1_1_network_link#typedef-looplinkcontainertype) & | **[loopLinks](classmodel_1_1_network_link#function-looplinks)**() const |
| void | **[addLoopLink](classmodel_1_1_network_link#function-addlooplink)**([LoopLinkType](classmodel_1_1_network_link#typedef-looplinktype) *const pL) |
| void | **[removeLoopLink](classmodel_1_1_network_link#function-removelooplink)**([LoopLinkType](classmodel_1_1_network_link#typedef-looplinktype) *const pL) |
| [std::string](triangle_8cpp#variable-string) | **[tag](classmodel_1_1_network_link#function-tag)**() const |
| [NetworkBaseType::KeyType](classmodel_1_1_network_base#typedef-keytype) | **[getKey](classmodel_1_1_network_link#function-getkey)**(const [LoopLinkType](classmodel_1_1_network_link#typedef-looplinktype) *const pL) |
| [NetworkBaseType::KeyType](classmodel_1_1_network_base#typedef-keytype) | **[getKey](classmodel_1_1_network_link#function-getkey)**(const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > & Ni, const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > & Nj) |
| [NetworkBaseType::KeyType](classmodel_1_1_network_base#typedef-keytype) | **[getKey](classmodel_1_1_network_link#function-getkey)**(const size_t & i, const size_t & j) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > | **[source](classmodel_1_1_network_link#variable-source)**  |
| const std::shared_ptr< [NetworkNodeType](classmodel_1_1_network_link#typedef-networknodetype) > | **[sink](classmodel_1_1_network_link#variable-sink)**  |
| int | **[verboseLevel](classmodel_1_1_network_link#variable-verboselevel)**  |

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

**Public Types inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](classmodel_1_1_network_base)**

|                | Name           |
| -------------- | -------------- |
| typedef _KeyType | **[KeyType](classmodel_1_1_network_base#typedef-keytype)**  |

**Public Functions inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](classmodel_1_1_network_base)**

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

**Public Attributes inherited from [model::NetworkBase< Derived, std::pair< size_t, size_t > >](classmodel_1_1_network_base)**

|                | Name           |
| -------------- | -------------- |
| const [KeyType](classmodel_1_1_network_base#typedef-keytype) | **[key](classmodel_1_1_network_base#variable-key)**  |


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

Updated on 2026-07-29 at 15:47:13 +0000
