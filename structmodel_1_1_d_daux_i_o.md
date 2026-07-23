---
title: model::DDauxIO

---

# model::DDauxIO



 [More...](#detailed-description)


`#include <DDauxIO.h>`

Inherits from [model::DDbaseIO](Classes/structmodel_1_1_d_dbase_i_o.md), std::vector< MeshNodeIO< dim > >, std::vector< PeriodicPlanePatchIO< dim > >, std::vector< DislocationQuadraturePointIO< dim > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_d_daux_i_o.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md#function-ddauxio)**(const [std::string](Files/triangle_8cpp.md#variable-string) & folderName) |
| void | **[clear](Classes/structmodel_1_1_d_daux_i_o.md#function-clear)**() |
| void | **[addPeriodicGlidePlane](Classes/structmodel_1_1_d_daux_i_o.md#function-addperiodicglideplane)**(const [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< dim > & pgp) |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [MeshNodeIO](Classes/structmodel_1_1_mesh_node_i_o.md)< dim > > & | **[meshNodes](Classes/structmodel_1_1_d_daux_i_o.md#function-meshnodes)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [MeshNodeIO](Classes/structmodel_1_1_mesh_node_i_o.md)< dim > > & | **[meshNodes](Classes/structmodel_1_1_d_daux_i_o.md#function-meshnodes)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [PeriodicPlanePatchIO](Classes/structmodel_1_1_periodic_plane_patch_i_o.md)< dim > > & | **[periodicGlidePlanePatches](Classes/structmodel_1_1_d_daux_i_o.md#function-periodicglideplanepatches)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [PeriodicPlanePatchIO](Classes/structmodel_1_1_periodic_plane_patch_i_o.md)< dim > > & | **[periodicGlidePlanePatches](Classes/structmodel_1_1_d_daux_i_o.md#function-periodicglideplanepatches)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationQuadraturePointIO](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md)< dim > > & | **[quadraturePoints](Classes/structmodel_1_1_d_daux_i_o.md#function-quadraturepoints)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationQuadraturePointIO](Classes/structmodel_1_1_dislocation_quadrature_point_i_o.md)< dim > > & | **[quadraturePoints](Classes/structmodel_1_1_d_daux_i_o.md#function-quadraturepoints)**() |
| void | **[write](Classes/structmodel_1_1_d_daux_i_o.md#function-write)**(const size_t & runID, const bool & outputBinary) |
| void | **[writeTxt](Classes/structmodel_1_1_d_daux_i_o.md#function-writetxt)**(const long int & runID) |
| void | **[writeBin](Classes/structmodel_1_1_d_daux_i_o.md#function-writebin)**(const size_t & runID) |
| void | **[readBin](Classes/structmodel_1_1_d_daux_i_o.md#function-readbin)**(const size_t & runID) |
| void | **[readTxt](Classes/structmodel_1_1_d_daux_i_o.md#function-readtxt)**(const size_t & runID) |
| void | **[printLog](Classes/structmodel_1_1_d_daux_i_o.md#function-printlog)**(const std::chrono::time_point< std::chrono::system_clock > & t0) const |
| void | **[read](Classes/structmodel_1_1_d_daux_i_o.md#function-read)**(const size_t & runID) |

## Additional inherited members

**Public Functions inherited from [model::DDbaseIO](Classes/structmodel_1_1_d_dbase_i_o.md)**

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

**Public Attributes inherited from [model::DDbaseIO](Classes/structmodel_1_1_d_dbase_i_o.md)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[outFolderName](Classes/structmodel_1_1_d_dbase_i_o.md#variable-outfoldername)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[fileNamePrefix](Classes/structmodel_1_1_d_dbase_i_o.md#variable-filenameprefix)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[outFolderSuffix](Classes/structmodel_1_1_d_dbase_i_o.md#variable-outfoldersuffix)**  |


## Detailed Description

```cpp
template <int dim>
struct model::DDauxIO;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef Eigen::Matrix<double,dim,1> model::DDauxIO< dim >::VectorDim;
```


## Public Functions Documentation

### function DDauxIO

```cpp
DDauxIO(
    const std::string & folderName
)
```


### function clear

```cpp
void clear()
```


### function addPeriodicGlidePlane

```cpp
void addPeriodicGlidePlane(
    const PeriodicGlidePlane< dim > & pgp
)
```


### function meshNodes

```cpp
const std::vector< MeshNodeIO< dim > > & meshNodes() const
```


### function meshNodes

```cpp
std::vector< MeshNodeIO< dim > > & meshNodes()
```


### function periodicGlidePlanePatches

```cpp
const std::vector< PeriodicPlanePatchIO< dim > > & periodicGlidePlanePatches() const
```


### function periodicGlidePlanePatches

```cpp
std::vector< PeriodicPlanePatchIO< dim > > & periodicGlidePlanePatches()
```


### function quadraturePoints

```cpp
const std::vector< DislocationQuadraturePointIO< dim > > & quadraturePoints() const
```


### function quadraturePoints

```cpp
std::vector< DislocationQuadraturePointIO< dim > > & quadraturePoints()
```


### function write

```cpp
void write(
    const size_t & runID,
    const bool & outputBinary
)
```


### function writeTxt

```cpp
void writeTxt(
    const long int & runID
)
```


### function writeBin

```cpp
void writeBin(
    const size_t & runID
)
```


### function readBin

```cpp
void readBin(
    const size_t & runID
)
```


### function readTxt

```cpp
void readTxt(
    const size_t & runID
)
```


### function printLog

```cpp
void printLog(
    const std::chrono::time_point< std::chrono::system_clock > & t0
) const
```


### function read

```cpp
void read(
    const size_t & runID
)
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000