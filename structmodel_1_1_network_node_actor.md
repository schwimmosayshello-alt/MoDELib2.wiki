---

![Diagram](images/structmodel_1_1_network_node_actor__inherit__graph.jpg)
title: model::NetworkNodeActor

---

# model::NetworkNodeActor






`#include <NetworkNodeActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NetworkNodeActor](structmodel_1_1_network_node_actor#function-networknodeactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer * const renderer) |
| void | **[updateConfiguration](structmodel_1_1_network_node_actor#function-updateconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< 3 > & configIO) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| vtkSmartPointer< vtkPolyData > | **[nodePolyData](structmodel_1_1_network_node_actor#variable-nodepolydata)**  |
| vtkSmartPointer< vtkGlyph3D > | **[nodeGlyphs](structmodel_1_1_network_node_actor#variable-nodeglyphs)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[nodeMapper](structmodel_1_1_network_node_actor#variable-nodemapper)**  |
| vtkSmartPointer< vtkActor > | **[nodeActor](structmodel_1_1_network_node_actor#variable-nodeactor)**  |
| vtkSmartPointer< vtkPolyData > | **[labelPolyData](structmodel_1_1_network_node_actor#variable-labelpolydata)**  |
| vtkSmartPointer< vtkLabeledDataMapper > | **[labelMapper](structmodel_1_1_network_node_actor#variable-labelmapper)**  |
| vtkSmartPointer< vtkActor2D > | **[labelActor](structmodel_1_1_network_node_actor#variable-labelactor)**  |
| vtkSmartPointer< vtkPolyData > | **[velocityPolyData](structmodel_1_1_network_node_actor#variable-velocitypolydata)**  |
| vtkSmartPointer< vtkGlyph3D > | **[velocityGlyphs](structmodel_1_1_network_node_actor#variable-velocityglyphs)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[velocityMapper](structmodel_1_1_network_node_actor#variable-velocitymapper)**  |
| vtkSmartPointer< vtkActor > | **[velocityActor](structmodel_1_1_network_node_actor#variable-velocityactor)**  |
| vtkSmartPointer< vtkPolyData > | **[specificNodeLabelPolyData](structmodel_1_1_network_node_actor#variable-specificnodelabelpolydata)**  |
| vtkSmartPointer< vtkLabeledDataMapper > | **[specificNodeLabelMapper](structmodel_1_1_network_node_actor#variable-specificnodelabelmapper)**  |
| vtkSmartPointer< vtkActor2D > | **[specificNodeLabelActor](structmodel_1_1_network_node_actor#variable-specificnodelabelactor)**  |
| unsigned char[4][3] | **[nodeClr](structmodel_1_1_network_node_actor#variable-nodeclr)**  |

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

Updated on 2026-08-28 at 17:55:27 +0000
