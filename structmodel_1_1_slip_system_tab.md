---
title: model::SlipSystemTab

---

# model::SlipSystemTab






`#include <SlipSystemTab.h>`

Inherits from QWidget

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< const [SlipSystem](Classes/structmodel_1_1_slip_system.md) *, [SlipSystemButton](Classes/classmodel_1_1_slip_system_button.md) * > | **[SlipSystemColorMapType](Classes/structmodel_1_1_slip_system_tab.md#typedef-slipsystemcolormaptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SlipSystemTab](Classes/structmodel_1_1_slip_system_tab.md#function-slipsystemtab)**(const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[numCols](Classes/structmodel_1_1_slip_system_tab.md#variable-numcols)**  |
| [SlipSystemColorMapType](Classes/structmodel_1_1_slip_system_tab.md#typedef-slipsystemcolormaptype) | **[slipSystemColorMap](Classes/structmodel_1_1_slip_system_tab.md#variable-slipsystemcolormap)**  |
| QGridLayout * | **[mainLayout](Classes/structmodel_1_1_slip_system_tab.md#variable-mainlayout)**  |

## Public Types Documentation

### typedef SlipSystemColorMapType

```cpp
typedef std::map<const SlipSystem*,SlipSystemButton*> model::SlipSystemTab::SlipSystemColorMapType;
```


## Public Functions Documentation

### function SlipSystemTab

```cpp
SlipSystemTab(
    const DefectiveCrystal< 3 > & defectiveCrystal
)
```


## Public Attributes Documentation

### variable numCols

```cpp
const int numCols;
```


### variable slipSystemColorMap

```cpp
SlipSystemColorMapType slipSystemColorMap;
```


### variable mainLayout

```cpp
QGridLayout * mainLayout;
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000