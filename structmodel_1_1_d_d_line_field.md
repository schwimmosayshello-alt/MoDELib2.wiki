---

![Diagram](images/structmodel_1_1_d_d_line_field__inherit__graph.jpg)
title: model::DDLineField

---

# model::DDLineField






`#include <DDFieldWidget.h>`

Inherits from QWidget, std::deque< FieldDataPnt >, std::deque< double >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< 3 >::[ElementType](structmodel_1_1_d_d_line_field#typedef-elementtype) | **[ElementType](structmodel_1_1_d_d_line_field#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_d_d_line_field#typedef-vectordim)**  |

## Public Slots

|                | Name           |
| -------------- | -------------- |
| void | **[resetLine](structmodel_1_1_d_d_line_field#slot-resetline)**() |
| void | **[modify](structmodel_1_1_d_d_line_field#slot-modify)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDLineField](structmodel_1_1_d_d_line_field#function-ddlinefield)**(vtkGenericOpenGLRenderWindow *const renWin_in, vtkRenderer *const renderer_in, const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal_in) |
| | **[~DDLineField](structmodel_1_1_d_d_line_field#function-~ddlinefield)**() |
| const std::deque< [FieldDataPnt](structmodel_1_1_field_data_pnt) > & | **[dataPnts](structmodel_1_1_d_d_line_field#function-datapnts)**() const |
| std::deque< [FieldDataPnt](structmodel_1_1_field_data_pnt) > & | **[dataPnts](structmodel_1_1_d_d_line_field#function-datapnts)**() |
| const std::deque< double > & | **[abscissa](structmodel_1_1_d_d_line_field#function-abscissa)**() const |
| std::deque< double > & | **[abscissa](structmodel_1_1_d_d_line_field#function-abscissa)**() |
| void | **[compute](structmodel_1_1_d_d_line_field#function-compute)**(const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & ) |
| void | **[plotField](structmodel_1_1_d_d_line_field#function-plotfield)**(const int & valID, const [std::vector](infinite_displacement_8m#function-vector)< QCheckBox * > & microstructuresCheck, const QComboBox *const fieldComboBox) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| QGridLayout * | **[mainLayout](structmodel_1_1_d_d_line_field#variable-mainlayout)**  |
| QGroupBox * | **[groupBox](structmodel_1_1_d_d_line_field#variable-groupbox)**  |
| QLineEdit * | **[posEdit](structmodel_1_1_d_d_line_field#variable-posedit)**  |
| QLineEdit * | **[directionEdit](structmodel_1_1_d_d_line_field#variable-directionedit)**  |
| QLineEdit * | **[numPoinEdit](structmodel_1_1_d_d_line_field#variable-numpoinedit)**  |
| vtkGenericOpenGLRenderWindow *const | **[renWin](structmodel_1_1_d_d_line_field#variable-renwin)**  |
| vtkRenderer *const | **[renderer](structmodel_1_1_d_d_line_field#variable-renderer)**  |
| vtkSmartPointer< vtkChartXY > | **[chart](structmodel_1_1_d_d_line_field#variable-chart)**  |
| vtkSmartPointer< vtkContextScene > | **[chartScene](structmodel_1_1_d_d_line_field#variable-chartscene)**  |
| vtkSmartPointer< vtkContextActor > | **[chartActor](structmodel_1_1_d_d_line_field#variable-chartactor)**  |
| vtkSmartPointer< vtkTable > | **[table](structmodel_1_1_d_d_line_field#variable-table)**  |
| vtkSmartPointer< vtkNamedColors > | **[colors](structmodel_1_1_d_d_line_field#variable-colors)**  |
| vtkPlot * | **[points](structmodel_1_1_d_d_line_field#variable-points)**  |
| vtkSmartPointer< vtkLineSource > | **[lineSource](structmodel_1_1_d_d_line_field#variable-linesource)**  |
| vtkSmartPointer< vtkPolyDataMapper > | **[lineMapper](structmodel_1_1_d_d_line_field#variable-linemapper)**  |
| vtkSmartPointer< vtkActor > | **[lineActor](structmodel_1_1_d_d_line_field#variable-lineactor)**  |
| const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & | **[defectiveCrystal](structmodel_1_1_d_d_line_field#variable-defectivecrystal)**  |
| std::shared_ptr< [MeshLine](structmodel_1_1_mesh_line)< 3 > > | **[line](structmodel_1_1_d_d_line_field#variable-line)**  |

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

Updated on 2026-08-28 at 17:55:27 +0000
