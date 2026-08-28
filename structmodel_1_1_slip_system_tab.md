---

![Diagram](images/structmodel_1_1_slip_system_tab__inherit__graph.jpg)
title: model::SlipSystemTab

---

# model::SlipSystemTab






`#include <SlipSystemTab.h>`

Inherits from QWidget

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::map< const [SlipSystem](structmodel_1_1_slip_system) *, [SlipSystemButton](classmodel_1_1_slip_system_button) * > | **[SlipSystemColorMapType](structmodel_1_1_slip_system_tab#typedef-slipsystemcolormaptype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SlipSystemTab](structmodel_1_1_slip_system_tab#function-slipsystemtab)**(const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[numCols](structmodel_1_1_slip_system_tab#variable-numcols)**  |
| [SlipSystemColorMapType](structmodel_1_1_slip_system_tab#typedef-slipsystemcolormaptype) | **[slipSystemColorMap](structmodel_1_1_slip_system_tab#variable-slipsystemcolormap)**  |
| QGridLayout * | **[mainLayout](structmodel_1_1_slip_system_tab#variable-mainlayout)**  |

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

Updated on 2026-08-28 at 17:55:27 +0000
