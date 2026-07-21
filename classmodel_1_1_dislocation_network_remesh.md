---
title: model::DislocationNetworkRemesh
summary: Class template that handles the nodal remesh of the DislocationNetwork. 

---

# model::DislocationNetworkRemesh



Class template that handles the nodal remesh of the [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md).  [More...](#detailed-description)


`#include <DislocationNetworkRemesh.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationNetworkRemesh](Classes/classmodel_1_1_dislocation_network_remesh.md#function-dislocationnetworkremesh)**([DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| void | **[remesh](Classes/classmodel_1_1_dislocation_network_remesh.md#function-remesh)**(const long int & runID) |
| void | **[remeshByRemoval](Classes/classmodel_1_1_dislocation_network_remesh.md#function-remeshbyremoval)**() |
| void | **[remeshByExpansion](Classes/classmodel_1_1_dislocation_network_remesh.md#function-remeshbyexpansion)**() |
| void | **[contractBoundaryNodes](Classes/classmodel_1_1_dislocation_network_remesh.md#function-contractboundarynodes)**() |
| void | **[contract0chordSegments](Classes/classmodel_1_1_dislocation_network_remesh.md#function-contract0chordsegments)**() |
| void | **[remove0AreaLoopAcrossBnd](Classes/classmodel_1_1_dislocation_network_remesh.md#function-remove0arealoopacrossbnd)**() |
| void | **[removeCollapsedLoops](Classes/classmodel_1_1_dislocation_network_remesh.md#function-removecollapsedloops)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[Lmax](Classes/classmodel_1_1_dislocation_network_remesh.md#variable-lmax)**  |
| const double | **[Lmin](Classes/classmodel_1_1_dislocation_network_remesh.md#variable-lmin)**  |
| const double | **[absoluteAreaThreshold](Classes/classmodel_1_1_dislocation_network_remesh.md#variable-absoluteareathreshold)**  |
| const double | **[relativeAreaThreshold](Classes/classmodel_1_1_dislocation_network_remesh.md#variable-relativeareathreshold)**  |
| const short unsigned int | **[remeshFrequency](Classes/classmodel_1_1_dislocation_network_remesh.md#variable-remeshfrequency)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::DislocationNetworkRemesh;
```

Class template that handles the nodal remesh of the [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md). 
## Public Functions Documentation

### function DislocationNetworkRemesh

```cpp
DislocationNetworkRemesh(
    DislocationNetworkType & DN_in
)
```


### function remesh

```cpp
void remesh(
    const long int & runID
)
```


Performs remeshByContraction and then remeshByExpansion. This order guarantees that 2-vertex NetworkComponents are expanded.


### function remeshByRemoval

```cpp
void remeshByRemoval()
```


### function remeshByExpansion

```cpp
void remeshByExpansion()
```


### function contractBoundaryNodes

```cpp
void contractBoundaryNodes()
```


### function contract0chordSegments

```cpp
void contract0chordSegments()
```


### function remove0AreaLoopAcrossBnd

```cpp
void remove0AreaLoopAcrossBnd()
```


### function removeCollapsedLoops

```cpp
void removeCollapsedLoops()
```


## Public Attributes Documentation

### variable Lmax

```cpp
const double Lmax;
```


### variable Lmin

```cpp
const double Lmin;
```


### variable absoluteAreaThreshold

```cpp
const double absoluteAreaThreshold;
```


### variable relativeAreaThreshold

```cpp
const double relativeAreaThreshold;
```


### variable remeshFrequency

```cpp
const short unsigned int remeshFrequency;
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000