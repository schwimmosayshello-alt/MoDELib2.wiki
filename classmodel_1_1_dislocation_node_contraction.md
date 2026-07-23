---
title: model::DislocationNodeContraction

---

# model::DislocationNodeContraction



 [More...](#detailed-description)


`#include <DislocationNodeContraction.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationNodeContraction](Classes/classmodel_1_1_dislocation_node_contraction.md#function-dislocationnodecontraction)**([DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| bool | **[contract](Classes/classmodel_1_1_dislocation_node_contraction.md#function-contract)**(std::shared_ptr< NetworkNodeType > nA, std::shared_ptr< NetworkNodeType > nB) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[verboseNodeContraction](Classes/classmodel_1_1_dislocation_node_contraction.md#variable-verbosenodecontraction)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::DislocationNodeContraction;
```

## Public Functions Documentation

### function DislocationNodeContraction

```cpp
DislocationNodeContraction(
    DislocationNetworkType & DN_in
)
```


### function contract

```cpp
bool contract(
    std::shared_ptr< NetworkNodeType > nA,
    std::shared_ptr< NetworkNodeType > nB
)
```


## Public Attributes Documentation

### variable verboseNodeContraction

```cpp
const int verboseNodeContraction;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000