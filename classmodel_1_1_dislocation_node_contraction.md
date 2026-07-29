---

![Diagram](images/classmodel_1_1_dislocation_node_contraction__coll__graph.jpg)
title: model::DislocationNodeContraction

---

# model::DislocationNodeContraction



 [More...](#detailed-description)


`#include <DislocationNodeContraction.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationNodeContraction](classmodel_1_1_dislocation_node_contraction#function-dislocationnodecontraction)**([DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| bool | **[contract](classmodel_1_1_dislocation_node_contraction#function-contract)**(std::shared_ptr< NetworkNodeType > nA, std::shared_ptr< NetworkNodeType > nB) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[verboseNodeContraction](classmodel_1_1_dislocation_node_contraction#variable-verbosenodecontraction)**  |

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

Updated on 2026-07-29 at 15:48:48 +0000
