---
title: model::DDFieldWidget

---

# model::DDFieldWidget






`#include <DDFieldWidget.h>`

Inherits from QWidget

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< 3 >::[ElementType](Classes/structmodel_1_1_d_d_field_widget.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_d_d_field_widget.md#typedef-elementtype)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_d_d_field_widget.md#typedef-vectordim)**  |

## Public Slots

|                | Name           |
| -------------- | -------------- |
| void | **[compute](Classes/structmodel_1_1_d_d_field_widget.md#slot-compute)**() |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDFieldWidget](Classes/structmodel_1_1_d_d_field_widget.md#function-ddfieldwidget)**(vtkGenericOpenGLRenderWindow *const renWin_in, vtkRenderer *const renderer_in, const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & defectiveCrystal_in) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| QGridLayout * | **[mainLayout](Classes/structmodel_1_1_d_d_field_widget.md#variable-mainlayout)**  |
| QLabel * | **[boxLabel](Classes/structmodel_1_1_d_d_field_widget.md#variable-boxlabel)**  |
| QSpinBox * | **[spinBox](Classes/structmodel_1_1_d_d_field_widget.md#variable-spinbox)**  |
| QGroupBox * | **[groupBox](Classes/structmodel_1_1_d_d_field_widget.md#variable-groupbox)**  |
| QLabel * | **[linesBoxLabel](Classes/structmodel_1_1_d_d_field_widget.md#variable-linesboxlabel)**  |
| QSpinBox * | **[linesSpinBox](Classes/structmodel_1_1_d_d_field_widget.md#variable-linesspinbox)**  |
| QGroupBox * | **[linesGroupBox](Classes/structmodel_1_1_d_d_field_widget.md#variable-linesgroupbox)**  |
| QPushButton * | **[computeButton](Classes/structmodel_1_1_d_d_field_widget.md#variable-computebutton)**  |
| QComboBox * | **[fieldComboBox](Classes/structmodel_1_1_d_d_field_widget.md#variable-fieldcombobox)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< QCheckBox * > | **[microstructuresCheck](Classes/structmodel_1_1_d_d_field_widget.md#variable-microstructurescheck)**  |
| QGroupBox * | **[customScaleBox](Classes/structmodel_1_1_d_d_field_widget.md#variable-customscalebox)**  |
| QLineEdit * | **[minScale](Classes/structmodel_1_1_d_d_field_widget.md#variable-minscale)**  |
| QLineEdit * | **[maxScale](Classes/structmodel_1_1_d_d_field_widget.md#variable-maxscale)**  |
| QGroupBox * | **[scaleBarBox](Classes/structmodel_1_1_d_d_field_widget.md#variable-scalebarbox)**  |
| vtkSmartPointer< vtkLookupTable > | **[lut](Classes/structmodel_1_1_d_d_field_widget.md#variable-lut)**  |
| vtkSmartPointer< vtkScalarBarActor > | **[scalarBar](Classes/structmodel_1_1_d_d_field_widget.md#variable-scalarbar)**  |
| vtkGenericOpenGLRenderWindow *const | **[renWin](Classes/structmodel_1_1_d_d_field_widget.md#variable-renwin)**  |
| vtkRenderer *const | **[renderer](Classes/structmodel_1_1_d_d_field_widget.md#variable-renderer)**  |
| const [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > & | **[defectiveCrystal](Classes/structmodel_1_1_d_d_field_widget.md#variable-defectivecrystal)**  |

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

Updated on 2026-07-21 at 18:38:11 +0000