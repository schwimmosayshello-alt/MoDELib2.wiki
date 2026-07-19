---
title: model::DefectiveCrystalActor

---

# model::DefectiveCrystalActor






`#include <DefectiveCrystalActor.h>`

Inherits from QWidget, [model::DDconfigIO< 3 >](Classes/classmodel_1_1_d_dconfig_i_o.md), [model::DDauxIO< 3 >](Classes/structmodel_1_1_d_daux_i_o.md), [model::DDbaseIO](Classes/structmodel_1_1_d_dbase_i_o.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DefectiveCrystalActor](Classes/structmodel_1_1_defective_crystal_actor.md#function-defectivecrystalactor)**(vtkGenericOpenGLRenderWindow * const renWin, vtkRenderer *const ren, QVTKOpenGLStereoWidget *const qvtkGLwidget_in, [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< 3 > & ddBase_in) |
| bool | **[updateConfiguration](Classes/structmodel_1_1_defective_crystal_actor.md#function-updateconfiguration)**(const size_t & frameID) |
| void | **[modify](Classes/structmodel_1_1_defective_crystal_actor.md#function-modify)**() |
| const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< 3 > & | **[configIO](Classes/structmodel_1_1_defective_crystal_actor.md#function-configio)**() const |
| [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< 3 > & | **[configIO](Classes/structmodel_1_1_defective_crystal_actor.md#function-configio)**() |
| const [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< 3 > & | **[auxIO](Classes/structmodel_1_1_defective_crystal_actor.md#function-auxio)**() const |
| [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< 3 > & | **[auxIO](Classes/structmodel_1_1_defective_crystal_actor.md#function-auxio)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| vtkGenericOpenGLRenderWindow *const | **[renderWindow](Classes/structmodel_1_1_defective_crystal_actor.md#variable-renderwindow)**  |
| QVTKOpenGLStereoWidget *const | **[qvtkGLwidget](Classes/structmodel_1_1_defective_crystal_actor.md#variable-qvtkglwidget)**  |
| [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< 3 > & | **[ddBase](Classes/structmodel_1_1_defective_crystal_actor.md#variable-ddbase)**  |
| [DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md)< 3 > | **[defectiveCrystal](Classes/structmodel_1_1_defective_crystal_actor.md#variable-defectivecrystal)**  |
| [NetworkNodeActor](Classes/structmodel_1_1_network_node_actor.md) * | **[nodes](Classes/structmodel_1_1_defective_crystal_actor.md#variable-nodes)**  |
| [NetworkLinkActor](Classes/structmodel_1_1_network_link_actor.md) * | **[segments](Classes/structmodel_1_1_defective_crystal_actor.md#variable-segments)**  |
| [NetworkLoopActor](Classes/structmodel_1_1_network_loop_actor.md) * | **[loops](Classes/structmodel_1_1_defective_crystal_actor.md#variable-loops)**  |
| [InclusionActor](Classes/structmodel_1_1_inclusion_actor.md) * | **[inclusions](Classes/structmodel_1_1_defective_crystal_actor.md#variable-inclusions)**  |
| [GlidePlaneActor](Classes/structmodel_1_1_glide_plane_actor.md) * | **[glidePlanes](Classes/structmodel_1_1_defective_crystal_actor.md#variable-glideplanes)**  |
| [QuadratureActor](Classes/structmodel_1_1_quadrature_actor.md) * | **[quadrature](Classes/structmodel_1_1_defective_crystal_actor.md#variable-quadrature)**  |
| [ChartActor](Classes/structmodel_1_1_chart_actor.md) * | **[chartActor](Classes/structmodel_1_1_defective_crystal_actor.md#variable-chartactor)**  |
| [DDFieldWidget](Classes/structmodel_1_1_d_d_field_widget.md) * | **[ddField](Classes/structmodel_1_1_defective_crystal_actor.md#variable-ddfield)**  |
| [SlipSystemTab](Classes/structmodel_1_1_slip_system_tab.md) * | **[slipSystemTab](Classes/structmodel_1_1_defective_crystal_actor.md#variable-slipsystemtab)**  |
| QGridLayout * | **[mainLayout](Classes/structmodel_1_1_defective_crystal_actor.md#variable-mainlayout)**  |
| QLineEdit * | **[frameIDedit](Classes/structmodel_1_1_defective_crystal_actor.md#variable-frameidedit)**  |
| QPushButton * | **[plusFrameButton](Classes/structmodel_1_1_defective_crystal_actor.md#variable-plusframebutton)**  |
| QPushButton * | **[playFrameButton](Classes/structmodel_1_1_defective_crystal_actor.md#variable-playframebutton)**  |
| QPushButton * | **[stopFrameButton](Classes/structmodel_1_1_defective_crystal_actor.md#variable-stopframebutton)**  |
| QPushButton * | **[minusFrameButton](Classes/structmodel_1_1_defective_crystal_actor.md#variable-minusframebutton)**  |
| QLineEdit * | **[frameIncrementEdit](Classes/structmodel_1_1_defective_crystal_actor.md#variable-frameincrementedit)**  |
| QCheckBox * | **[saveImage](Classes/structmodel_1_1_defective_crystal_actor.md#variable-saveimage)**  |
| QTabWidget * | **[tabWidget](Classes/structmodel_1_1_defective_crystal_actor.md#variable-tabwidget)**  |

## Additional inherited members

**Public Functions inherited from [model::DDconfigIO< 3 >](Classes/classmodel_1_1_d_dconfig_i_o.md)**

|                | Name           |
| -------------- | -------------- |
| | **[DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md#function-ddconfigio)**(const [std::string](Files/triangle_8cpp.md#variable-string) & folderName) |
| void | **[clear](Classes/classmodel_1_1_d_dconfig_i_o.md#function-clear)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md)< dim > > & | **[loopNodes](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopnodes)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationLoopNodeIO](Classes/structmodel_1_1_dislocation_loop_node_i_o.md)< dim > > & | **[loopNodes](Classes/classmodel_1_1_d_dconfig_i_o.md#function-loopnodes)**() |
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

**Public Types inherited from [model::DDauxIO< 3 >](Classes/structmodel_1_1_d_daux_i_o.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, dim, 1 > | **[VectorDim](Classes/structmodel_1_1_d_daux_i_o.md#typedef-vectordim)**  |

**Public Functions inherited from [model::DDauxIO< 3 >](Classes/structmodel_1_1_d_daux_i_o.md)**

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

Updated on 2026-07-19 at 19:11:58 +0000