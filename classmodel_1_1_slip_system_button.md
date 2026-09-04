---

![Diagram](images/classmodel_1_1_slip_system_button__inherit__graph.jpg)
title: model::SlipSystemButton

---

# model::SlipSystemButton






`#include <SlipSystemTab.h>`

Inherits from QPushButton

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SlipSystemButton](classmodel_1_1_slip_system_button#function-slipsystembutton)**(const int & gID_in, const int & sID_in, const QString & text, QWidget * parent) |
| virtual | **[~SlipSystemButton](classmodel_1_1_slip_system_button#function-~slipsystembutton)**() |
| Eigen::Matrix< int, 3, 1 > | **[rgb](classmodel_1_1_slip_system_button#function-rgb)**() const |
| QColor | **[qColor](classmodel_1_1_slip_system_button#function-qcolor)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const int | **[gID](classmodel_1_1_slip_system_button#variable-gid)**  |
| const int | **[sID](classmodel_1_1_slip_system_button#variable-sid)**  |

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

Updated on 2026-09-04 at 15:28:06 +0000
