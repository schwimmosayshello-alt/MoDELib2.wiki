---

![Diagram](images/structmodel_1_1_simplicial_mesh_actor__inherit__graph.jpg)
title: model::SimplicialMeshActor

---

# model::SimplicialMeshActor






`#include <SimplicialMeshActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplicialMeshActor](structmodel_1_1_simplicial_mesh_actor#function-simplicialmeshactor)**(vtkSmartPointer< vtkGenericOpenGLRenderWindow > renderWindow_in, vtkRenderer *const renderer_in, const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< 3 > & mesh_in) |
| void | **[modifyPts](structmodel_1_1_simplicial_mesh_actor#function-modifypts)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| QGridLayout * | **[mainLayout](structmodel_1_1_simplicial_mesh_actor#variable-mainlayout)**  |
| QCheckBox * | **[showMesh](structmodel_1_1_simplicial_mesh_actor#variable-showmesh)**  |
| QCheckBox * | **[showExternalFaceIDs](structmodel_1_1_simplicial_mesh_actor#variable-showexternalfaceids)**  |
| QCheckBox * | **[showFaceBoundaries](structmodel_1_1_simplicial_mesh_actor#variable-showfaceboundaries)**  |
| QCheckBox * | **[showPeriodicFaces](structmodel_1_1_simplicial_mesh_actor#variable-showperiodicfaces)**  |
| QCheckBox * | **[showRegionBoundaries](structmodel_1_1_simplicial_mesh_actor#variable-showregionboundaries)**  |
| QSlider * | **[sliderRegionBoundaries](structmodel_1_1_simplicial_mesh_actor#variable-sliderregionboundaries)**  |
| QCheckBox * | **[showClipPlane](structmodel_1_1_simplicial_mesh_actor#variable-showclipplane)**  |
| QSlider * | **[sliderClipPlane](structmodel_1_1_simplicial_mesh_actor#variable-sliderclipplane)**  |
| QCheckBox * | **[showAxes](structmodel_1_1_simplicial_mesh_actor#variable-showaxes)**  |
| QCheckBox * | **[showPeriodicityVectors](structmodel_1_1_simplicial_mesh_actor#variable-showperiodicityvectors)**  |
| vtkSmartPointer< vtkPolyData > | **[labelPolyData](structmodel_1_1_simplicial_mesh_actor#variable-labelpolydata)**  |
| vtkSmartPointer< vtkLabeledDataMapper > | **[labelMapper](structmodel_1_1_simplicial_mesh_actor#variable-labelmapper)**  |
| vtkSmartPointer< vtkActor2D > | **[labelActor](structmodel_1_1_simplicial_mesh_actor#variable-labelactor)**  |
| vtkSmartPointer< vtkGenericOpenGLRenderWindow > | **[renderWindow](structmodel_1_1_simplicial_mesh_actor#variable-renderwindow)**  |
| vtkRenderer *const | **[renderer](structmodel_1_1_simplicial_mesh_actor#variable-renderer)**  |
| const [SimplicialMesh](classmodel_1_1_simplicial_mesh)< 3 > & | **[mesh](structmodel_1_1_simplicial_mesh_actor#variable-mesh)**  |
| double | **[dispCorr](structmodel_1_1_simplicial_mesh_actor#variable-dispcorr)**  |
| std::map< size_t, std::pair< size_t, Eigen::Matrix< double, 3, 1 > > > | **[sIDtoVtkPointsMap](structmodel_1_1_simplicial_mesh_actor#variable-sidtovtkpointsmap)**  |
| vtkSmartPointer< vtkPoints > | **[pts](structmodel_1_1_simplicial_mesh_actor#variable-pts)**  |
| vtkSmartPointer< vtkPolyData > | **[polydata](structmodel_1_1_simplicial_mesh_actor#variable-polydata)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[mapper](structmodel_1_1_simplicial_mesh_actor#variable-mapper)**  |
| vtkSmartPointer< vtkActor > | **[actor](structmodel_1_1_simplicial_mesh_actor#variable-actor)**  |
| vtkSmartPointer< vtkPoints > | **[facePts](structmodel_1_1_simplicial_mesh_actor#variable-facepts)**  |
| vtkSmartPointer< vtkPolyData > | **[facePolydata](structmodel_1_1_simplicial_mesh_actor#variable-facepolydata)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[faceMapper](structmodel_1_1_simplicial_mesh_actor#variable-facemapper)**  |
| vtkSmartPointer< vtkActor > | **[faceActor](structmodel_1_1_simplicial_mesh_actor#variable-faceactor)**  |
| vtkSmartPointer< vtkUnsignedCharArray > | **[gbColors](structmodel_1_1_simplicial_mesh_actor#variable-gbcolors)**  |
| vtkSmartPointer< vtkPoints > | **[gbPoints](structmodel_1_1_simplicial_mesh_actor#variable-gbpoints)**  |
| vtkSmartPointer< vtkCellArray > | **[gbTriangles](structmodel_1_1_simplicial_mesh_actor#variable-gbtriangles)**  |
| vtkSmartPointer< vtkPolyData > | **[gbTrianglePolyData](structmodel_1_1_simplicial_mesh_actor#variable-gbtrianglepolydata)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[gbMapper](structmodel_1_1_simplicial_mesh_actor#variable-gbmapper)**  |
| vtkSmartPointer< vtkActor > | **[gbActor](structmodel_1_1_simplicial_mesh_actor#variable-gbactor)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[pfMapper](structmodel_1_1_simplicial_mesh_actor#variable-pfmapper)**  |
| vtkSmartPointer< vtkActor > | **[pfActor](structmodel_1_1_simplicial_mesh_actor#variable-pfactor)**  |
| vtkSmartPointer< vtkPlane > | **[clipPlane](structmodel_1_1_simplicial_mesh_actor#variable-clipplane)**  |
| vtkSmartPointer< vtkClipPolyData > | **[clipper](structmodel_1_1_simplicial_mesh_actor#variable-clipper)**  |
| vtkSmartPointer< vtkPolyData > | **[clippedPolyData](structmodel_1_1_simplicial_mesh_actor#variable-clippedpolydata)**  |
| vtkSmartPointer< vtkDataSetMapper > | **[clipMapper](structmodel_1_1_simplicial_mesh_actor#variable-clipmapper)**  |
| vtkSmartPointer< vtkActor > | **[clipActor](structmodel_1_1_simplicial_mesh_actor#variable-clipactor)**  |
| vtkSmartPointer< vtkCubeAxesActor > | **[cubeAxesActor](structmodel_1_1_simplicial_mesh_actor#variable-cubeaxesactor)**  |
| vtkSmartPointer< vtkPolyData > | **[periodicityPolydata](structmodel_1_1_simplicial_mesh_actor#variable-periodicitypolydata)**  |
| vtkSmartPointer< vtkGlyph3D > | **[periodicityGlyphs](structmodel_1_1_simplicial_mesh_actor#variable-periodicityglyphs)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[periodicityMapper](structmodel_1_1_simplicial_mesh_actor#variable-periodicitymapper)**  |
| vtkSmartPointer< vtkActor > | **[periodicityActor](structmodel_1_1_simplicial_mesh_actor#variable-periodicityactor)**  |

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

Updated on 2026-08-12 at 16:12:46 +0000
