---
title: model::DefectiveCrystalParameters

---

# model::DefectiveCrystalParameters






`#include <DefectiveCrystalParameters.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[manageRestart](Classes/structmodel_1_1_defective_crystal_parameters.md#function-managerestart)**() |
| | **[DefectiveCrystalParameters](Classes/structmodel_1_1_defective_crystal_parameters.md#function-defectivecrystalparameters)**(const [std::string](Files/triangle_8cpp.md#variable-string) & folderName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) | **[traitsIO](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-traitsio)**  |
| const int | **[useFEM](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-usefem)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[physics](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-physics)**  |
| const long int | **[Nsteps](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-nsteps)**  |
| const int | **[maxResolveSteps](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-maxresolvesteps)**  |
| const std::set< int > | **[periodicFaceIDs](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-periodicfaceids)**  |
| const double | **[dtMax](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-dtmax)**  |
| const int | **[outputFrequency](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-outputfrequency)**  |
| const bool | **[outputBinary](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-outputbinary)**  |
| long int | **[runID](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-runid)**  |
| double | **[totalTime](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-totaltime)**  |
| double | **[dt](Classes/structmodel_1_1_defective_crystal_parameters.md#variable-dt)**  |

## Public Functions Documentation

### function manageRestart

```cpp
void manageRestart()
```


### function DefectiveCrystalParameters

```cpp
DefectiveCrystalParameters(
    const std::string & folderName
)
```


## Public Attributes Documentation

### variable traitsIO

```cpp
const DDtraitsIO traitsIO;
```


### variable useFEM

```cpp
const int useFEM;
```


### variable physics

```cpp
const std::string physics;
```


### variable Nsteps

```cpp
const long int Nsteps;
```


### variable maxResolveSteps

```cpp
const int maxResolveSteps;
```


### variable periodicFaceIDs

```cpp
const std::set< int > periodicFaceIDs;
```


### variable dtMax

```cpp
const double dtMax;
```


### variable outputFrequency

```cpp
const int outputFrequency;
```


### variable outputBinary

```cpp
const bool outputBinary;
```


### variable runID

```cpp
long int runID;
```


### variable totalTime

```cpp
double totalTime;
```


### variable dt

```cpp
double dt;
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000