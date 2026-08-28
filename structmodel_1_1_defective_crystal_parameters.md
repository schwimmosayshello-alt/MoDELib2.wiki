---

![Diagram](images/structmodel_1_1_defective_crystal_parameters__coll__graph.jpg)
title: model::DefectiveCrystalParameters

---

# model::DefectiveCrystalParameters






`#include <DefectiveCrystalParameters.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[manageRestart](structmodel_1_1_defective_crystal_parameters#function-managerestart)**() |
| | **[DefectiveCrystalParameters](structmodel_1_1_defective_crystal_parameters#function-defectivecrystalparameters)**(const [std::string](triangle_8cpp#variable-string) & folderName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) | **[traitsIO](structmodel_1_1_defective_crystal_parameters#variable-traitsio)**  |
| const int | **[useFEM](structmodel_1_1_defective_crystal_parameters#variable-usefem)**  |
| const [std::string](triangle_8cpp#variable-string) | **[physics](structmodel_1_1_defective_crystal_parameters#variable-physics)**  |
| const long int | **[Nsteps](structmodel_1_1_defective_crystal_parameters#variable-nsteps)**  |
| const int | **[maxResolveSteps](structmodel_1_1_defective_crystal_parameters#variable-maxresolvesteps)**  |
| const std::set< int > | **[periodicFaceIDs](structmodel_1_1_defective_crystal_parameters#variable-periodicfaceids)**  |
| const double | **[dtMax](structmodel_1_1_defective_crystal_parameters#variable-dtmax)**  |
| const int | **[outputFrequency](structmodel_1_1_defective_crystal_parameters#variable-outputfrequency)**  |
| const bool | **[outputBinary](structmodel_1_1_defective_crystal_parameters#variable-outputbinary)**  |
| long int | **[runID](structmodel_1_1_defective_crystal_parameters#variable-runid)**  |
| double | **[totalTime](structmodel_1_1_defective_crystal_parameters#variable-totaltime)**  |
| double | **[dt](structmodel_1_1_defective_crystal_parameters#variable-dt)**  |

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

Updated on 2026-08-28 at 15:28:56 +0000
