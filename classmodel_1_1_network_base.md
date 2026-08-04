---

![Diagram](images/classmodel_1_1_network_base__inherit__graph.jpg)
title: model::NetworkBase

---

# model::NetworkBase



 [More...](#detailed-description)


`#include <NetworkBase.h>`

Inherited by [model::Loop< DislocationLoop< _dim > >](classmodel_1_1_loop), [model::LoopNode< DislocationLoopNode< dim > >](classmodel_1_1_loop_node), [model::NetworkLink< DislocationSegment< dim > >](classmodel_1_1_network_link), [model::NetworkNode< DislocationNode< dim > >](classmodel_1_1_network_node)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _KeyType | **[KeyType](classmodel_1_1_network_base#typedef-keytype)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [KeyType](classmodel_1_1_network_base#typedef-keytype) | **[key](classmodel_1_1_network_base#variable-key)**  |

## Detailed Description

```cpp
template <typename Derived ,
typename _KeyType >
class model::NetworkBase;
```

## Public Types Documentation

### typedef KeyType

```cpp
typedef _KeyType model::NetworkBase< Derived, _KeyType >::KeyType;
```


## Public Functions Documentation

### function NetworkBase

```cpp
NetworkBase(
    const NetworkBase< LoopNetworkType, KeyType > & 
) =delete
```


### function operator=

```cpp
NetworkBase & operator=(
    const NetworkBase< LoopNetworkType, KeyType > & other
) =delete
```


### function NetworkBase

```cpp
inline NetworkBase(
    LoopNetworkType *const metwork_in,
    WeakPtrContainerType *const wpc,
    const KeyType & key_in
)
```


### function ~NetworkBase

```cpp
inline ~NetworkBase()
```


### function network

```cpp
inline const LoopNetworkType & network() const
```


### function network

```cpp
inline LoopNetworkType & network()
```


### function p_network

```cpp
inline LoopNetworkType * p_network() const
```


### function networkID

```cpp
inline size_t networkID() const
```


## Public Attributes Documentation

### variable key

```cpp
const KeyType key;
```


-------------------------------

Updated on 2026-08-04 at 19:58:18 +0000
