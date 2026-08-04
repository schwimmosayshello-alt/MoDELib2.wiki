---

![Diagram](images/structmodel_1_1_d_dtime_stepper__coll__graph.jpg)
title: model::DDtimeStepper

---

# model::DDtimeStepper



 [More...](#detailed-description)


`#include <DDtimeStepper.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDtimeStepper](structmodel_1_1_d_dtime_stepper#function-ddtimestepper)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| double | **[getDt](structmodel_1_1_d_dtime_stepper#function-getdt)**(const double & vRef, const double & vFactor) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & | **[DN](structmodel_1_1_d_dtime_stepper#variable-dn)**  |
| const [std::string](triangle_8cpp#variable-string) | **[timeSteppingMethod](structmodel_1_1_d_dtime_stepper#variable-timesteppingmethod)**  |
| const double | **[dxMax](structmodel_1_1_d_dtime_stepper#variable-dxmax)**  |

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

Updated on 2026-08-04 at 19:20:26 +0000
