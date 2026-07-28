---
title: model::NetworkLoopActor

---

# model::NetworkLoopActor






`#include <NetworkLoopActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkLoopActor](Classes/structmodel_1_1_network_loop_actor.md#function-networkloopactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const renderer, const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal_in) |
| void | **[updateConfiguration](Classes/structmodel_1_1_network_loop_actor.md#function-updateconfiguration)**(const [SlipSystemTab::SlipSystemColorMapType](Classes/structmodel_1_1_slip_system_tab.md#typedef-slipsystemcolormaptype) & sscm) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & | **[defectiveCrystal](Classes/structmodel_1_1_network_loop_actor.md#variable-defectivecrystal)**  |
| const std::shared_ptr< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< 3 > > | **[dislocationNetwork](Classes/structmodel_1_1_network_loop_actor.md#variable-dislocationnetwork)**  |

## Public Functions Documentation

### function NetworkLoopActor

```cpp
NetworkLoopActor(
    vtkGenericOpenGLRenderWindow * const renWin,
    vtkRenderer * const renderer,
    const DefectiveCrystal< 3 > & defectiveCrystal_in
)
```


### function updateConfiguration

```cpp
void updateConfiguration(
    const SlipSystemTab::SlipSystemColorMapType & sscm
)
```


## Public Attributes Documentation

### variable defectiveCrystal

```cpp
const DefectiveCrystal< 3 > & defectiveCrystal;
```


### variable dislocationNetwork

```cpp
const std::shared_ptr< DislocationNetwork< 3 > > dislocationNetwork;
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000