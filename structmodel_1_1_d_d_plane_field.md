---
title: model::DDPlaneField

---

# model::DDPlaneField






`#include <DDFieldWidget.h>`

Inherits from QWidget, [model::TriangularMesh](Classes/classmodel_1_1_triangular_mesh.md), std::deque< FieldDataPnt >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< 3 >::[ElementType](Classes/structmodel_1_1_d_d_plane_field.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_d_d_plane_field.md#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_d_d_plane_field.md#typedef-vectordim)**  |

## Public Slots

|                | Name           |
| -------------- | -------------- |
| void | **[resetPlane](Classes/structmodel_1_1_d_d_plane_field.md#slot-resetplane)**() |
| void | **[modify](Classes/structmodel_1_1_d_d_plane_field.md#slot-modify)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDPlaneField](Classes/structmodel_1_1_d_d_plane_field.md#function-ddplanefield)**(vtkGenericOpenGLRenderWindow *const renWin_in, vtkRenderer *const renderer_in, const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal_in) |
| | **[~DDPlaneField](Classes/structmodel_1_1_d_d_plane_field.md#function-~ddplanefield)**() |
| const std::deque< [FieldDataPnt](Classes/structmodel_1_1_field_data_pnt.md) > & | **[dataPnts](Classes/structmodel_1_1_d_d_plane_field.md#function-datapnts)**() const |
| std::deque< [FieldDataPnt](Classes/structmodel_1_1_field_data_pnt.md) > & | **[dataPnts](Classes/structmodel_1_1_d_d_plane_field.md#function-datapnts)**() |
| void | **[compute](Classes/structmodel_1_1_d_d_plane_field.md#function-compute)**(const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal) |
| void | **[plotField](Classes/structmodel_1_1_d_d_plane_field.md#function-plotfield)**(const int & valID, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< QCheckBox * > & microstructuresCheck, const vtkSmartPointer< vtkLookupTable > & lut) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| QGridLayout * | **[mainLayout](Classes/structmodel_1_1_d_d_plane_field.md#variable-mainlayout)**  |
| QGroupBox * | **[groupBox](Classes/structmodel_1_1_d_d_plane_field.md#variable-groupbox)**  |
| QLineEdit * | **[posEdit](Classes/structmodel_1_1_d_d_plane_field.md#variable-posedit)**  |
| QLineEdit * | **[normalEdit](Classes/structmodel_1_1_d_d_plane_field.md#variable-normaledit)**  |
| QLineEdit * | **[meshSizeEdit](Classes/structmodel_1_1_d_d_plane_field.md#variable-meshsizeedit)**  |
| vtkSmartPointer< vtkPolyData > | **[meshPolydata](Classes/structmodel_1_1_d_d_plane_field.md#variable-meshpolydata)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[meshMapper](Classes/structmodel_1_1_d_d_plane_field.md#variable-meshmapper)**  |
| vtkSmartPointer< vtkActor > | **[meshActor](Classes/structmodel_1_1_d_d_plane_field.md#variable-meshactor)**  |
| vtkGenericOpenGLRenderWindow *const | **[renWin](Classes/structmodel_1_1_d_d_plane_field.md#variable-renwin)**  |
| vtkRenderer *const | **[renderer](Classes/structmodel_1_1_d_d_plane_field.md#variable-renderer)**  |
| const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & | **[defectiveCrystal](Classes/structmodel_1_1_d_d_plane_field.md#variable-defectivecrystal)**  |
| std::shared_ptr< [MeshPlane](Classes/structmodel_1_1_mesh_plane.md)< 3 > > | **[plane](Classes/structmodel_1_1_d_d_plane_field.md#variable-plane)**  |

## Additional inherited members

**Public Functions inherited from [model::TriangularMesh](Classes/classmodel_1_1_triangular_mesh.md)**

|                | Name           |
| -------------- | -------------- |
| const Eigen::Vector2d & | **[vertex](Classes/classmodel_1_1_triangular_mesh.md#function-vertex)**(const size_t & vID) |
| std::deque< Eigen::Vector2d > & | **[vertices](Classes/classmodel_1_1_triangular_mesh.md#function-vertices)**() |
| const std::deque< Eigen::Vector2d > & | **[vertices](Classes/classmodel_1_1_triangular_mesh.md#function-vertices)**() const |
| std::deque< Eigen::Vector3i > & | **[triangles](Classes/classmodel_1_1_triangular_mesh.md#function-triangles)**() |
| const std::deque< Eigen::Vector3i > & | **[triangles](Classes/classmodel_1_1_triangular_mesh.md#function-triangles)**() const |
| void | **[reMesh](Classes/classmodel_1_1_triangular_mesh.md#function-remesh)**(const std::deque< Eigen::Matrix< double, 2, 1 >> & boundaryPts, const std::deque< Eigen::Matrix< double, 2, 1 >> & internalPts, const double & meshSize, const [std::string](Files/triangle_8cpp.md#variable-string) & flags) |
| void | **[reMesh](Classes/classmodel_1_1_triangular_mesh.md#function-remesh)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, 2, 1 >> & points, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< int, 2, 1 >> & segments, const double & meshSize, const [std::string](Files/triangle_8cpp.md#variable-string) & flags) |


## Public Types Documentation

### typedef ElementType

```cpp
typedef MicrostructureBase<3>::ElementType model::DDPlaneField::ElementType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::DDPlaneField::VectorDim;
```


## Public Slots Documentation

### slot resetPlane

```cpp
void resetPlane()
```


### slot modify

```cpp
void modify()
```


## Public Functions Documentation

### function DDPlaneField

```cpp
DDPlaneField(
    vtkGenericOpenGLRenderWindow *const renWin_in,
    vtkRenderer *const renderer_in,
    const DefectiveCrystal< 3 > & defectiveCrystal_in
)
```


### function ~DDPlaneField

```cpp
~DDPlaneField()
```


### function dataPnts

```cpp
const std::deque< FieldDataPnt > & dataPnts() const
```


### function dataPnts

```cpp
std::deque< FieldDataPnt > & dataPnts()
```


### function compute

```cpp
void compute(
    const DefectiveCrystal< 3 > & defectiveCrystal
)
```


### function plotField

```cpp
void plotField(
    const int & valID,
    const std::vector< QCheckBox * > & microstructuresCheck,
    const vtkSmartPointer< vtkLookupTable > & lut
)
```


## Public Attributes Documentation

### variable mainLayout

```cpp
QGridLayout * mainLayout;
```


### variable groupBox

```cpp
QGroupBox * groupBox;
```


### variable posEdit

```cpp
QLineEdit * posEdit;
```


### variable normalEdit

```cpp
QLineEdit * normalEdit;
```


### variable meshSizeEdit

```cpp
QLineEdit * meshSizeEdit;
```


### variable meshPolydata

```cpp
vtkSmartPointer< vtkPolyData > meshPolydata;
```


### variable meshMapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > meshMapper;
```


### variable meshActor

```cpp
vtkSmartPointer< vtkActor > meshActor;
```


### variable renWin

```cpp
vtkGenericOpenGLRenderWindow *const renWin;
```


### variable renderer

```cpp
vtkRenderer *const renderer;
```


### variable defectiveCrystal

```cpp
const DefectiveCrystal< 3 > & defectiveCrystal;
```


### variable plane

```cpp
std::shared_ptr< MeshPlane< 3 > > plane;
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000