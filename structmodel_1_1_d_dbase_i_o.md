---
title: model::DDbaseIO

---

# model::DDbaseIO






`#include <DDbaseIO.h>`

Inherited by [model::DDauxIO< 3 >](Classes/structmodel_1_1_d_daux_i_o.md), [model::DDconfigIO< 3 >](Classes/classmodel_1_1_d_dconfig_i_o.md), [model::DDauxIO< dim >](Classes/structmodel_1_1_d_daux_i_o.md), [model::DDconfigIO< dim >](Classes/classmodel_1_1_d_dconfig_i_o.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDbaseIO](Classes/structmodel_1_1_d_dbase_i_o.md#function-ddbaseio)**(const [std::string](Files/triangle_8cpp.md#variable-string) & outFolderName_in, const [std::string](Files/triangle_8cpp.md#variable-string) & fileNamePrefix_in, const [std::string](Files/triangle_8cpp.md#variable-string) & outFolderSuffix_in ="") |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getBinFilename](Classes/structmodel_1_1_d_dbase_i_o.md#function-getbinfilename)**(const size_t & runID) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getTxtFilename](Classes/structmodel_1_1_d_dbase_i_o.md#function-gettxtfilename)**(const size_t & runID) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getTxtSegmentFilename](Classes/structmodel_1_1_d_dbase_i_o.md#function-gettxtsegmentfilename)**(const size_t & runID) |
| bool | **[isBinGood](Classes/structmodel_1_1_d_dbase_i_o.md#function-isbingood)**(const size_t & frameID) |
| bool | **[isTxtGood](Classes/structmodel_1_1_d_dbase_i_o.md#function-istxtgood)**(const size_t & frameID) |
| template <typename T \> <br>void | **[binWrite](Classes/structmodel_1_1_d_dbase_i_o.md#function-binwrite)**(std::ofstream & of, const T & o) |
| template <typename T \> <br>void | **[binRead](Classes/structmodel_1_1_d_dbase_i_o.md#function-binread)**(std::ifstream & file, T *& memblock, const size_t & arraySize) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[outFolderName](Classes/structmodel_1_1_d_dbase_i_o.md#variable-outfoldername)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[fileNamePrefix](Classes/structmodel_1_1_d_dbase_i_o.md#variable-filenameprefix)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[outFolderSuffix](Classes/structmodel_1_1_d_dbase_i_o.md#variable-outfoldersuffix)**  |

## Public Functions Documentation

### function DDbaseIO

```cpp
DDbaseIO(
    const std::string & outFolderName_in,
    const std::string & fileNamePrefix_in,
    const std::string & outFolderSuffix_in =""
)
```


### function getBinFilename

```cpp
std::string getBinFilename(
    const size_t & runID
)
```


### function getTxtFilename

```cpp
std::string getTxtFilename(
    const size_t & runID
)
```


### function getTxtSegmentFilename

```cpp
std::string getTxtSegmentFilename(
    const size_t & runID
)
```


### function isBinGood

```cpp
bool isBinGood(
    const size_t & frameID
)
```


### function isTxtGood

```cpp
bool isTxtGood(
    const size_t & frameID
)
```


### function binWrite

```cpp
template <typename T >
static inline void binWrite(
    std::ofstream & of,
    const T & o
)
```


### function binRead

```cpp
template <typename T >
static inline void binRead(
    std::ifstream & file,
    T *& memblock,
    const size_t & arraySize
)
```


## Public Attributes Documentation

### variable outFolderName

```cpp
const std::string outFolderName;
```


### variable fileNamePrefix

```cpp
const std::string fileNamePrefix;
```


### variable outFolderSuffix

```cpp
const std::string outFolderSuffix;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000