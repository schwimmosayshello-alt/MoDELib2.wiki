---

![Diagram](images/structmodel_1_1_chart_actor__inherit__graph.jpg)
title: model::ChartActor

---

# model::ChartActor






`#include <ChartActor.h>`

Inherits from QWidget

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ChartActor](structmodel_1_1_chart_actor#function-chartactor)**(const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & traitsIO_in, vtkSmartPointer< vtkGenericOpenGLRenderWindow > renderWindow_in, vtkRenderer *const renderer_in) |
| void | **[updateConfiguration](structmodel_1_1_chart_actor#function-updateconfiguration)**(const size_t & frameID) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & | **[traitsIO](structmodel_1_1_chart_actor#variable-traitsio)**  |
| QGridLayout * | **[mainLayout](structmodel_1_1_chart_actor#variable-mainlayout)**  |
| QCheckBox * | **[showChart](structmodel_1_1_chart_actor#variable-showchart)**  |
| QPushButton * | **[chartUpdate](structmodel_1_1_chart_actor#variable-chartupdate)**  |
| QComboBox * | **[xComboBox](structmodel_1_1_chart_actor#variable-xcombobox)**  |
| QComboBox * | **[yComboBox](structmodel_1_1_chart_actor#variable-ycombobox)**  |
| QCheckBox * | **[xAxisLog](structmodel_1_1_chart_actor#variable-xaxislog)**  |
| QCheckBox * | **[yAxisLog](structmodel_1_1_chart_actor#variable-yaxislog)**  |
| QGroupBox * | **[customScaleBoxX](structmodel_1_1_chart_actor#variable-customscaleboxx)**  |
| QLineEdit * | **[minScaleX](structmodel_1_1_chart_actor#variable-minscalex)**  |
| QLineEdit * | **[maxScaleX](structmodel_1_1_chart_actor#variable-maxscalex)**  |
| QGroupBox * | **[customScaleBoxY](structmodel_1_1_chart_actor#variable-customscaleboxy)**  |
| QLineEdit * | **[minScaleY](structmodel_1_1_chart_actor#variable-minscaley)**  |
| QLineEdit * | **[maxScaleY](structmodel_1_1_chart_actor#variable-maxscaley)**  |
| vtkSmartPointer< vtkGenericOpenGLRenderWindow > | **[renderWindow](structmodel_1_1_chart_actor#variable-renderwindow)**  |
| vtkRenderer *const | **[renderer](structmodel_1_1_chart_actor#variable-renderer)**  |
| vtkSmartPointer< vtkChartXY > | **[chart](structmodel_1_1_chart_actor#variable-chart)**  |
| vtkSmartPointer< vtkContextScene > | **[chartScene](structmodel_1_1_chart_actor#variable-chartscene)**  |
| vtkSmartPointer< vtkContextActor > | **[chartActor](structmodel_1_1_chart_actor#variable-chartactor)**  |
| vtkSmartPointer< vtkTable > | **[table](structmodel_1_1_chart_actor#variable-table)**  |
| vtkSmartPointer< vtkTable > | **[currentTable](structmodel_1_1_chart_actor#variable-currenttable)**  |
| vtkSmartPointer< vtkNamedColors > | **[colors](structmodel_1_1_chart_actor#variable-colors)**  |
| vtkPlot * | **[points](structmodel_1_1_chart_actor#variable-points)**  |
| vtkPlot * | **[currentPoints](structmodel_1_1_chart_actor#variable-currentpoints)**  |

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

Updated on 2026-10-02 at 16:59:03 +0000
