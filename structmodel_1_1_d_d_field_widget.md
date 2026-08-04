---

![Diagram](images/structmodel_1_1_d_d_field_widget__inherit__graph.jpg)
title: model::DDFieldWidget

---

# model::DDFieldWidget






`#include <DDFieldWidget.h>`

Inherits from QWidget

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< 3 >::[ElementType](structmodel_1_1_d_d_field_widget#typedef-elementtype) | **[ElementType](structmodel_1_1_d_d_field_widget#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_d_d_field_widget#typedef-vectordim)**  |

## Public Slots

|                | Name           |
| -------------- | -------------- |
| void | **[compute](structmodel_1_1_d_d_field_widget#slot-compute)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDFieldWidget](structmodel_1_1_d_d_field_widget#function-ddfieldwidget)**(vtkGenericOpenGLRenderWindow *const renWin_in, vtkRenderer *const renderer_in, const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & defectiveCrystal_in) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| QGridLayout * | **[mainLayout](structmodel_1_1_d_d_field_widget#variable-mainlayout)**  |
| QLabel * | **[boxLabel](structmodel_1_1_d_d_field_widget#variable-boxlabel)**  |
| QSpinBox * | **[spinBox](structmodel_1_1_d_d_field_widget#variable-spinbox)**  |
| QGroupBox * | **[groupBox](structmodel_1_1_d_d_field_widget#variable-groupbox)**  |
| QLabel * | **[linesBoxLabel](structmodel_1_1_d_d_field_widget#variable-linesboxlabel)**  |
| QSpinBox * | **[linesSpinBox](structmodel_1_1_d_d_field_widget#variable-linesspinbox)**  |
| QGroupBox * | **[linesGroupBox](structmodel_1_1_d_d_field_widget#variable-linesgroupbox)**  |
| QPushButton * | **[computeButton](structmodel_1_1_d_d_field_widget#variable-computebutton)**  |
| QComboBox * | **[fieldComboBox](structmodel_1_1_d_d_field_widget#variable-fieldcombobox)**  |
| [std::vector](infinite_displacement_8m#function-vector)< QCheckBox * > | **[microstructuresCheck](structmodel_1_1_d_d_field_widget#variable-microstructurescheck)**  |
| QGroupBox * | **[customScaleBox](structmodel_1_1_d_d_field_widget#variable-customscalebox)**  |
| QLineEdit * | **[minScale](structmodel_1_1_d_d_field_widget#variable-minscale)**  |
| QLineEdit * | **[maxScale](structmodel_1_1_d_d_field_widget#variable-maxscale)**  |
| QGroupBox * | **[scaleBarBox](structmodel_1_1_d_d_field_widget#variable-scalebarbox)**  |
| vtkSmartPointer< vtkLookupTable > | **[lut](structmodel_1_1_d_d_field_widget#variable-lut)**  |
| vtkSmartPointer< vtkScalarBarActor > | **[scalarBar](structmodel_1_1_d_d_field_widget#variable-scalarbar)**  |
| vtkGenericOpenGLRenderWindow *const | **[renWin](structmodel_1_1_d_d_field_widget#variable-renwin)**  |
| vtkRenderer *const | **[renderer](structmodel_1_1_d_d_field_widget#variable-renderer)**  |
| const [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > & | **[defectiveCrystal](structmodel_1_1_d_d_field_widget#variable-defectivecrystal)**  |

## Public Types Documentation

### typedef ElementType

```cpp
typedef MicrostructureBase<3>::ElementType model::DDFieldWidget::ElementType;
```


### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,3,1> model::DDFieldWidget::VectorDim;
```


## Public Slots Documentation

### slot compute

```cpp
void compute()
```


## Public Functions Documentation

### function DDFieldWidget

```cpp
DDFieldWidget(
    vtkGenericOpenGLRenderWindow *const renWin_in,
    vtkRenderer *const renderer_in,
    const DefectiveCrystal< 3 > & defectiveCrystal_in
)
```


## Public Attributes Documentation

### variable mainLayout

```cpp
QGridLayout * mainLayout;
```


### variable boxLabel

```cpp
QLabel * boxLabel;
```


### variable spinBox

```cpp
QSpinBox * spinBox;
```


### variable groupBox

```cpp
QGroupBox * groupBox;
```


### variable linesBoxLabel

```cpp
QLabel * linesBoxLabel;
```


### variable linesSpinBox

```cpp
QSpinBox * linesSpinBox;
```


### variable linesGroupBox

```cpp
QGroupBox * linesGroupBox;
```


### variable computeButton

```cpp
QPushButton * computeButton;
```


### variable fieldComboBox

```cpp
QComboBox * fieldComboBox;
```


### variable microstructuresCheck

```cpp
std::vector< QCheckBox * > microstructuresCheck;
```


### variable customScaleBox

```cpp
QGroupBox * customScaleBox;
```


### variable minScale

```cpp
QLineEdit * minScale;
```


### variable maxScale

```cpp
QLineEdit * maxScale;
```


### variable scaleBarBox

```cpp
QGroupBox * scaleBarBox;
```


### variable lut

```cpp
vtkSmartPointer< vtkLookupTable > lut;
```


### variable scalarBar

```cpp
vtkSmartPointer< vtkScalarBarActor > scalarBar;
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


-------------------------------

Updated on 2026-08-04 at 20:05:21 +0000
