---

![Diagram](images/classmodel_1_1_dislocation_network_remesh__coll__graph.jpg)
title: model::DislocationNetworkRemesh
summary: Class template that handles the nodal remesh of the DislocationNetwork. 

---

# model::DislocationNetworkRemesh



Class template that handles the nodal remesh of the [DislocationNetwork](classmodel_1_1_dislocation_network).  [More...](#detailed-description)


`#include <DislocationNetworkRemesh.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationNetworkRemesh](classmodel_1_1_dislocation_network_remesh#function-dislocationnetworkremesh)**([DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| void | **[remesh](classmodel_1_1_dislocation_network_remesh#function-remesh)**(const long int & runID) |
| void | **[remeshByRemoval](classmodel_1_1_dislocation_network_remesh#function-remeshbyremoval)**() |
| void | **[remeshByExpansion](classmodel_1_1_dislocation_network_remesh#function-remeshbyexpansion)**() |
| void | **[contractBoundaryNodes](classmodel_1_1_dislocation_network_remesh#function-contractboundarynodes)**() |
| void | **[contract0chordSegments](classmodel_1_1_dislocation_network_remesh#function-contract0chordsegments)**() |
| void | **[remove0AreaLoopAcrossBnd](classmodel_1_1_dislocation_network_remesh#function-remove0arealoopacrossbnd)**() |
| void | **[removeCollapsedLoops](classmodel_1_1_dislocation_network_remesh#function-removecollapsedloops)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[Lmax](classmodel_1_1_dislocation_network_remesh#variable-lmax)**  |
| const double | **[Lmin](classmodel_1_1_dislocation_network_remesh#variable-lmin)**  |
| const double | **[absoluteAreaThreshold](classmodel_1_1_dislocation_network_remesh#variable-absoluteareathreshold)**  |
| const double | **[relativeAreaThreshold](classmodel_1_1_dislocation_network_remesh#variable-relativeareathreshold)**  |
| const short unsigned int | **[remeshFrequency](classmodel_1_1_dislocation_network_remesh#variable-remeshfrequency)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::DislocationNetworkRemesh;
```

Class template that handles the nodal remesh of the [DislocationNetwork](classmodel_1_1_dislocation_network). 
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

Updated on 2026-07-29 at 15:38:55 +0000
