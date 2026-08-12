---

![Diagram](images/structmodel_1_1_defective_crystal_actor__inherit__graph.jpg)
title: model::DefectiveCrystalActor

---

# model::DefectiveCrystalActor






`#include <DefectiveCrystalActor.h>`

Inherits from QWidget, [model::DDconfigIO< 3 >](classmodel_1_1_d_dconfig_i_o), [model::DDauxIO< 3 >](structmodel_1_1_d_daux_i_o), [model::DDbaseIO](structmodel_1_1_d_dbase_i_o)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DefectiveCrystalActor](structmodel_1_1_defective_crystal_actor#function-defectivecrystalactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer *const ren, QVTKOpenGLStereoWidget *const qvtkGLwidget_in, [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< 3 > & ddBase_in) |
| bool | **[updateConfiguration](structmodel_1_1_defective_crystal_actor#function-updateconfiguration)**(const size_t & frameID) |
| void | **[modify](structmodel_1_1_defective_crystal_actor#function-modify)**() |
| const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< 3 > & | **[configIO](structmodel_1_1_defective_crystal_actor#function-configio)**() const |
| [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< 3 > & | **[configIO](structmodel_1_1_defective_crystal_actor#function-configio)**() |
| const [DDauxIO](structmodel_1_1_d_daux_i_o)< 3 > & | **[auxIO](structmodel_1_1_defective_crystal_actor#function-auxio)**() const |
| [DDauxIO](structmodel_1_1_d_daux_i_o)< 3 > & | **[auxIO](structmodel_1_1_defective_crystal_actor#function-auxio)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| vtkGenericOpenGLRenderWindow *const | **[renderWindow](structmodel_1_1_defective_crystal_actor#variable-renderwindow)**  |
| QVTKOpenGLStereoWidget *const | **[qvtkGLwidget](structmodel_1_1_defective_crystal_actor#variable-qvtkglwidget)**  |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< 3 > & | **[ddBase](structmodel_1_1_defective_crystal_actor#variable-ddbase)**  |
| [DefectiveCrystal](classmodel_1_1_defective_crystal)< 3 > | **[defectiveCrystal](structmodel_1_1_defective_crystal_actor#variable-defectivecrystal)**  |
| [NetworkNodeActor](structmodel_1_1_network_node_actor) * | **[nodes](structmodel_1_1_defective_crystal_actor#variable-nodes)**  |
| [NetworkLinkActor](structmodel_1_1_network_link_actor) * | **[segments](structmodel_1_1_defective_crystal_actor#variable-segments)**  |
| [NetworkLoopActor](structmodel_1_1_network_loop_actor) * | **[loops](structmodel_1_1_defective_crystal_actor#variable-loops)**  |
| [InclusionActor](structmodel_1_1_inclusion_actor) * | **[inclusions](structmodel_1_1_defective_crystal_actor#variable-inclusions)**  |
| [GlidePlaneActor](structmodel_1_1_glide_plane_actor) * | **[glidePlanes](structmodel_1_1_defective_crystal_actor#variable-glideplanes)**  |
| [QuadratureActor](structmodel_1_1_quadrature_actor) * | **[quadrature](structmodel_1_1_defective_crystal_actor#variable-quadrature)**  |
| [ChartActor](structmodel_1_1_chart_actor) * | **[chartActor](structmodel_1_1_defective_crystal_actor#variable-chartactor)**  |
| [DDFieldWidget](structmodel_1_1_d_d_field_widget) * | **[ddField](structmodel_1_1_defective_crystal_actor#variable-ddfield)**  |
| [SlipSystemTab](structmodel_1_1_slip_system_tab) * | **[slipSystemTab](structmodel_1_1_defective_crystal_actor#variable-slipsystemtab)**  |
| QGridLayout * | **[mainLayout](structmodel_1_1_defective_crystal_actor#variable-mainlayout)**  |
| QLineEdit * | **[frameIDedit](structmodel_1_1_defective_crystal_actor#variable-frameidedit)**  |
| QPushButton * | **[plusFrameButton](structmodel_1_1_defective_crystal_actor#variable-plusframebutton)**  |
| QPushButton * | **[playFrameButton](structmodel_1_1_defective_crystal_actor#variable-playframebutton)**  |
| QPushButton * | **[stopFrameButton](structmodel_1_1_defective_crystal_actor#variable-stopframebutton)**  |
| QPushButton * | **[minusFrameButton](structmodel_1_1_defective_crystal_actor#variable-minusframebutton)**  |
| QLineEdit * | **[frameIncrementEdit](structmodel_1_1_defective_crystal_actor#variable-frameincrementedit)**  |
| QCheckBox * | **[saveImage](structmodel_1_1_defective_crystal_actor#variable-saveimage)**  |
| QTabWidget * | **[tabWidget](structmodel_1_1_defective_crystal_actor#variable-tabwidget)**  |

## Additional inherited members

**Public Functions inherited from [model::DDconfigIO< 3 >](classmodel_1_1_d_dconfig_i_o)**

|                | Name           |
| -------------- | -------------- |
| | **[DDconfigIO](classmodel_1_1_d_dconfig_i_o#function-ddconfigio)**(const [std::string](triangle_8cpp#variable-string) & folderName) |
| void | **[clear](classmodel_1_1_d_dconfig_i_o#function-clear)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o)< dim > > & | **[loopNodes](classmodel_1_1_d_dconfig_i_o#function-loopnodes)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationLoopNodeIO](structmodel_1_1_dislocation_loop_node_i_o)< dim > > & | **[loopNodes](classmodel_1_1_d_dconfig_i_o#function-loopnodes)**() |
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

**Public Types inherited from [model::DDauxIO< 3 >](structmodel_1_1_d_daux_i_o)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](structmodel_1_1_d_daux_i_o#typedef-vectordim)**  |

**Public Functions inherited from [model::DDauxIO< 3 >](structmodel_1_1_d_daux_i_o)**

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


## Public Functions Documentation

### function DefectiveCrystalActor

```cpp
DefectiveCrystalActor(
    vtkGenericOpenGLRenderWindow * const renWin,
    vtkRenderer *const ren,
    QVTKOpenGLStereoWidget *const qvtkGLwidget_in,
    DislocationDynamicsBase< 3 > & ddBase_in
)
```


### function updateConfiguration

```cpp
bool updateConfiguration(
    const size_t & frameID
)
```


### function modify

```cpp
void modify()
```


### function configIO

```cpp
const DDconfigIO< 3 > & configIO() const
```


### function configIO

```cpp
DDconfigIO< 3 > & configIO()
```


### function auxIO

```cpp
const DDauxIO< 3 > & auxIO() const
```


### function auxIO

```cpp
DDauxIO< 3 > & auxIO()
```


## Public Attributes Documentation

### variable renderWindow

```cpp
vtkGenericOpenGLRenderWindow *const renderWindow;
```


### variable qvtkGLwidget

```cpp
QVTKOpenGLStereoWidget *const qvtkGLwidget;
```


### variable ddBase

```cpp
DislocationDynamicsBase< 3 > & ddBase;
```


### variable defectiveCrystal

```cpp
DefectiveCrystal< 3 > defectiveCrystal;
```


### variable nodes

```cpp
NetworkNodeActor * nodes;
```


### variable segments

```cpp
NetworkLinkActor * segments;
```


### variable loops

```cpp
NetworkLoopActor * loops;
```


### variable inclusions

```cpp
InclusionActor * inclusions;
```


### variable glidePlanes

```cpp
GlidePlaneActor * glidePlanes;
```


### variable quadrature

```cpp
QuadratureActor * quadrature;
```


### variable chartActor

```cpp
ChartActor * chartActor;
```


### variable ddField

```cpp
DDFieldWidget * ddField;
```


### variable slipSystemTab

```cpp
SlipSystemTab * slipSystemTab;
```


### variable mainLayout

```cpp
QGridLayout * mainLayout;
```


### variable frameIDedit

```cpp
QLineEdit * frameIDedit;
```


### variable plusFrameButton

```cpp
QPushButton * plusFrameButton;
```


### variable playFrameButton

```cpp
QPushButton * playFrameButton;
```


### variable stopFrameButton

```cpp
QPushButton * stopFrameButton;
```


### variable minusFrameButton

```cpp
QPushButton * minusFrameButton;
```


### variable frameIncrementEdit

```cpp
QLineEdit * frameIncrementEdit;
```


### variable saveImage

```cpp
QCheckBox * saveImage;
```


### variable tabWidget

```cpp
QTabWidget * tabWidget;
```


-------------------------------

Updated on 2026-08-12 at 16:12:46 +0000
