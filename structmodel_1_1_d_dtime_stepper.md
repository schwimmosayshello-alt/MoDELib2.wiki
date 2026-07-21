---
title: model::DDtimeStepper

---

# model::DDtimeStepper



 [More...](#detailed-description)


`#include <DDtimeStepper.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDtimeStepper](Classes/structmodel_1_1_d_dtime_stepper.md#function-ddtimestepper)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| double | **[getDt](Classes/structmodel_1_1_d_dtime_stepper.md#function-getdt)**(const double & vRef, const double & vFactor) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & | **[DN](Classes/structmodel_1_1_d_dtime_stepper.md#variable-dn)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[timeSteppingMethod](Classes/structmodel_1_1_d_dtime_stepper.md#variable-timesteppingmethod)**  |
| const double | **[dxMax](Classes/structmodel_1_1_d_dtime_stepper.md#variable-dxmax)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
struct model::DDtimeStepper;
```

## Public Functions Documentation

### function DDtimeStepper

```cpp
DDtimeStepper(
    const DislocationNetworkType & DN_in
)
```


### function getDt

```cpp
double getDt(
    const double & vRef,
    const double & vFactor
) const
```


## Public Attributes Documentation

### variable DN

```cpp
const DislocationNetworkType & DN;
```


### variable timeSteppingMethod

```cpp
const std::string timeSteppingMethod;
```


### variable dxMax

```cpp
const double dxMax;
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000