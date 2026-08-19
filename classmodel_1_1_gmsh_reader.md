---

![Diagram](images/classmodel_1_1_gmsh_reader__inherit__graph.jpg)
title: model::GmshReader

---

# model::GmshReader






`#include <GmshReader.h>`

Inherits from std::map< size_t, Eigen::Vector3d >, std::map< size_t, GmshElement >, std::map< int, GmshPhysicalName >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GmshReader](classmodel_1_1_gmsh_reader#function-gmshreader)**(const [std::string](triangle_8cpp#variable-string) & meshFileName) |
| | **[GmshReader](classmodel_1_1_gmsh_reader#function-gmshreader)**(const [std::string](triangle_8cpp#variable-string) & meshFileName, const Eigen::Matrix< double, 3, 3 > & A, const Eigen::Matrix< double, 3, 1 > & x0) |
| const std::map< size_t, Eigen::Vector3d > & | **[nodes](classmodel_1_1_gmsh_reader#function-nodes)**() const |
| std::map< size_t, Eigen::Vector3d > & | **[nodes](classmodel_1_1_gmsh_reader#function-nodes)**() |
| const std::map< size_t, [GmshElement](structmodel_1_1_gmsh_element) > & | **[elements](classmodel_1_1_gmsh_reader#function-elements)**() const |
| std::map< size_t, [GmshElement](structmodel_1_1_gmsh_element) > & | **[elements](classmodel_1_1_gmsh_reader#function-elements)**() |
| std::map< int, [GmshPhysicalName](structmodel_1_1_gmsh_physical_name) > & | **[physicalNames](classmodel_1_1_gmsh_reader#function-physicalnames)**() |
| const std::map< int, [GmshPhysicalName](structmodel_1_1_gmsh_physical_name) > & | **[physicalNames](classmodel_1_1_gmsh_reader#function-physicalnames)**() const |
| void | **[readVersion2](classmodel_1_1_gmsh_reader#function-readversion2)**(std::ifstream & meshFile, const Eigen::Matrix< double, 3, 3 > & A, const Eigen::Matrix< double, 3, 1 > & x0) |
| void | **[read](classmodel_1_1_gmsh_reader#function-read)**(const [std::string](triangle_8cpp#variable-string) & meshFileName, const Eigen::Matrix< double, 3, 3 > & A, const Eigen::Matrix< double, 3, 1 > & x0) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::map< int, [std::string](triangle_8cpp#variable-string) > | **[elementTypes](classmodel_1_1_gmsh_reader#variable-elementtypes)**  |
| float | **[version](classmodel_1_1_gmsh_reader#variable-version)**  |
| int | **[format](classmodel_1_1_gmsh_reader#variable-format)**  |
| int | **[size](classmodel_1_1_gmsh_reader#variable-size)**  |
| int | **[numberPhysicalNames](classmodel_1_1_gmsh_reader#variable-numberphysicalnames)**  |
| int | **[numberNodes](classmodel_1_1_gmsh_reader#variable-numbernodes)**  |
| int | **[numberElements](classmodel_1_1_gmsh_reader#variable-numberelements)**  |
| std::map< int, size_t > | **[numberElementsByType](classmodel_1_1_gmsh_reader#variable-numberelementsbytype)**  |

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

Updated on 2026-08-19 at 15:33:35 +0000
