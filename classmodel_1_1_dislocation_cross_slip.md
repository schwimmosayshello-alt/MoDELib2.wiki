---

![Diagram](images/classmodel_1_1_dislocation_cross_slip__coll__graph.jpg)
title: model::DislocationCrossSlip

---

# model::DislocationCrossSlip



 [More...](#detailed-description)


`#include <DislocationCrossSlip.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationCrossSlip](classmodel_1_1_dislocation_cross_slip#function-dislocationcrossslip)**([DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| void | **[findCrossSlipSegments](classmodel_1_1_dislocation_cross_slip#function-findcrossslipsegments)**() |
| void | **[execute](classmodel_1_1_dislocation_cross_slip#function-execute)**() |
| std::shared_ptr< [BaseCrossSlipModel](structmodel_1_1_base_cross_slip_model)< [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) > > | **[getModel](classmodel_1_1_dislocation_cross_slip#function-getmodel)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & traitsIO) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[verboseCrossSlip](classmodel_1_1_dislocation_cross_slip#variable-verbosecrossslip)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::DislocationCrossSlip;
```

## Public Functions Documentation

### function DislocationCrossSlip

```cpp
DislocationCrossSlip(
    DislocationNetworkType & DN_in
)
```


### function findCrossSlipSegments

```cpp
void findCrossSlipSegments()
```


### function execute

```cpp
void execute()
```


### function getModel

```cpp
static std::shared_ptr< BaseCrossSlipModel< DislocationNetworkType > > getModel(
    const PolycrystallineMaterialBase & material,
    const DDtraitsIO & traitsIO
)
```


## Public Attributes Documentation

### variable verboseCrossSlip

```cpp
const int verboseCrossSlip;
```


-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
