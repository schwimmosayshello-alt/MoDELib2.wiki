---
title: model::NetworkNodeActor

---

# model::NetworkNodeActor






`#include <NetworkNodeActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkNodeActor](Classes/structmodel_1_1_network_node_actor.md#function-networknodeactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const renderer) |
| void | **[updateConfiguration](Classes/structmodel_1_1_network_node_actor.md#function-updateconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< 3 > & configIO) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| vtkSmartPointer< vtkPolyData > | **[nodePolyData](Classes/structmodel_1_1_network_node_actor.md#variable-nodepolydata)**  |
| vtkSmartPointer< vtkGlyph3D > | **[nodeGlyphs](Classes/structmodel_1_1_network_node_actor.md#variable-nodeglyphs)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[nodeMapper](Classes/structmodel_1_1_network_node_actor.md#variable-nodemapper)**  |
| vtkSmartPointer< vtkActor > | **[nodeActor](Classes/structmodel_1_1_network_node_actor.md#variable-nodeactor)**  |
| vtkSmartPointer< vtkPolyData > | **[labelPolyData](Classes/structmodel_1_1_network_node_actor.md#variable-labelpolydata)**  |
| vtkSmartPointer< vtkLabeledDataMapper > | **[labelMapper](Classes/structmodel_1_1_network_node_actor.md#variable-labelmapper)**  |
| vtkSmartPointer< vtkActor2D > | **[labelActor](Classes/structmodel_1_1_network_node_actor.md#variable-labelactor)**  |
| vtkSmartPointer< vtkPolyData > | **[velocityPolyData](Classes/structmodel_1_1_network_node_actor.md#variable-velocitypolydata)**  |
| vtkSmartPointer< vtkGlyph3D > | **[velocityGlyphs](Classes/structmodel_1_1_network_node_actor.md#variable-velocityglyphs)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[velocityMapper](Classes/structmodel_1_1_network_node_actor.md#variable-velocitymapper)**  |
| vtkSmartPointer< vtkActor > | **[velocityActor](Classes/structmodel_1_1_network_node_actor.md#variable-velocityactor)**  |
| vtkSmartPointer< vtkPolyData > | **[specificNodeLabelPolyData](Classes/structmodel_1_1_network_node_actor.md#variable-specificnodelabelpolydata)**  |
| vtkSmartPointer< vtkLabeledDataMapper > | **[specificNodeLabelMapper](Classes/structmodel_1_1_network_node_actor.md#variable-specificnodelabelmapper)**  |
| vtkSmartPointer< vtkActor2D > | **[specificNodeLabelActor](Classes/structmodel_1_1_network_node_actor.md#variable-specificnodelabelactor)**  |
| unsigned char[4][3] | **[nodeClr](Classes/structmodel_1_1_network_node_actor.md#variable-nodeclr)**  |

## Public Functions Documentation

### function NetworkNodeActor

```cpp
NetworkNodeActor(
    vtkGenericOpenGLRenderWindow * const renWin,
    vtkRenderer * const renderer
)
```


### function updateConfiguration

```cpp
void updateConfiguration(
    const DDconfigIO< 3 > & configIO
)
```


## Public Attributes Documentation

### variable nodePolyData

```cpp
vtkSmartPointer< vtkPolyData > nodePolyData;
```


### variable nodeGlyphs

```cpp
vtkSmartPointer< vtkGlyph3D > nodeGlyphs;
```


### variable nodeMapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > nodeMapper;
```


### variable nodeActor

```cpp
vtkSmartPointer< vtkActor > nodeActor;
```


### variable labelPolyData

```cpp
vtkSmartPointer< vtkPolyData > labelPolyData;
```


### variable labelMapper

```cpp
vtkSmartPointer< vtkLabeledDataMapper > labelMapper;
```


### variable labelActor

```cpp
vtkSmartPointer< vtkActor2D > labelActor;
```


### variable velocityPolyData

```cpp
vtkSmartPointer< vtkPolyData > velocityPolyData;
```


### variable velocityGlyphs

```cpp
vtkSmartPointer< vtkGlyph3D > velocityGlyphs;
```


### variable velocityMapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > velocityMapper;
```


### variable velocityActor

```cpp
vtkSmartPointer< vtkActor > velocityActor;
```


### variable specificNodeLabelPolyData

```cpp
vtkSmartPointer< vtkPolyData > specificNodeLabelPolyData;
```


### variable specificNodeLabelMapper

```cpp
vtkSmartPointer< vtkLabeledDataMapper > specificNodeLabelMapper;
```


### variable specificNodeLabelActor

```cpp
vtkSmartPointer< vtkActor2D > specificNodeLabelActor;
```


### variable nodeClr

```cpp
unsigned char[4][3] nodeClr;
```


-------------------------------

Updated on 2026-07-23 at 17:57:59 +0000