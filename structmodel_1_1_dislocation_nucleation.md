---
title: model::DislocationNucleation

---

# model::DislocationNucleation



 [More...](#detailed-description)


`#include <DislocationNucleation.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TypeTraits](Classes/structmodel_1_1_type_traits.md)< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > > | **[TraitsType](Classes/structmodel_1_1_dislocation_nucleation.md#typedef-traitstype)**  |
| typedef [TraitsType::NetworkLinkType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networklinktype) | **[NetworkLinkType](Classes/structmodel_1_1_dislocation_nucleation.md#typedef-networklinktype)**  |
| typedef [TraitsType::NetworkNodeType](Classes/structmodel_1_1_dislocation_network_traits_base.md#typedef-networknodetype) | **[NetworkNodeType](Classes/structmodel_1_1_dislocation_nucleation.md#typedef-networknodetype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationNucleation](Classes/structmodel_1_1_dislocation_nucleation.md#function-dislocationnucleation)**([DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > & DN_in) |
| void | **[bulkNucleate](Classes/structmodel_1_1_dislocation_nucleation.md#function-bulknucleate)**(const int & bulkNucleationModel) |
| void | **[surfaceNucleate](Classes/structmodel_1_1_dislocation_nucleation.md#function-surfacenucleate)**(const int & surfaceNucleationModel) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< dim > & | **[DN](Classes/structmodel_1_1_dislocation_nucleation.md#variable-dn)**  |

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

Updated on 2026-07-21 at 19:11:20 +0000