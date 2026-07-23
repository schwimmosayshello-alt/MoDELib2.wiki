---
title: model::DDconfigIO

---

# model::DDconfigIO



 [More...](#detailed-description)


`#include <DDconfigIO.h>`

Inherits from [model::DDbaseIO](Classes/structmodel_1_1_d_dbase_i_o.md), std::vector< DislocationNodeIO< dim > >, std::vector< DislocationLoopIO< dim > >, std::vector< DislocationLoopNodeIO< dim > >, std::vector< DislocationLoopLinkIO< dim > >, std::vector< SphericalInclusionIO< dim > >, std::vector< PolyhedronInclusionIO< dim > >, std::vector< PolyhedronInclusionNodeIO< dim > >, std::vector< PolyhedronInclusionEdgeIO >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md#function-ddconfigio)**(const [std::string](Files/triangle_8cpp.md#variable-string) & folderName) |
| void | **[clear](Classes/classmodel_1_1_d_dconfig_i_o.md#function-clear)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationNodeIO](Classes/structmodel_1_1_dislocation_node_i_o.md)< dim > > & | **[nodes](Classes/classmodel_1_1_d_dconfig_i_o.md#function-nodes)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationNodeIO](Classes/structmodel_1_1_dislocation_node_i_o.md)< dim > > & | **[nodes](Classes/classmodel_1_1_d_dconfig_i_o.md#function-nodes)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md)< dim > > & | **[loopNodes](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopnodes)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md)< dim > > & | **[loopNodes](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopnodes)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md)< dim > > & | **[loops](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loops)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md)< dim > > & | **[loops](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loops)**() |
| const [DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md)< dim > & | **[loop](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loop)**(const size_t & loopID) const |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopLinkIO](Classes/structmodel_1_1_dislocation_loop_link_i_o.md)< dim > > & | **[loopLinks](Classes/classmodel_1_1_d_dconfig_i_o.md#function-looplinks)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopLinkIO](Classes/structmodel_1_1_dislocation_loop_link_i_o.md)< dim > > & | **[loopLinks](Classes/classmodel_1_1_d_dconfig_i_o.md#function-looplinks)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [SphericalInclusionIO](Classes/structmodel_1_1_spherical_inclusion_i_o.md)< dim > > & | **[sphericalInclusions](Classes/classmodel_1_1_d_dconfig_i_o.md#function-sphericalinclusions)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [SphericalInclusionIO](Classes/structmodel_1_1_spherical_inclusion_i_o.md)< dim > > & | **[sphericalInclusions](Classes/classmodel_1_1_d_dconfig_i_o.md#function-sphericalinclusions)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [PolyhedronInclusionIO](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md)< dim > > & | **[polyhedronInclusions](Classes/classmodel_1_1_d_dconfig_i_o.md#function-polyhedroninclusions)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [PolyhedronInclusionIO](Classes/structmodel_1_1_polyhedron_inclusion_i_o.md)< dim > > & | **[polyhedronInclusions](Classes/classmodel_1_1_d_dconfig_i_o.md#function-polyhedroninclusions)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim > > & | **[polyhedronInclusionNodes](Classes/classmodel_1_1_d_dconfig_i_o.md#function-polyhedroninclusionnodes)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [PolyhedronInclusionNodeIO](Classes/structmodel_1_1_polyhedron_inclusion_node_i_o.md)< dim > > & | **[polyhedronInclusionNodes](Classes/classmodel_1_1_d_dconfig_i_o.md#function-polyhedroninclusionnodes)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [PolyhedronInclusionEdgeIO](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md) > & | **[polyhedronInclusionEdges](Classes/classmodel_1_1_d_dconfig_i_o.md#function-polyhedroninclusionedges)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [PolyhedronInclusionEdgeIO](Classes/structmodel_1_1_polyhedron_inclusion_edge_i_o.md) > & | **[polyhedronInclusionEdges](Classes/classmodel_1_1_d_dconfig_i_o.md#function-polyhedroninclusionedges)**() |
| const std::map< size_t, const size_t > & | **[nodeMap](Classes/classmodel_1_1_d_dconfig_i_o.md#function-nodemap)**() const |
| std::map< size_t, const size_t > & | **[nodeMap](Classes/classmodel_1_1_d_dconfig_i_o.md#function-nodemap)**() |
| const std::map< size_t, const size_t > & | **[loopNodeMap](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopnodemap)**() const |
| std::map< size_t, const size_t > & | **[loopNodeMap](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopnodemap)**() |
| const std::map< size_t, const size_t > & | **[loopMap](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopmap)**() const |
| std::map< size_t, const size_t > & | **[loopMap](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopmap)**() |
| const CDMatrixType & | **[cdMatrix](Classes/classmodel_1_1_d_dconfig_i_o.md#function-cdmatrix)**() const |
| CDMatrixType & | **[cdMatrix](Classes/classmodel_1_1_d_dconfig_i_o.md#function-cdmatrix)**() |
| const DispMatrixType & | **[displacementMatrix](Classes/classmodel_1_1_d_dconfig_i_o.md#function-displacementmatrix)**() const |
| DispMatrixType & | **[displacementMatrix](Classes/classmodel_1_1_d_dconfig_i_o.md#function-displacementmatrix)**() |
| std::map< std::pair< size_t, size_t >, [DislocationSegmentIO](Classes/structmodel_1_1_dislocation_segment_i_o.md)< dim > > | **[segments](Classes/classmodel_1_1_d_dconfig_i_o.md#function-segments)**() const |
| void | **[write](Classes/classmodel_1_1_d_dconfig_i_o.md#function-write)**(const size_t & runID, const bool & outputBinary) |
| void | **[writeTxt](Classes/classmodel_1_1_d_dconfig_i_o.md#function-writetxt)**(const size_t & runID) |
| void | **[writeTxtStream](Classes/classmodel_1_1_d_dconfig_i_o.md#function-writetxtstream)**(std::ostream & file) |
| void | **[writeBin](Classes/classmodel_1_1_d_dconfig_i_o.md#function-writebin)**(const size_t & runID) |
| void | **[read](Classes/classmodel_1_1_d_dconfig_i_o.md#function-read)**(const size_t & runID) |
| void | **[readBin](Classes/classmodel_1_1_d_dconfig_i_o.md#function-readbin)**(const size_t & runID) |
| void | **[readTxt](Classes/classmodel_1_1_d_dconfig_i_o.md#function-readtxt)**(const size_t & runID) |
| void | **[readTxtStream](Classes/classmodel_1_1_d_dconfig_i_o.md#function-readtxtstream)**(std::istream & infile) |
| void | **[bin2txt](Classes/classmodel_1_1_d_dconfig_i_o.md#function-bin2txt)**(const size_t & runID, const bool & writeSegments) |
| std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< size_t > > | **[loopNodeSequence](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopnodesequence)**() const |
| void | **[finalize](Classes/classmodel_1_1_d_dconfig_i_o.md#function-finalize)**() |
| void | **[print](Classes/classmodel_1_1_d_dconfig_i_o.md#function-print)**() const |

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
class model::DDconfigIO;
```

## Public Functions Documentation

### function DDconfigIO

```cpp
DDconfigIO(
    const std::string & folderName
)
```




* init */ [DDbaseIO](Classes/structmodel_1_1_d_dbase_i_o.md)(folderName,"evl",suffix) 


### function clear

```cpp
void clear()
```


### function nodes

```cpp
const std::vector< DislocationNodeIO< dim > > & nodes() const
```


### function nodes

```cpp
std::vector< DislocationNodeIO< dim > > & nodes()
```


### function loopNodes

```cpp
const std::vector< DislocationLoopNodeIO< dim > > & loopNodes() const
```


### function loopNodes

```cpp
std::vector< DislocationLoopNodeIO< dim > > & loopNodes()
```


### function loops

```cpp
const std::vector< DislocationLoopIO< dim > > & loops() const
```


### function loops

```cpp
std::vector< DislocationLoopIO< dim > > & loops()
```


### function loop

```cpp
const DislocationLoopIO< dim > & loop(
    const size_t & loopID
) const
```


### function loopLinks

```cpp
const std::vector< DislocationLoopLinkIO< dim > > & loopLinks() const
```


### function loopLinks

```cpp
std::vector< DislocationLoopLinkIO< dim > > & loopLinks()
```


### function sphericalInclusions

```cpp
const std::vector< SphericalInclusionIO< dim > > & sphericalInclusions() const
```


### function sphericalInclusions

```cpp
std::vector< SphericalInclusionIO< dim > > & sphericalInclusions()
```


### function polyhedronInclusions

```cpp
const std::vector< PolyhedronInclusionIO< dim > > & polyhedronInclusions() const
```


### function polyhedronInclusions

```cpp
std::vector< PolyhedronInclusionIO< dim > > & polyhedronInclusions()
```


### function polyhedronInclusionNodes

```cpp
const std::vector< PolyhedronInclusionNodeIO< dim > > & polyhedronInclusionNodes() const
```


### function polyhedronInclusionNodes

```cpp
std::vector< PolyhedronInclusionNodeIO< dim > > & polyhedronInclusionNodes()
```


### function polyhedronInclusionEdges

```cpp
const std::vector< PolyhedronInclusionEdgeIO > & polyhedronInclusionEdges() const
```


### function polyhedronInclusionEdges

```cpp
std::vector< PolyhedronInclusionEdgeIO > & polyhedronInclusionEdges()
```


### function nodeMap

```cpp
const std::map< size_t, const size_t > & nodeMap() const
```


### function nodeMap

```cpp
std::map< size_t, const size_t > & nodeMap()
```


### function loopNodeMap

```cpp
const std::map< size_t, const size_t > & loopNodeMap() const
```


### function loopNodeMap

```cpp
std::map< size_t, const size_t > & loopNodeMap()
```


### function loopMap

```cpp
const std::map< size_t, const size_t > & loopMap() const
```


### function loopMap

```cpp
std::map< size_t, const size_t > & loopMap()
```


### function cdMatrix

```cpp
const CDMatrixType & cdMatrix() const
```


### function cdMatrix

```cpp
CDMatrixType & cdMatrix()
```


### function displacementMatrix

```cpp
const DispMatrixType & displacementMatrix() const
```


### function displacementMatrix

```cpp
DispMatrixType & displacementMatrix()
```


### function segments

```cpp
std::map< std::pair< size_t, size_t >, DislocationSegmentIO< dim > > segments() const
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
    const size_t & runID
)
```


### function writeTxtStream

```cpp
void writeTxtStream(
    std::ostream & file
)
```


### function writeBin

```cpp
void writeBin(
    const size_t & runID
)
```


### function read

```cpp
void read(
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


### function readTxtStream

```cpp
void readTxtStream(
    std::istream & infile
)
```


### function bin2txt

```cpp
void bin2txt(
    const size_t & runID,
    const bool & writeSegments
)
```


### function loopNodeSequence

```cpp
std::map< size_t, std::vector< size_t > > loopNodeSequence() const
```


### function finalize

```cpp
void finalize()
```


### function print

```cpp
void print() const
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000