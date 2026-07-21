---
title: model::SimplicialMeshActor

---

# model::SimplicialMeshActor






`#include <SimplicialMeshActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplicialMeshActor](Classes/structmodel_1_1_simplicial_mesh_actor.md#function-simplicialmeshactor)**(vtkSmartPointer< vtkGenericOpenGLRenderWindow > renderWindow_in, vtkRenderer *const renderer_in, const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< 3 > & mesh_in) |
| void | **[modifyPts](Classes/structmodel_1_1_simplicial_mesh_actor.md#function-modifypts)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| QGridLayout * | **[mainLayout](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-mainlayout)**  |
| QCheckBox * | **[showMesh](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-showmesh)**  |
| QCheckBox * | **[showExternalFaceIDs](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-showexternalfaceids)**  |
| QCheckBox * | **[showFaceBoundaries](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-showfaceboundaries)**  |
| QCheckBox * | **[showPeriodicFaces](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-showperiodicfaces)**  |
| QCheckBox * | **[showRegionBoundaries](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-showregionboundaries)**  |
| QSlider * | **[sliderRegionBoundaries](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-sliderregionboundaries)**  |
| QCheckBox * | **[showClipPlane](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-showclipplane)**  |
| QSlider * | **[sliderClipPlane](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-sliderclipplane)**  |
| QCheckBox * | **[showAxes](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-showaxes)**  |
| QCheckBox * | **[showPeriodicityVectors](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-showperiodicityvectors)**  |
| vtkSmartPointer< vtkPolyData > | **[labelPolyData](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-labelpolydata)**  |
| vtkSmartPointer< vtkLabeledDataMapper > | **[labelMapper](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-labelmapper)**  |
| vtkSmartPointer< vtkActor2D > | **[labelActor](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-labelactor)**  |
| vtkSmartPointer< vtkGenericOpenGLRenderWindow > | **[renderWindow](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-renderwindow)**  |
| vtkRenderer *const | **[renderer](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-renderer)**  |
| const [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< 3 > & | **[mesh](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-mesh)**  |
| double | **[dispCorr](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-dispcorr)**  |
| std::map< size_t, std::pair< size_t, Eigen::Matrix< double, 3, 1 > > > | **[sIDtoVtkPointsMap](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-sidtovtkpointsmap)**  |
| vtkSmartPointer< vtkPoints > | **[pts](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-pts)**  |
| vtkSmartPointer< vtkPolyData > | **[polydata](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-polydata)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[mapper](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-mapper)**  |
| vtkSmartPointer< vtkActor > | **[actor](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-actor)**  |
| vtkSmartPointer< vtkPoints > | **[facePts](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-facepts)**  |
| vtkSmartPointer< vtkPolyData > | **[facePolydata](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-facepolydata)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[faceMapper](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-facemapper)**  |
| vtkSmartPointer< vtkActor > | **[faceActor](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-faceactor)**  |
| vtkSmartPointer< vtkUnsignedCharArray > | **[gbColors](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-gbcolors)**  |
| vtkSmartPointer< vtkPoints > | **[gbPoints](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-gbpoints)**  |
| vtkSmartPointer< vtkCellArray > | **[gbTriangles](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-gbtriangles)**  |
| vtkSmartPointer< vtkPolyData > | **[gbTrianglePolyData](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-gbtrianglepolydata)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[gbMapper](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-gbmapper)**  |
| vtkSmartPointer< vtkActor > | **[gbActor](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-gbactor)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[pfMapper](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-pfmapper)**  |
| vtkSmartPointer< vtkActor > | **[pfActor](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-pfactor)**  |
| vtkSmartPointer< vtkPlane > | **[clipPlane](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-clipplane)**  |
| vtkSmartPointer< vtkClipPolyData > | **[clipper](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-clipper)**  |
| vtkSmartPointer< vtkPolyData > | **[clippedPolyData](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-clippedpolydata)**  |
| vtkSmartPointer< vtkDataSetMapper > | **[clipMapper](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-clipmapper)**  |
| vtkSmartPointer< vtkActor > | **[clipActor](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-clipactor)**  |
| vtkSmartPointer< vtkCubeAxesActor > | **[cubeAxesActor](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-cubeaxesactor)**  |
| vtkSmartPointer< vtkPolyData > | **[periodicityPolydata](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-periodicitypolydata)**  |
| vtkSmartPointer< vtkGlyph3D > | **[periodicityGlyphs](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-periodicityglyphs)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[periodicityMapper](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-periodicitymapper)**  |
| vtkSmartPointer< vtkActor > | **[periodicityActor](Classes/structmodel_1_1_simplicial_mesh_actor.md#variable-periodicityactor)**  |

## Public Functions Documentation

### function SimplicialMeshActor

```cpp
SimplicialMeshActor(
    vtkSmartPointer< vtkGenericOpenGLRenderWindow > renderWindow_in,
    vtkRenderer *const renderer_in,
    const SimplicialMesh< 3 > & mesh_in
)
```


### function modifyPts

```cpp
void modifyPts()
```


## Public Attributes Documentation

### variable mainLayout

```cpp
QGridLayout * mainLayout;
```


### variable showMesh

```cpp
QCheckBox * showMesh;
```


### variable showExternalFaceIDs

```cpp
QCheckBox * showExternalFaceIDs;
```


### variable showFaceBoundaries

```cpp
QCheckBox * showFaceBoundaries;
```


### variable showPeriodicFaces

```cpp
QCheckBox * showPeriodicFaces;
```


### variable showRegionBoundaries

```cpp
QCheckBox * showRegionBoundaries;
```


### variable sliderRegionBoundaries

```cpp
QSlider * sliderRegionBoundaries;
```


### variable showClipPlane

```cpp
QCheckBox * showClipPlane;
```


### variable sliderClipPlane

```cpp
QSlider * sliderClipPlane;
```


### variable showAxes

```cpp
QCheckBox * showAxes;
```


### variable showPeriodicityVectors

```cpp
QCheckBox * showPeriodicityVectors;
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


### variable renderWindow

```cpp
vtkSmartPointer< vtkGenericOpenGLRenderWindow > renderWindow;
```


### variable renderer

```cpp
vtkRenderer *const renderer;
```


### variable mesh

```cpp
const SimplicialMesh< 3 > & mesh;
```


### variable dispCorr

```cpp
double dispCorr;
```


### variable sIDtoVtkPointsMap

```cpp
std::map< size_t, std::pair< size_t, Eigen::Matrix< double, 3, 1 > > > sIDtoVtkPointsMap;
```


### variable pts

```cpp
vtkSmartPointer< vtkPoints > pts;
```


### variable polydata

```cpp
vtkSmartPointer< vtkPolyData > polydata;
```


### variable mapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > mapper;
```


### variable actor

```cpp
vtkSmartPointer< vtkActor > actor;
```


### variable facePts

```cpp
vtkSmartPointer< vtkPoints > facePts;
```


### variable facePolydata

```cpp
vtkSmartPointer< vtkPolyData > facePolydata;
```


### variable faceMapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > faceMapper;
```


### variable faceActor

```cpp
vtkSmartPointer< vtkActor > faceActor;
```


### variable gbColors

```cpp
vtkSmartPointer< vtkUnsignedCharArray > gbColors;
```


### variable gbPoints

```cpp
vtkSmartPointer< vtkPoints > gbPoints;
```


### variable gbTriangles

```cpp
vtkSmartPointer< vtkCellArray > gbTriangles;
```


### variable gbTrianglePolyData

```cpp
vtkSmartPointer< vtkPolyData > gbTrianglePolyData;
```


### variable gbMapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > gbMapper;
```


### variable gbActor

```cpp
vtkSmartPointer< vtkActor > gbActor;
```


### variable pfMapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > pfMapper;
```


### variable pfActor

```cpp
vtkSmartPointer< vtkActor > pfActor;
```


### variable clipPlane

```cpp
vtkSmartPointer< vtkPlane > clipPlane;
```


### variable clipper

```cpp
vtkSmartPointer< vtkClipPolyData > clipper;
```


### variable clippedPolyData

```cpp
vtkSmartPointer< vtkPolyData > clippedPolyData;
```


### variable clipMapper

```cpp
vtkSmartPointer< vtkDataSetMapper > clipMapper;
```


### variable clipActor

```cpp
vtkSmartPointer< vtkActor > clipActor;
```


### variable cubeAxesActor

```cpp
vtkSmartPointer< vtkCubeAxesActor > cubeAxesActor;
```


### variable periodicityPolydata

```cpp
vtkSmartPointer< vtkPolyData > periodicityPolydata;
```


### variable periodicityGlyphs

```cpp
vtkSmartPointer< vtkGlyph3D > periodicityGlyphs;
```


### variable periodicityMapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > periodicityMapper;
```


### variable periodicityActor

```cpp
vtkSmartPointer< vtkActor > periodicityActor;
```


-------------------------------

Updated on 2026-07-21 at 18:38:11 +0000