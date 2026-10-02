---

![Diagram](images/structmodel_1_1_d_daux_i_o__inherit__graph.jpg)
title: model::DDauxIO

---

# model::DDauxIO



 [More...](#detailed-description)


`#include <DDauxIO.h>`

Inherits from [model::DDbaseIO](structmodel_1_1_d_dbase_i_o), std::vector< MeshNodeIO< dim > >, std::vector< PeriodicPlanePatchIO< dim > >, std::vector< DislocationQuadraturePointIO< dim > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_d_daux_i_o#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDauxIO](structmodel_1_1_d_daux_i_o#function-ddauxio)**(const [std::string](triangle_8cpp#variable-string) & folderName) |
| void | **[clear](structmodel_1_1_d_daux_i_o#function-clear)**() |
| void | **[addPeriodicGlidePlane](structmodel_1_1_d_daux_i_o#function-addperiodicglideplane)**(const [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< dim > & pgp) |
| const [std::vector](infinite_displacement_8m#function-vector)< [MeshNodeIO](structmodel_1_1_mesh_node_i_o)< dim > > & | **[meshNodes](structmodel_1_1_d_daux_i_o#function-meshnodes)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [MeshNodeIO](structmodel_1_1_mesh_node_i_o)< dim > > & | **[meshNodes](structmodel_1_1_d_daux_i_o#function-meshnodes)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o)< dim > > & | **[periodicGlidePlanePatches](structmodel_1_1_d_daux_i_o#function-periodicglideplanepatches)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [PeriodicPlanePatchIO](structmodel_1_1_periodic_plane_patch_i_o)< dim > > & | **[periodicGlidePlanePatches](structmodel_1_1_d_daux_i_o#function-periodicglideplanepatches)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [DislocationQuadraturePointIO](structmodel_1_1_dislocation_quadrature_point_i_o)< dim > > & | **[quadraturePoints](structmodel_1_1_d_daux_i_o#function-quadraturepoints)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationQuadraturePointIO](structmodel_1_1_dislocation_quadrature_point_i_o)< dim > > & | **[quadraturePoints](structmodel_1_1_d_daux_i_o#function-quadraturepoints)**() |
| void | **[write](structmodel_1_1_d_daux_i_o#function-write)**(const size_t & runID, const bool & outputBinary) |
| void | **[writeTxt](structmodel_1_1_d_daux_i_o#function-writetxt)**(const long int & runID) |
| void | **[writeBin](structmodel_1_1_d_daux_i_o#function-writebin)**(const size_t & runID) |
| void | **[readBin](structmodel_1_1_d_daux_i_o#function-readbin)**(const size_t & runID) |
| void | **[readTxt](structmodel_1_1_d_daux_i_o#function-readtxt)**(const size_t & runID) |
| void | **[printLog](structmodel_1_1_d_daux_i_o#function-printlog)**(const std::chrono::time_point< std::chrono::system_clock > & t0) const |
| void | **[read](structmodel_1_1_d_daux_i_o#function-read)**(const size_t & runID) |

## Additional inherited members

**Public Functions inherited from [model::DDbaseIO](structmodel_1_1_d_dbase_i_o)**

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

**Public Attributes inherited from [model::DDbaseIO](structmodel_1_1_d_dbase_i_o)**

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[outFolderName](structmodel_1_1_d_dbase_i_o#variable-outfoldername)**  |
| const [std::string](triangle_8cpp#variable-string) | **[fileNamePrefix](structmodel_1_1_d_dbase_i_o#variable-filenameprefix)**  |
| const [std::string](triangle_8cpp#variable-string) | **[outFolderSuffix](structmodel_1_1_d_dbase_i_o#variable-outfoldersuffix)**  |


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

Updated on 2026-10-02 at 16:59:02 +0000
