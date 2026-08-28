---

![Diagram](images/structmodel_1_1_d_d_plane_field__inherit__graph.jpg)
title: model::DDPlaneField

---

# model::DDPlaneField






`#include <DDFieldWidget.h>`

Inherits from QWidget, [model::TriangularMesh](classmodel_1_1_triangular_mesh), std::deque< FieldDataPnt >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< 3 >::[ElementType](structmodel_1_1_d_d_plane_field#typedef-elementtype) | **[ElementType](structmodel_1_1_d_d_plane_field#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_d_d_plane_field#typedef-vectordim)**  |

## Public Slots

|                | Name           |
| -------------- | -------------- |
| void | **[resetPlane](structmodel_1_1_d_d_plane_field#slot-resetplane)**() |
| void | **[modify](structmodel_1_1_d_d_plane_field#slot-modify)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDPlaneField](structmodel_1_1_d_d_plane_field#function-ddplanefield)**(vtkGenericOpenGLRenderWindow *const renWin_in, vtkRenderer *const renderer_in, const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal_in) |
| | **[~DDPlaneField](structmodel_1_1_d_d_plane_field#function-~ddplanefield)**() |
| const std::deque< [FieldDataPnt](structmodel_1_1_field_data_pnt) > & | **[dataPnts](structmodel_1_1_d_d_plane_field#function-datapnts)**() const |
| std::deque< [FieldDataPnt](structmodel_1_1_field_data_pnt) > & | **[dataPnts](structmodel_1_1_d_d_plane_field#function-datapnts)**() |
| void | **[compute](structmodel_1_1_d_d_plane_field#function-compute)**(const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal) |
| void | **[plotField](structmodel_1_1_d_d_plane_field#function-plotfield)**(const int & valID, const [std::vector](infinite_displacement_8m#function-vector)< QCheckBox * > & microstructuresCheck, const vtkSmartPointer< vtkLookupTable > & lut) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| QGridLayout * | **[mainLayout](structmodel_1_1_d_d_plane_field#variable-mainlayout)**  |
| QGroupBox * | **[groupBox](structmodel_1_1_d_d_plane_field#variable-groupbox)**  |
| QLineEdit * | **[posEdit](structmodel_1_1_d_d_plane_field#variable-posedit)**  |
| QLineEdit * | **[normalEdit](structmodel_1_1_d_d_plane_field#variable-normaledit)**  |
| QLineEdit * | **[meshSizeEdit](structmodel_1_1_d_d_plane_field#variable-meshsizeedit)**  |
| vtkSmartPointer< vtkPolyData > | **[meshPolydata](structmodel_1_1_d_d_plane_field#variable-meshpolydata)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[meshMapper](structmodel_1_1_d_d_plane_field#variable-meshmapper)**  |
| vtkSmartPointer< vtkActor > | **[meshActor](structmodel_1_1_d_d_plane_field#variable-meshactor)**  |
| vtkGenericOpenGLRenderWindow *const | **[renWin](structmodel_1_1_d_d_plane_field#variable-renwin)**  |
| vtkRenderer *const | **[renderer](structmodel_1_1_d_d_plane_field#variable-renderer)**  |
| const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & | **[defectiveCrystal](structmodel_1_1_d_d_plane_field#variable-defectivecrystal)**  |
| std::shared_ptr< [MeshPlane](structmodel_1_1_mesh_plane)< 3 > > | **[plane](structmodel_1_1_d_d_plane_field#variable-plane)**  |

## Additional inherited members

**Public Functions inherited from [model::TriangularMesh](classmodel_1_1_triangular_mesh)**

|                | Name           |
| -------------- | -------------- |
| const Eigen::Vector2d & | **[vertex](classmodel_1_1_triangular_mesh#function-vertex)**(const size_t & vID) |
| std::deque< Eigen::Vector2d > & | **[vertices](classmodel_1_1_triangular_mesh#function-vertices)**() |
| const std::deque< Eigen::Vector2d > & | **[vertices](classmodel_1_1_triangular_mesh#function-vertices)**() const |
| std::deque< Eigen::Vector3i > & | **[triangles](classmodel_1_1_triangular_mesh#function-triangles)**() |
| const std::deque< Eigen::Vector3i > & | **[triangles](classmodel_1_1_triangular_mesh#function-triangles)**() const |
| void | **[reMesh](classmodel_1_1_triangular_mesh#function-remesh)**(const std::deque< Eigen::Matrix< double, 2, 1 >> & boundaryPts, const std::deque< Eigen::Matrix< double, 2, 1 >> & internalPts, const double & meshSize, const [std::string](triangle_8cpp#variable-string) & flags) |
| void | **[reMesh](classmodel_1_1_triangular_mesh#function-remesh)**(const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, 2, 1 >> & points, const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< int, 2, 1 >> & segments, const double & meshSize, const [std::string](triangle_8cpp#variable-string) & flags) |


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

Updated on 2026-08-28 at 17:55:27 +0000
