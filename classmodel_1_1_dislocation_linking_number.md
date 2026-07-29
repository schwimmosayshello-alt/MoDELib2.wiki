---

![Diagram](images/classmodel_1_1_dislocation_linking_number__coll__graph.jpg)
title: model::DislocationLinkingNumber

---

# model::DislocationLinkingNumber



 [More...](#detailed-description)


`#include <DislocationLinkingNumber.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationLinkingNumber](classmodel_1_1_dislocation_linking_number#function-dislocationlinkingnumber)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |

## Friends

|                | Name           |
| -------------- | -------------- |
| T & | **[operator<<](classmodel_1_1_dislocation_linking_number#friend-operator<<)**(T & os, const [DislocationLinkingNumber](classmodel_1_1_dislocation_linking_number)< [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) > & ln)  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::DislocationLinkingNumber;
```


Class template that implements the calculation of pair-wise linking numbers between dislocation loops. Implementation from ref [1].

[1] Klenin, K., & Langowski, J. (2000). Computation of writhe in modeling of supercoiled DNA. Biopolymers, 54(5), 307-317. 

## Public Functions Documentation

### function DislocationLinkingNumber

```cpp
inline DislocationLinkingNumber(
    const DislocationNetworkType & DN_in
)
```


## Friends

### friend operator<<

```cpp
friend T & operator<<(
    T & os,

    const DislocationLinkingNumber< DislocationNetworkType > & ln
);
```


-------------------------------

Updated on 2026-07-29 at 15:38:55 +0000
