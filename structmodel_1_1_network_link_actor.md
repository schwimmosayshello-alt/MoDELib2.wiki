---

![Diagram](images/structmodel_1_1_network_link_actor__inherit__graph.jpg)
title: model::NetworkLinkActor

---

# model::NetworkLinkActor






`#include <NetworkLinkActor.h>`

Inherits from QWidget

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[ColorScheme](structmodel_1_1_network_link_actor#enum-colorscheme)** { colorBurgers =0, colorSessile =1, colorNormal =2, colorEdgeScrew =3, colorComponent =4} |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_network_link_actor#variable-dim), 1 > | **[VectorDim](structmodel_1_1_network_link_actor#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkLinkActor](structmodel_1_1_network_link_actor#function-networklinkactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const renderer, const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal_in) |
| void | **[updateConfiguration](structmodel_1_1_network_link_actor#function-updateconfiguration)**(vtkPolyData *const nodePolyData, const [SlipSystemTab::SlipSystemColorMapType](structmodel_1_1_slip_system_tab#typedef-slipsystemcolormaptype) & sscm) |
| Eigen::Matrix< int, 3, 1 > | **[computeColor](structmodel_1_1_network_link_actor#function-computecolor)**(const [VectorDim](structmodel_1_1_network_link_actor#typedef-vectordim) & burgers, const [VectorDim](structmodel_1_1_network_link_actor#typedef-vectordim) & chord, const std::shared_ptr< [SlipSystem](structmodel_1_1_slip_system) > & slipSystem, const [SlipSystemTab::SlipSystemColorMapType](structmodel_1_1_slip_system_tab#typedef-slipsystemcolormaptype) & sscm) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_network_link_actor#variable-dim)**  |
| const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & | **[defectiveCrystal](structmodel_1_1_network_link_actor#variable-defectivecrystal)**  |
| const std::shared_ptr< [DislocationNetwork](classmodel_1_1_dislocation_network)< 3 > > | **[dislocationNetwork](structmodel_1_1_network_link_actor#variable-dislocationnetwork)**  |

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

Updated on 2026-08-28 at 17:54:00 +0000
