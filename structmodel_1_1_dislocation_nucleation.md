---

![Diagram](images/structmodel_1_1_dislocation_nucleation__coll__graph.jpg)
title: model::DislocationNucleation

---

# model::DislocationNucleation



 [More...](#detailed-description)


`#include <DislocationNucleation.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](structmodel_1_1_type_traits)< [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > > | **[TraitsType](structmodel_1_1_dislocation_nucleation#typedef-traitstype)**  |
| typedef [TraitsType::NetworkLinkType](structmodel_1_1_dislocation_network_traits_base#typedef-networklinktype) | **[NetworkLinkType](structmodel_1_1_dislocation_nucleation#typedef-networklinktype)**  |
| typedef [TraitsType::NetworkNodeType](structmodel_1_1_dislocation_network_traits_base#typedef-networknodetype) | **[NetworkNodeType](structmodel_1_1_dislocation_nucleation#typedef-networknodetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationNucleation](structmodel_1_1_dislocation_nucleation#function-dislocationnucleation)**([DislocationNetwork](classmodel_1_1_dislocation_network)< dim > & DN_in) |
| void | **[bulkNucleate](structmodel_1_1_dislocation_nucleation#function-bulknucleate)**(const int & bulkNucleationModel) |
| void | **[surfaceNucleate](structmodel_1_1_dislocation_nucleation#function-surfacenucleate)**(const int & surfaceNucleationModel) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationNetwork](classmodel_1_1_dislocation_network)< dim > & | **[DN](structmodel_1_1_dislocation_nucleation#variable-dn)**  |

## Detailed Description

```cpp
template <int dim>
struct model::DislocationNucleation;
```

## Public Types Documentation

### typedef TraitsType

```cpp
typedef TypeTraits<DislocationNetwork<dim> > model::DislocationNucleation< dim >::TraitsType;
```


### typedef NetworkLinkType

```cpp
typedef TraitsType::NetworkLinkType model::DislocationNucleation< dim >::NetworkLinkType;
```


### typedef NetworkNodeType

```cpp
typedef TraitsType::NetworkNodeType model::DislocationNucleation< dim >::NetworkNodeType;
```


## Public Functions Documentation

### function DislocationNucleation

```cpp
DislocationNucleation(
    DislocationNetwork< dim > & DN_in
)
```


### function bulkNucleate

```cpp
void bulkNucleate(
    const int & bulkNucleationModel
)
```


### function surfaceNucleate

```cpp
void surfaceNucleate(
    const int & surfaceNucleationModel
)
```


## Public Attributes Documentation

### variable DN

```cpp
DislocationNetwork< dim > & DN;
```


-------------------------------

Updated on 2026-07-29 at 15:53:54 +0000
