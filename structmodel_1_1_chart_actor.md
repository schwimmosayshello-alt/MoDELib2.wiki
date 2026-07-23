---
title: model::ChartActor

---

# model::ChartActor






`#include <ChartActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ChartActor](Classes/structmodel_1_1_chart_actor.md#function-chartactor)**(const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & traitsIO_in, vtkSmartPointer< vtkGenericOpenGLRenderWindow > renderWindow_in, vtkRenderer *const renderer_in) |
| void | **[updateConfiguration](Classes/structmodel_1_1_chart_actor.md#function-updateconfiguration)**(const size_t & frameID) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & | **[traitsIO](Classes/structmodel_1_1_chart_actor.md#variable-traitsio)**  |
| QGridLayout * | **[mainLayout](Classes/structmodel_1_1_chart_actor.md#variable-mainlayout)**  |
| QCheckBox * | **[showChart](Classes/structmodel_1_1_chart_actor.md#variable-showchart)**  |
| QPushButton * | **[chartUpdate](Classes/structmodel_1_1_chart_actor.md#variable-chartupdate)**  |
| QComboBox * | **[xComboBox](Classes/structmodel_1_1_chart_actor.md#variable-xcombobox)**  |
| QComboBox * | **[yComboBox](Classes/structmodel_1_1_chart_actor.md#variable-ycombobox)**  |
| QCheckBox * | **[xAxisLog](Classes/structmodel_1_1_chart_actor.md#variable-xaxislog)**  |
| QCheckBox * | **[yAxisLog](Classes/structmodel_1_1_chart_actor.md#variable-yaxislog)**  |
| QGroupBox * | **[customScaleBoxX](Classes/structmodel_1_1_chart_actor.md#variable-customscaleboxx)**  |
| QLineEdit * | **[minScaleX](Classes/structmodel_1_1_chart_actor.md#variable-minscalex)**  |
| QLineEdit * | **[maxScaleX](Classes/structmodel_1_1_chart_actor.md#variable-maxscalex)**  |
| QGroupBox * | **[customScaleBoxY](Classes/structmodel_1_1_chart_actor.md#variable-customscaleboxy)**  |
| QLineEdit * | **[minScaleY](Classes/structmodel_1_1_chart_actor.md#variable-minscaley)**  |
| QLineEdit * | **[maxScaleY](Classes/structmodel_1_1_chart_actor.md#variable-maxscaley)**  |
| vtkSmartPointer< vtkGenericOpenGLRenderWindow > | **[renderWindow](Classes/structmodel_1_1_chart_actor.md#variable-renderwindow)**  |
| vtkRenderer *const | **[renderer](Classes/structmodel_1_1_chart_actor.md#variable-renderer)**  |
| vtkSmartPointer< vtkChartXY > | **[chart](Classes/structmodel_1_1_chart_actor.md#variable-chart)**  |
| vtkSmartPointer< vtkContextScene > | **[chartScene](Classes/structmodel_1_1_chart_actor.md#variable-chartscene)**  |
| vtkSmartPointer< vtkContextActor > | **[chartActor](Classes/structmodel_1_1_chart_actor.md#variable-chartactor)**  |
| vtkSmartPointer< vtkTable > | **[table](Classes/structmodel_1_1_chart_actor.md#variable-table)**  |
| vtkSmartPointer< vtkTable > | **[currentTable](Classes/structmodel_1_1_chart_actor.md#variable-currenttable)**  |
| vtkSmartPointer< vtkNamedColors > | **[colors](Classes/structmodel_1_1_chart_actor.md#variable-colors)**  |
| vtkPlot * | **[points](Classes/structmodel_1_1_chart_actor.md#variable-points)**  |
| vtkPlot * | **[currentPoints](Classes/structmodel_1_1_chart_actor.md#variable-currentpoints)**  |

## Public Functions Documentation

### function ChartActor

```cpp
ChartActor(
    const DDtraitsIO & traitsIO_in,
    vtkSmartPointer< vtkGenericOpenGLRenderWindow > renderWindow_in,
    vtkRenderer *const renderer_in
)
```


### function updateConfiguration

```cpp
void updateConfiguration(
    const size_t & frameID
)
```


## Public Attributes Documentation

### variable traitsIO

```cpp
const DDtraitsIO & traitsIO;
```


### variable mainLayout

```cpp
QGridLayout * mainLayout;
```


### variable showChart

```cpp
QCheckBox * showChart;
```


### variable chartUpdate

```cpp
QPushButton * chartUpdate;
```


### variable xComboBox

```cpp
QComboBox * xComboBox;
```


### variable yComboBox

```cpp
QComboBox * yComboBox;
```


### variable xAxisLog

```cpp
QCheckBox * xAxisLog;
```


### variable yAxisLog

```cpp
QCheckBox * yAxisLog;
```


### variable customScaleBoxX

```cpp
QGroupBox * customScaleBoxX;
```


### variable minScaleX

```cpp
QLineEdit * minScaleX;
```


### variable maxScaleX

```cpp
QLineEdit * maxScaleX;
```


### variable customScaleBoxY

```cpp
QGroupBox * customScaleBoxY;
```


### variable minScaleY

```cpp
QLineEdit * minScaleY;
```


### variable maxScaleY

```cpp
QLineEdit * maxScaleY;
```


### variable renderWindow

```cpp
vtkSmartPointer< vtkGenericOpenGLRenderWindow > renderWindow;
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


### variable currentTable

```cpp
vtkSmartPointer< vtkTable > currentTable;
```


### variable colors

```cpp
vtkSmartPointer< vtkNamedColors > colors;
```


### variable points

```cpp
vtkPlot * points;
```


### variable currentPoints

```cpp
vtkPlot * currentPoints;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000