---
title: model::NetworkBase

---

# model::NetworkBase



 [More...](#detailed-description)


`#include <NetworkBase.h>`

Inherited by [model::Loop< DislocationLoop< _dim > >](Classes/classmodel_1_1_loop.md), [model::LoopNode< DislocationLoopNode< dim > >](Classes/classmodel_1_1_loop_node.md), [model::NetworkLink< DislocationSegment< dim > >](Classes/classmodel_1_1_network_link.md), [model::NetworkNode< DislocationNode< dim > >](Classes/classmodel_1_1_network_node.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef _KeyType | **[KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype)**  |

## Public Functions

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

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [KeyType](Classes/classmodel_1_1_network_base.md#typedef-keytype) | **[key](Classes/classmodel_1_1_network_base.md#variable-key)**  |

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

Updated on 2026-07-21 at 18:47:52 +0000