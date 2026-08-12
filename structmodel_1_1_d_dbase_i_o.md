---

![Diagram](images/structmodel_1_1_d_dbase_i_o__inherit__graph.jpg)
title: model::DDbaseIO

---

# model::DDbaseIO






`#include <DDbaseIO.h>`

Inherited by [model::DDauxIO< 3 >](structmodel_1_1_d_daux_i_o), [model::DDconfigIO< 3 >](classmodel_1_1_d_dconfig_i_o), [model::DDauxIO< dim >](structmodel_1_1_d_daux_i_o), [model::DDconfigIO< dim >](classmodel_1_1_d_dconfig_i_o)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDbaseIO](structmodel_1_1_d_dbase_i_o#function-ddbaseio)**(const [std::string](triangle_8cpp#variable-string) & outFolderName_in, const [std::string](triangle_8cpp#variable-string) & fileNamePrefix_in, const [std::string](triangle_8cpp#variable-string) & outFolderSuffix_in ="") |
| [std::string](triangle_8cpp#variable-string) | **[getBinFilename](structmodel_1_1_d_dbase_i_o#function-getbinfilename)**(const size_t & runID) |
| [std::string](triangle_8cpp#variable-string) | **[getTxtFilename](structmodel_1_1_d_dbase_i_o#function-gettxtfilename)**(const size_t & runID) |
| [std::string](triangle_8cpp#variable-string) | **[getTxtSegmentFilename](structmodel_1_1_d_dbase_i_o#function-gettxtsegmentfilename)**(const size_t & runID) |
| bool | **[isBinGood](structmodel_1_1_d_dbase_i_o#function-isbingood)**(const size_t & frameID) |
| bool | **[isTxtGood](structmodel_1_1_d_dbase_i_o#function-istxtgood)**(const size_t & frameID) |
| template <typename T \> <br>void | **[binWrite](structmodel_1_1_d_dbase_i_o#function-binwrite)**(std::ofstream & of, const T & o) |
| template <typename T \> <br>void | **[binRead](structmodel_1_1_d_dbase_i_o#function-binread)**(std::ifstream & file, T *& memblock, const size_t & arraySize) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[outFolderName](structmodel_1_1_d_dbase_i_o#variable-outfoldername)**  |
| const [std::string](triangle_8cpp#variable-string) | **[fileNamePrefix](structmodel_1_1_d_dbase_i_o#variable-filenameprefix)**  |
| const [std::string](triangle_8cpp#variable-string) | **[outFolderSuffix](structmodel_1_1_d_dbase_i_o#variable-outfoldersuffix)**  |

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

Updated on 2026-08-12 at 16:23:39 +0000
