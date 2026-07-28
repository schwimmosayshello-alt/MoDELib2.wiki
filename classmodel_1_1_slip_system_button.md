---
title: model::SlipSystemButton

---

# model::SlipSystemButton






`#include <SlipSystemTab.h>`

Inherits from QPushButton

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SlipSystemButton](Classes/classmodel_1_1_slip_system_button.md#function-slipsystembutton)**(const int & gID_in, const int & sID_in, const QString & text, QWidget * parent) |
| virtual | **[~SlipSystemButton](Classes/classmodel_1_1_slip_system_button.md#function-~slipsystembutton)**() |
| Eigen::Matrix< int, 3, 1 > | **[rgb](Classes/classmodel_1_1_slip_system_button.md#function-rgb)**() const |
| QColor | **[qColor](Classes/classmodel_1_1_slip_system_button.md#function-qcolor)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[gID](Classes/classmodel_1_1_slip_system_button.md#variable-gid)**  |
| const int | **[sID](Classes/classmodel_1_1_slip_system_button.md#variable-sid)**  |

## Public Functions Documentation

### function SlipSystemButton

```cpp
SlipSystemButton(
    const int & gID_in,
    const int & sID_in,
    const QString & text,
    QWidget * parent
)
```


### function ~SlipSystemButton

```cpp
virtual ~SlipSystemButton()
```


### function rgb

```cpp
Eigen::Matrix< int, 3, 1 > rgb() const
```


### function qColor

```cpp
QColor qColor() const
```


## Public Attributes Documentation

### variable gID

```cpp
const int gID;
```


### variable sID

```cpp
const int sID;
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000