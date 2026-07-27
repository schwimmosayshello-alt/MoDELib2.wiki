---
title: model::NetworkLinkActor

---

# model::NetworkLinkActor






`#include <NetworkLinkActor.h>`

Inherits from QWidget

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[ColorScheme](Classes/structmodel_1_1_network_link_actor.md#enum-colorscheme)** { colorBurgers =0, colorSessile =1, colorNormal =2, colorEdgeScrew =3, colorComponent =4} |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_network_link_actor.md#variable-dim), 1 > | **[VectorDim](Classes/structmodel_1_1_network_link_actor.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkLinkActor](Classes/structmodel_1_1_network_link_actor.md#function-networklinkactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const renderer, const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal_in) |
| void | **[updateConfiguration](Classes/structmodel_1_1_network_link_actor.md#function-updateconfiguration)**(vtkPolyData *const nodePolyData, const [SlipSystemTab::SlipSystemColorMapType](Classes/structmodel_1_1_slip_system_tab.md#typedef-slipsystemcolormaptype) & sscm) |
| Eigen::Matrix< int, 3, 1 > | **[computeColor](Classes/structmodel_1_1_network_link_actor.md#function-computecolor)**(const [VectorDim](Classes/structmodel_1_1_network_link_actor.md#typedef-vectordim) & burgers, const [VectorDim](Classes/structmodel_1_1_network_link_actor.md#typedef-vectordim) & chord, const std::shared_ptr< [SlipSystem](Classes/structmodel_1_1_slip_system.md) > & slipSystem, const [SlipSystemTab::SlipSystemColorMapType](Classes/structmodel_1_1_slip_system_tab.md#typedef-slipsystemcolormaptype) & sscm) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_network_link_actor.md#variable-dim)**  |
| const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & | **[defectiveCrystal](Classes/structmodel_1_1_network_link_actor.md#variable-defectivecrystal)**  |
| const std::shared_ptr< [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< 3 > > | **[dislocationNetwork](Classes/structmodel_1_1_network_link_actor.md#variable-dislocationnetwork)**  |

## Public Types Documentation

### enum ColorScheme

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| colorBurgers | =0|   |
| colorSessile | =1|   |
| colorNormal | =2|   |
| colorEdgeScrew | =3|   |
| colorComponent | =4|   |




### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::NetworkLinkActor::VectorDim;
```


## Public Functions Documentation

### function NetworkLinkActor

```cpp
NetworkLinkActor(
    vtkGenericOpenGLRenderWindow * const renWin,
    vtkRenderer * const renderer,
    const DefectiveCrystal< 3 > & defectiveCrystal_in
)
```


### function updateConfiguration

```cpp
void updateConfiguration(
    vtkPolyData *const nodePolyData,
    const SlipSystemTab::SlipSystemColorMapType & sscm
)
```


### function computeColor

```cpp
Eigen::Matrix< int, 3, 1 > computeColor(
    const VectorDim & burgers,
    const VectorDim & chord,
    const std::shared_ptr< SlipSystem > & slipSystem,
    const SlipSystemTab::SlipSystemColorMapType & sscm
) const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


### variable defectiveCrystal

```cpp
const DefectiveCrystal< 3 > & defectiveCrystal;
```


### variable dislocationNetwork

```cpp
const std::shared_ptr< DislocationNetwork< 3 > > dislocationNetwork;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000