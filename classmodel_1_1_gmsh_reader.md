---
title: model::GmshReader

---

# model::GmshReader






`#include <GmshReader.h>`

Inherits from std::map< size_t, Eigen::Vector3d >, std::map< size_t, GmshElement >, std::map< int, GmshPhysicalName >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GmshReader](Classes/classmodel_1_1_gmsh_reader.md#function-gmshreader)**(const [std::string](Files/triangle_8cpp.md#variable-string) & meshFileName) |
| | **[GmshReader](Classes/classmodel_1_1_gmsh_reader.md#function-gmshreader)**(const [std::string](Files/triangle_8cpp.md#variable-string) & meshFileName, const Eigen::Matrix< double, 3, 3 > & A, const Eigen::Matrix< double, 3, 1 > & x0) |
| const std::map< size_t, Eigen::Vector3d > & | **[nodes](Classes/classmodel_1_1_gmsh_reader.md#function-nodes)**() const |
| std::map< size_t, Eigen::Vector3d > & | **[nodes](Classes/classmodel_1_1_gmsh_reader.md#function-nodes)**() |
| const std::map< size_t, [GmshElement](Classes/structmodel_1_1_gmsh_element.md) > & | **[elements](Classes/classmodel_1_1_gmsh_reader.md#function-elements)**() const |
| std::map< size_t, [GmshElement](Classes/structmodel_1_1_gmsh_element.md) > & | **[elements](Classes/classmodel_1_1_gmsh_reader.md#function-elements)**() |
| std::map< int, [GmshPhysicalName](Classes/structmodel_1_1_gmsh_physical_name.md) > & | **[physicalNames](Classes/classmodel_1_1_gmsh_reader.md#function-physicalnames)**() |
| const std::map< int, [GmshPhysicalName](Classes/structmodel_1_1_gmsh_physical_name.md) > & | **[physicalNames](Classes/classmodel_1_1_gmsh_reader.md#function-physicalnames)**() const |
| void | **[readVersion2](Classes/classmodel_1_1_gmsh_reader.md#function-readversion2)**(std::ifstream & meshFile, const Eigen::Matrix< double, 3, 3 > & A, const Eigen::Matrix< double, 3, 1 > & x0) |
| void | **[read](Classes/classmodel_1_1_gmsh_reader.md#function-read)**(const [std::string](Files/triangle_8cpp.md#variable-string) & meshFileName, const Eigen::Matrix< double, 3, 3 > & A, const Eigen::Matrix< double, 3, 1 > & x0) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::map< int, [std::string](Files/triangle_8cpp.md#variable-string) > | **[elementTypes](Classes/classmodel_1_1_gmsh_reader.md#variable-elementtypes)**  |
| float | **[version](Classes/classmodel_1_1_gmsh_reader.md#variable-version)**  |
| int | **[format](Classes/classmodel_1_1_gmsh_reader.md#variable-format)**  |
| int | **[size](Classes/classmodel_1_1_gmsh_reader.md#variable-size)**  |
| int | **[numberPhysicalNames](Classes/classmodel_1_1_gmsh_reader.md#variable-numberphysicalnames)**  |
| int | **[numberNodes](Classes/classmodel_1_1_gmsh_reader.md#variable-numbernodes)**  |
| int | **[numberElements](Classes/classmodel_1_1_gmsh_reader.md#variable-numberelements)**  |
| std::map< int, size_t > | **[numberElementsByType](Classes/classmodel_1_1_gmsh_reader.md#variable-numberelementsbytype)**  |

## Public Functions Documentation

### function GmshReader

```cpp
GmshReader(
    const std::string & meshFileName
)
```


### function GmshReader

```cpp
GmshReader(
    const std::string & meshFileName,
    const Eigen::Matrix< double, 3, 3 > & A,
    const Eigen::Matrix< double, 3, 1 > & x0
)
```


### function nodes

```cpp
const std::map< size_t, Eigen::Vector3d > & nodes() const
```


### function nodes

```cpp
std::map< size_t, Eigen::Vector3d > & nodes()
```


### function elements

```cpp
const std::map< size_t, GmshElement > & elements() const
```


### function elements

```cpp
std::map< size_t, GmshElement > & elements()
```


### function physicalNames

```cpp
std::map< int, GmshPhysicalName > & physicalNames()
```


### function physicalNames

```cpp
const std::map< int, GmshPhysicalName > & physicalNames() const
```


### function readVersion2

```cpp
void readVersion2(
    std::ifstream & meshFile,
    const Eigen::Matrix< double, 3, 3 > & A,
    const Eigen::Matrix< double, 3, 1 > & x0
)
```


### function read

```cpp
void read(
    const std::string & meshFileName,
    const Eigen::Matrix< double, 3, 3 > & A,
    const Eigen::Matrix< double, 3, 1 > & x0
)
```


## Public Attributes Documentation

### variable elementTypes

```cpp
const std::map< int, std::string > elementTypes;
```


### variable version

```cpp
float version;
```


### variable format

```cpp
int format;
```


### variable size

```cpp
int size;
```


### variable numberPhysicalNames

```cpp
int numberPhysicalNames;
```


### variable numberNodes

```cpp
int numberNodes;
```


### variable numberElements

```cpp
int numberElements;
```


### variable numberElementsByType

```cpp
std::map< int, size_t > numberElementsByType;
```


-------------------------------

Updated on 2026-07-19 at 19:11:58 +0000