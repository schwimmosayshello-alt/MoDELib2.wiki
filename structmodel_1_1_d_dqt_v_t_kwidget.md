---

![Diagram](images/structmodel_1_1_d_dqt_v_t_kwidget__inherit__graph.jpg)
title: model::DDqtVTKwidget

---

# model::DDqtVTKwidget






`#include <DDqtVTKwidget.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDqtVTKwidget](structmodel_1_1_d_dqt_v_t_kwidget#function-ddqtvtkwidget)**(QWidget * parent) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< 3 > | **[ddBase](structmodel_1_1_d_dqt_v_t_kwidget#variable-ddbase)**  |
| QLabel * | **[workingDirLabel](structmodel_1_1_d_dqt_v_t_kwidget#variable-workingdirlabel)**  |
| [SimplicialMeshActor](structmodel_1_1_simplicial_mesh_actor) * | **[meshActor](structmodel_1_1_d_dqt_v_t_kwidget#variable-meshactor)**  |
| [DefectiveCrystalActor](structmodel_1_1_defective_crystal_actor) * | **[defectiveCrystalActor](structmodel_1_1_d_dqt_v_t_kwidget#variable-defectivecrystalactor)**  |

## Public Functions Documentation

### function DDqtVTKwidget

```cpp
DDqtVTKwidget(
    QWidget * parent
)
```


## Public Attributes Documentation

### variable ddBase

```cpp
DislocationDynamicsBase< 3 > ddBase;
```


### variable workingDirLabel

```cpp
QLabel * workingDirLabel;
```


### variable meshActor

```cpp
SimplicialMeshActor * meshActor;
```


### variable defectiveCrystalActor

```cpp
DefectiveCrystalActor * defectiveCrystalActor;
```


-------------------------------

Updated on 2026-08-12 at 16:12:46 +0000
