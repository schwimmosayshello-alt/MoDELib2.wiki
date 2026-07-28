---
title: model::DDtraitsIO

---

# model::DDtraitsIO






`#include <DDtraitsIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[SimulationType](Classes/structmodel_1_1_d_dtraits_i_o.md#enum-simulationtype)** { FINITE_NO_FEM =0, FINITE_FEM =1, PERIODIC_IMAGES =2, PERIODIC_FEM =3} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md#function-ddtraitsio)**(const [std::string](Files/triangle_8cpp.md#variable-string) & folderName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[simulationFolder](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-simulationfolder)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[inputFilesFolder](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-inputfilesfolder)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[evlFolder](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-evlfolder)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[auxFolder](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-auxfolder)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[fFolder](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-ffolder)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[dcFile](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-dcfile)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[fFile](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-ffile)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[flabFile](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-flabfile)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[polyFile](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-polyfile)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[materialFile](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-materialfile)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[microstructureFile](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-microstructurefile)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[meshFile](Classes/structmodel_1_1_d_dtraits_i_o.md#variable-meshfile)**  |

## Public Types Documentation

### enum SimulationType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| FINITE_NO_FEM | =0|   |
| FINITE_FEM | =1|   |
| PERIODIC_IMAGES | =2|   |
| PERIODIC_FEM | =3|   |




## Public Functions Documentation

### function DDtraitsIO

```cpp
DDtraitsIO(
    const std::string & folderName
)
```


## Public Attributes Documentation

### variable simulationFolder

```cpp
const std::string simulationFolder;
```


### variable inputFilesFolder

```cpp
const std::string inputFilesFolder;
```


### variable evlFolder

```cpp
const std::string evlFolder;
```


### variable auxFolder

```cpp
const std::string auxFolder;
```


### variable fFolder

```cpp
const std::string fFolder;
```


### variable dcFile

```cpp
const std::string dcFile;
```


### variable fFile

```cpp
const std::string fFile;
```


### variable flabFile

```cpp
const std::string flabFile;
```


### variable polyFile

```cpp
const std::string polyFile;
```


### variable materialFile

```cpp
const std::string materialFile;
```


### variable microstructureFile

```cpp
const std::string microstructureFile;
```


### variable meshFile

```cpp
const std::string meshFile;
```


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000