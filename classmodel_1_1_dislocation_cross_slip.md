---
title: model::DislocationCrossSlip

---

# model::DislocationCrossSlip



 [More...](#detailed-description)


`#include <DislocationCrossSlip.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationCrossSlip](Classes/classmodel_1_1_dislocation_cross_slip.md#function-dislocationcrossslip)**([DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| void | **[findCrossSlipSegments](Classes/classmodel_1_1_dislocation_cross_slip.md#function-findcrossslipsegments)**() |
| void | **[execute](Classes/classmodel_1_1_dislocation_cross_slip.md#function-execute)**() |
| std::shared_ptr< [BaseCrossSlipModel](Classes/structmodel_1_1_base_cross_slip_model.md)< [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) > > | **[getModel](Classes/classmodel_1_1_dislocation_cross_slip.md#function-getmodel)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & traitsIO) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[verboseCrossSlip](Classes/classmodel_1_1_dislocation_cross_slip.md#variable-verbosecrossslip)**  |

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

Updated on 2026-07-28 at 14:36:35 +0000