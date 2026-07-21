---
title: model::DDLineField

---

# model::DDLineField






`#include <DDFieldWidget.h>`

Inherits from QWidget, std::deque< FieldDataPnt >, std::deque< double >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< 3 >::[ElementType](Classes/structmodel_1_1_d_d_line_field.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_d_d_line_field.md#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_d_d_line_field.md#typedef-vectordim)**  |

## Public Slots

|                | Name           |
| -------------- | -------------- |
| void | **[resetLine](Classes/structmodel_1_1_d_d_line_field.md#slot-resetline)**() |
| void | **[modify](Classes/structmodel_1_1_d_d_line_field.md#slot-modify)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDLineField](Classes/structmodel_1_1_d_d_line_field.md#function-ddlinefield)**(vtkGenericOpenGLRenderWindow *const renWin_in, vtkRenderer *const renderer_in, const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal_in) |
| | **[~DDLineField](Classes/structmodel_1_1_d_d_line_field.md#function-~ddlinefield)**() |
| const std::deque< [FieldDataPnt](Classes/structmodel_1_1_field_data_pnt.md) > & | **[dataPnts](Classes/structmodel_1_1_d_d_line_field.md#function-datapnts)**() const |
| std::deque< [FieldDataPnt](Classes/structmodel_1_1_field_data_pnt.md) > & | **[dataPnts](Classes/structmodel_1_1_d_d_line_field.md#function-datapnts)**() |
| const std::deque< double > & | **[abscissa](Classes/structmodel_1_1_d_d_line_field.md#function-abscissa)**() const |
| std::deque< double > & | **[abscissa](Classes/structmodel_1_1_d_d_line_field.md#function-abscissa)**() |
| void | **[compute](Classes/structmodel_1_1_d_d_line_field.md#function-compute)**(const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & ) |
| void | **[plotField](Classes/structmodel_1_1_d_d_line_field.md#function-plotfield)**(const int & valID, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< QCheckBox * > & microstructuresCheck, const QComboBox *const fieldComboBox) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| QGridLayout * | **[mainLayout](Classes/structmodel_1_1_d_d_line_field.md#variable-mainlayout)**  |
| QGroupBox * | **[groupBox](Classes/structmodel_1_1_d_d_line_field.md#variable-groupbox)**  |
| QLineEdit * | **[posEdit](Classes/structmodel_1_1_d_d_line_field.md#variable-posedit)**  |
| QLineEdit * | **[directionEdit](Classes/structmodel_1_1_d_d_line_field.md#variable-directionedit)**  |
| QLineEdit * | **[numPoinEdit](Classes/structmodel_1_1_d_d_line_field.md#variable-numpoinedit)**  |
| vtkGenericOpenGLRenderWindow *const | **[renWin](Classes/structmodel_1_1_d_d_line_field.md#variable-renwin)**  |
| vtkRenderer *const | **[renderer](Classes/structmodel_1_1_d_d_line_field.md#variable-renderer)**  |
| vtkSmartPointer< vtkChartXY > | **[chart](Classes/structmodel_1_1_d_d_line_field.md#variable-chart)**  |
| vtkSmartPointer< vtkContextScene > | **[chartScene](Classes/structmodel_1_1_d_d_line_field.md#variable-chartscene)**  |
| vtkSmartPointer< vtkContextActor > | **[chartActor](Classes/structmodel_1_1_d_d_line_field.md#variable-chartactor)**  |
| vtkSmartPointer< vtkTable > | **[table](Classes/structmodel_1_1_d_d_line_field.md#variable-table)**  |
| vtkSmartPointer< vtkNamedColors > | **[colors](Classes/structmodel_1_1_d_d_line_field.md#variable-colors)**  |
| vtkPlot * | **[points](Classes/structmodel_1_1_d_d_line_field.md#variable-points)**  |
| vtkSmartPointer< vtkLineSource > | **[lineSource](Classes/structmodel_1_1_d_d_line_field.md#variable-linesource)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[lineMapper](Classes/structmodel_1_1_d_d_line_field.md#variable-linemapper)**  |
| vtkSmartPointer< vtkActor > | **[lineActor](Classes/structmodel_1_1_d_d_line_field.md#variable-lineactor)**  |
| const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & | **[defectiveCrystal](Classes/structmodel_1_1_d_d_line_field.md#variable-defectivecrystal)**  |
| std::shared_ptr< [MeshLine](Classes/structmodel_1_1_mesh_line.md)< 3 > > | **[line](Classes/structmodel_1_1_d_d_line_field.md#variable-line)**  |

## Public Types Documentation

### typedef ElementType

```cpp
typedef MicrostructureBase<3>::ElementType model::DDLineField::ElementType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::DDLineField::VectorDim;
```


## Public Slots Documentation

### slot resetLine

```cpp
void resetLine()
```


### slot modify

```cpp
void modify()
```


## Public Functions Documentation

### function DDLineField

```cpp
DDLineField(
    vtkGenericOpenGLRenderWindow *const renWin_in,
    vtkRenderer *const renderer_in,
    const DefectiveCrystal< 3 > & defectiveCrystal_in
)
```


### function ~DDLineField

```cpp
~DDLineField()
```


### function dataPnts

```cpp
const std::deque< FieldDataPnt > & dataPnts() const
```


### function dataPnts

```cpp
std::deque< FieldDataPnt > & dataPnts()
```


### function abscissa

```cpp
const std::deque< double > & abscissa() const
```


### function abscissa

```cpp
std::deque< double > & abscissa()
```


### function compute

```cpp
void compute(
    const DefectiveCrystal< 3 > & 
)
```


### function plotField

```cpp
void plotField(
    const int & valID,
    const std::vector< QCheckBox * > & microstructuresCheck,
    const QComboBox *const fieldComboBox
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


### variable directionEdit

```cpp
QLineEdit * directionEdit;
```


### variable numPoinEdit

```cpp
QLineEdit * numPoinEdit;
```


### variable renWin

```cpp
vtkGenericOpenGLRenderWindow *const renWin;
```


### variable renderer

```cpp
vtkRenderer *const renderer;
```


### variable chart

```cpp
vtkSmartPointer< vtkChartXY > chart;
```


### variable chartScene

```cpp
vtkSmartPointer< vtkContextScene > chartScene;
```


### variable chartActor

```cpp
vtkSmartPointer< vtkContextActor > chartActor;
```


### variable table

```cpp
vtkSmartPointer< vtkTable > table;
```


### variable colors

```cpp
vtkSmartPointer< vtkNamedColors > colors;
```


### variable points

```cpp
vtkPlot * points;
```


### variable lineSource

```cpp
vtkSmartPointer< vtkLineSource > lineSource;
```


### variable lineMapper

```cpp
vtkSmartPointer< vtkPolyDataMapper > lineMapper;
```


### variable lineActor

```cpp
vtkSmartPointer< vtkActor > lineActor;
```


### variable defectiveCrystal

```cpp
const DefectiveCrystal< 3 > & defectiveCrystal;
```


### variable line

```cpp
std::shared_ptr< MeshLine< 3 > > line;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000