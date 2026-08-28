---

![Diagram](images/structmodel_1_1_d_dtraits_i_o__coll__graph.jpg)
title: model::DDtraitsIO

---

# model::DDtraitsIO






`#include <DDtraitsIO.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[SimulationType](structmodel_1_1_d_dtraits_i_o#enum-simulationtype)** { FINITE_NO_FEM =0, FINITE_FEM =1, PERIODIC_IMAGES =2, PERIODIC_FEM =3} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDtraitsIO](structmodel_1_1_d_dtraits_i_o#function-ddtraitsio)**(const [std::string](triangle_8cpp#variable-string) & folderName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[simulationFolder](structmodel_1_1_d_dtraits_i_o#variable-simulationfolder)**  |
| const [std::string](triangle_8cpp#variable-string) | **[inputFilesFolder](structmodel_1_1_d_dtraits_i_o#variable-inputfilesfolder)**  |
| const [std::string](triangle_8cpp#variable-string) | **[evlFolder](structmodel_1_1_d_dtraits_i_o#variable-evlfolder)**  |
| const [std::string](triangle_8cpp#variable-string) | **[auxFolder](structmodel_1_1_d_dtraits_i_o#variable-auxfolder)**  |
| const [std::string](triangle_8cpp#variable-string) | **[fFolder](structmodel_1_1_d_dtraits_i_o#variable-ffolder)**  |
| const [std::string](triangle_8cpp#variable-string) | **[dcFile](structmodel_1_1_d_dtraits_i_o#variable-dcfile)**  |
| const [std::string](triangle_8cpp#variable-string) | **[fFile](structmodel_1_1_d_dtraits_i_o#variable-ffile)**  |
| const [std::string](triangle_8cpp#variable-string) | **[flabFile](structmodel_1_1_d_dtraits_i_o#variable-flabfile)**  |
| const [std::string](triangle_8cpp#variable-string) | **[polyFile](structmodel_1_1_d_dtraits_i_o#variable-polyfile)**  |
| const [std::string](triangle_8cpp#variable-string) | **[materialFile](structmodel_1_1_d_dtraits_i_o#variable-materialfile)**  |
| const [std::string](triangle_8cpp#variable-string) | **[microstructureFile](structmodel_1_1_d_dtraits_i_o#variable-microstructurefile)**  |
| const [std::string](triangle_8cpp#variable-string) | **[meshFile](structmodel_1_1_d_dtraits_i_o#variable-meshfile)**  |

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

Updated on 2026-08-28 at 17:55:27 +0000
