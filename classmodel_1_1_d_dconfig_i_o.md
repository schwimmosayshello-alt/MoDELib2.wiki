---

![Diagram](images/classmodel_1_1_d_dconfig_i_o__inherit__graph.jpg)
title: model::DDconfigIO

---

# model::DDconfigIO



 [More...](#detailed-description)


`#include <DDconfigIO.h>`

Inherits from [model::DDbaseIO](structmodel_1_1_d_dbase_i_o), std::vector< DislocationNodeIO< dim > >, std::vector< DislocationLoopIO< dim > >, std::vector< DislocationLoopNodeIO< dim > >, std::vector< DislocationLoopLinkIO< dim > >, std::vector< SphericalInclusionIO< dim > >, std::vector< PolyhedronInclusionIO< dim > >, std::vector< PolyhedronInclusionNodeIO< dim > >, std::vector< PolyhedronInclusionEdgeIO >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DDconfigIO](classmodel_1_1_d_dconfig_i_o#function-ddconfigio)**(const [std::string](triangle_8cpp#variable-string) & folderName) |
| void | **[clear](classmodel_1_1_d_dconfig_i_o#function-clear)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [DislocationNodeIO](structmodel_1_1_dislocation_node_i_o)< dim > > & | **[nodes](classmodel_1_1_d_dconfig_i_o#function-nodes)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationNodeIO](structmodel_1_1_dislocation_node_i_o)< dim > > & | **[nodes](classmodel_1_1_d_dconfig_i_o#function-nodes)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o)< dim > > & | **[loopNodes](classmodel_1_1_d_dconfig_i_o#function-loopnodes)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o)< dim > > & | **[loopNodes](classmodel_1_1_d_dconfig_i_o#function-loopnodes)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o)< dim > > & | **[loops](classmodel_1_1_d_dconfig_i_o#function-loops)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o)< dim > > & | **[loops](classmodel_1_1_d_dconfig_i_o#function-loops)**() |
| const [DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o)< dim > & | **[loop](classmodel_1_1_d_dconfig_i_o#function-loop)**(const size_t & loopID) const |
| const [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopLinkIO](structmodel_1_1_dislocation_loop_link_i_o)< dim > > & | **[loopLinks](classmodel_1_1_d_dconfig_i_o#function-looplinks)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopLinkIO](structmodel_1_1_dislocation_loop_link_i_o)< dim > > & | **[loopLinks](classmodel_1_1_d_dconfig_i_o#function-looplinks)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [SphericalInclusionIO](structmodel_1_1_spherical_inclusion_i_o)< dim > > & | **[sphericalInclusions](classmodel_1_1_d_dconfig_i_o#function-sphericalinclusions)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [SphericalInclusionIO](structmodel_1_1_spherical_inclusion_i_o)< dim > > & | **[sphericalInclusions](classmodel_1_1_d_dconfig_i_o#function-sphericalinclusions)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [PolyhedronInclusionIO](structmodel_1_1_polyhedron_inclusion_i_o)< dim > > & | **[polyhedronInclusions](classmodel_1_1_d_dconfig_i_o#function-polyhedroninclusions)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [PolyhedronInclusionIO](structmodel_1_1_polyhedron_inclusion_i_o)< dim > > & | **[polyhedronInclusions](classmodel_1_1_d_dconfig_i_o#function-polyhedroninclusions)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o)< dim > > & | **[polyhedronInclusionNodes](classmodel_1_1_d_dconfig_i_o#function-polyhedroninclusionnodes)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [PolyhedronInclusionNodeIO](structmodel_1_1_polyhedron_inclusion_node_i_o)< dim > > & | **[polyhedronInclusionNodes](classmodel_1_1_d_dconfig_i_o#function-polyhedroninclusionnodes)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [PolyhedronInclusionEdgeIO](structmodel_1_1_polyhedron_inclusion_edge_i_o) > & | **[polyhedronInclusionEdges](classmodel_1_1_d_dconfig_i_o#function-polyhedroninclusionedges)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [PolyhedronInclusionEdgeIO](structmodel_1_1_polyhedron_inclusion_edge_i_o) > & | **[polyhedronInclusionEdges](classmodel_1_1_d_dconfig_i_o#function-polyhedroninclusionedges)**() |
| const std::map< size_t, const size_t > & | **[nodeMap](classmodel_1_1_d_dconfig_i_o#function-nodemap)**() const |
| std::map< size_t, const size_t > & | **[nodeMap](classmodel_1_1_d_dconfig_i_o#function-nodemap)**() |
| const std::map< size_t, const size_t > & | **[loopNodeMap](classmodel_1_1_d_dconfig_i_o#function-loopnodemap)**() const |
| std::map< size_t, const size_t > & | **[loopNodeMap](classmodel_1_1_d_dconfig_i_o#function-loopnodemap)**() |
| const std::map< size_t, const size_t > & | **[loopMap](classmodel_1_1_d_dconfig_i_o#function-loopmap)**() const |
| std::map< size_t, const size_t > & | **[loopMap](classmodel_1_1_d_dconfig_i_o#function-loopmap)**() |
| const CDMatrixType & | **[cdMatrix](classmodel_1_1_d_dconfig_i_o#function-cdmatrix)**() const |
| CDMatrixType & | **[cdMatrix](classmodel_1_1_d_dconfig_i_o#function-cdmatrix)**() |
| const DispMatrixType & | **[displacementMatrix](classmodel_1_1_d_dconfig_i_o#function-displacementmatrix)**() const |
| DispMatrixType & | **[displacementMatrix](classmodel_1_1_d_dconfig_i_o#function-displacementmatrix)**() |
| std::map< std::pair< size_t, size_t >, [DislocationSegmentIO](structmodel_1_1_dislocation_segment_i_o)< dim > > | **[segments](classmodel_1_1_d_dconfig_i_o#function-segments)**() const |
| void | **[write](classmodel_1_1_d_dconfig_i_o#function-write)**(const size_t & runID, const bool & outputBinary) |
| void | **[writeTxt](classmodel_1_1_d_dconfig_i_o#function-writetxt)**(const size_t & runID) |
| void | **[writeTxtStream](classmodel_1_1_d_dconfig_i_o#function-writetxtstream)**(std::ostream & file) |
| void | **[writeBin](classmodel_1_1_d_dconfig_i_o#function-writebin)**(const size_t & runID) |
| void | **[read](classmodel_1_1_d_dconfig_i_o#function-read)**(const size_t & runID) |
| void | **[readBin](classmodel_1_1_d_dconfig_i_o#function-readbin)**(const size_t & runID) |
| void | **[readTxt](classmodel_1_1_d_dconfig_i_o#function-readtxt)**(const size_t & runID) |
| void | **[readTxtStream](classmodel_1_1_d_dconfig_i_o#function-readtxtstream)**(std::istream & infile) |
| void | **[bin2txt](classmodel_1_1_d_dconfig_i_o#function-bin2txt)**(const size_t & runID, const bool & writeSegments) |
| std::map< size_t, [std::vector](infinite_displacement_8m#function-vector)< size_t > > | **[loopNodeSequence](classmodel_1_1_d_dconfig_i_o#function-loopnodesequence)**() const |
| void | **[finalize](classmodel_1_1_d_dconfig_i_o#function-finalize)**() |
| void | **[print](classmodel_1_1_d_dconfig_i_o#function-print)**() const |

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
class model::DDconfigIO;
```

## Public Functions Documentation

### function DDconfigIO

```cpp
DDconfigIO(
    const std::string & folderName
)
```




* init */ [DDbaseIO](structmodel_1_1_d_dbase_i_o)(folderName,"evl",suffix) 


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

Updated on 2026-08-12 at 16:12:46 +0000
