---

![Diagram](images/classmodel_1_1_microstructure_generator__coll__graph.jpg)
title: model::MicrostructureGenerator

---

# model::MicrostructureGenerator






`#include <MicrostructureGenerator.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & | **[traits](classmodel_1_1_microstructure_generator#function-traits)**() const |
| const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< 3 > & | **[config](classmodel_1_1_microstructure_generator#function-config)**() const |
| const [DDauxIO](structmodel_1_1_d_daux_i_o)< 3 > & | **[aux](classmodel_1_1_microstructure_generator#function-aux)**() const |
| [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< 3 > & | **[config](classmodel_1_1_microstructure_generator#function-config)**() |
| [DDauxIO](structmodel_1_1_d_daux_i_o)< 3 > & | **[aux](classmodel_1_1_microstructure_generator#function-aux)**() |
| | **[MicrostructureGenerator](classmodel_1_1_microstructure_generator#function-microstructuregenerator)**([DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< 3 > & ddBase_in) |
| void | **[readMicrostructureFile](classmodel_1_1_microstructure_generator#function-readmicrostructurefile)**() |
| void | **[addShearLoopDensity](classmodel_1_1_microstructure_generator#function-addshearloopdensity)**(const [ShearLoopDensitySpecification](structmodel_1_1_shear_loop_density_specification) & spec) |
| void | **[addShearLoopIndividual](classmodel_1_1_microstructure_generator#function-addshearloopindividual)**(const [ShearLoopIndividualSpecification](structmodel_1_1_shear_loop_individual_specification) & spec) |
| void | **[addPeriodicDipoleDensity](classmodel_1_1_microstructure_generator#function-addperiodicdipoledensity)**(const [PeriodicDipoleDensitySpecification](structmodel_1_1_periodic_dipole_density_specification) & spec) |
| void | **[addPeriodicDipoleIndividual](classmodel_1_1_microstructure_generator#function-addperiodicdipoleindividual)**(const [PeriodicDipoleIndividualSpecification](structmodel_1_1_periodic_dipole_individual_specification) & spec) |
| void | **[addPrismaticLoopDensity](classmodel_1_1_microstructure_generator#function-addprismaticloopdensity)**(const [PrismaticLoopDensitySpecification](structmodel_1_1_prismatic_loop_density_specification) & spec) |
| void | **[addPrismaticLoopIndividual](classmodel_1_1_microstructure_generator#function-addprismaticloopindividual)**(const [PrismaticLoopIndividualSpecification](structmodel_1_1_prismatic_loop_individual_specification) & spec) |
| void | **[addFrankLoopsDensity](classmodel_1_1_microstructure_generator#function-addfrankloopsdensity)**(const [FrankLoopsDensitySpecification](structmodel_1_1_frank_loops_density_specification) & spec) |
| void | **[addFrankLoopsIndividual](classmodel_1_1_microstructure_generator#function-addfrankloopsindividual)**(const [FrankLoopsIndividualSpecification](structmodel_1_1_frank_loops_individual_specification) & spec) |
| void | **[addStackingFaultTetrahedraDensity](classmodel_1_1_microstructure_generator#function-addstackingfaulttetrahedradensity)**(const [StackingFaultTetrahedraDensitySpecification](structmodel_1_1_stacking_fault_tetrahedra_density_specification) & spec) |
| void | **[addStackingFaultTetrahedraIndividual](classmodel_1_1_microstructure_generator#function-addstackingfaulttetrahedraindividual)**(const [StackingFaultTetrahedraIndividualSpecification](structmodel_1_1_stacking_fault_tetrahedra_individual_specification) & spec) |
| void | **[addSphericalInclusionDensity](classmodel_1_1_microstructure_generator#function-addsphericalinclusiondensity)**(const [SphericalInclusionDensitySpecification](structmodel_1_1_spherical_inclusion_density_specification) & spec) |
| void | **[addSphericalInclusionIndividual](classmodel_1_1_microstructure_generator#function-addsphericalinclusionindividual)**(const [SphericalInclusionIndividualSpecification](structmodel_1_1_spherical_inclusion_individual_specification) & spec) |
| void | **[addPolyhedronInclusionIndividual](classmodel_1_1_microstructure_generator#function-addpolyhedroninclusionindividual)**(const [PolyhedronInclusionIndividualSpecification](structmodel_1_1_polyhedron_inclusion_individual_specification) & spec) |
| void | **[addPlanarLoopIndividual](classmodel_1_1_microstructure_generator#function-addplanarloopindividual)**(const [PlanarLoopIndividualSpecification](structmodel_1_1_planar_loop_individual_specification) & spec) |
| void | **[addCircularCrackIndividual](classmodel_1_1_microstructure_generator#function-addcircularcrackindividual)**(const [CircularCrackIndividualSpecification](structmodel_1_1_circular_crack_individual_specification) & spec) |
| void | **[addCrackMeshIndividual](classmodel_1_1_microstructure_generator#function-addcrackmeshindividual)**(const [CrackMeshIndividualSpecification](structmodel_1_1_crack_mesh_individual_specification) & spec) |
| size_t | **[insertLoop](classmodel_1_1_microstructure_generator#function-insertloop)**(const VectorDimD & b, const VectorDimD & unitNormal, const VectorDimD & P0, const size_t & grainID, const [DislocationLoopType](structmodel_1_1_dislocation_loop_i_o#enum-dislocationlooptype) & loopType) |
| size_t | **[insertLoopNode](classmodel_1_1_microstructure_generator#function-insertloopnode)**(const size_t & loopID, const VectorDimD & loopNodePos, const size_t & networkNodeID, const VectorDimD & loopNodeShift, const std::pair< short int, short int > & periodicEdgeIDs) |
| [std::vector](infinite_displacement_8m#function-vector)< size_t > | **[insertLoopLinks](classmodel_1_1_microstructure_generator#function-insertlooplinks)**(const size_t & loopID, const [std::vector](infinite_displacement_8m#function-vector)< size_t > & loopNodeIDs) |
| size_t | **[insertNetworkNode](classmodel_1_1_microstructure_generator#function-insertnetworknode)**(const VectorDimD & networkNodePos) |
| size_t | **[insertInclusion](classmodel_1_1_microstructure_generator#function-insertinclusion)**(const VectorDimD & pos, const double & R, const Eigen::Matrix< double, dim, dim > & eT, const double & vrc, const int & type) |
| size_t | **[insertInclusion](classmodel_1_1_microstructure_generator#function-insertinclusion)**(const std::map< size_t, Eigen::Vector3d > & nodes, const std::map< size_t, [std::vector](infinite_displacement_8m#function-vector)< size_t >> & faceMap, const Eigen::Matrix< double, dim, dim > & eT, const double & vrc, const int & type) |
| void | **[writeConfigFiles](classmodel_1_1_microstructure_generator#function-writeconfigfiles)**(const size_t & fileID) |
| bool | **[insertJunctionLoop](classmodel_1_1_microstructure_generator#function-insertjunctionloop)**(const [std::vector](infinite_displacement_8m#function-vector)< VectorDimD > & loopNodePos, const std::shared_ptr< [PeriodicGlidePlane](classmodel_1_1_periodic_glide_plane)< 3 >> & periodicPlane, const VectorDimD & b, const VectorDimD & unitNormal, const VectorDimD & P0, const size_t & grainID, const [DislocationLoopIO](structmodel_1_1_dislocation_loop_i_o)< dim >::[DislocationLoopType](structmodel_1_1_dislocation_loop_i_o#enum-dislocationlooptype) & loopType) |
| bool | **[insertCrackMesh](classmodel_1_1_microstructure_generator#function-insertcrackmesh)**(const [std::vector](infinite_displacement_8m#function-vector)< VectorDimD > & nodes, const [std::vector](infinite_displacement_8m#function-vector)< VectorDimD > & burgers, const [std::vector](infinite_displacement_8m#function-vector)< VectorDimI > & triangles) |
| bool | **[allPointsInGrain](classmodel_1_1_microstructure_generator#function-allpointsingrain)**(const [std::vector](infinite_displacement_8m#function-vector)< VectorDimD > & points, const int & grainID) |
| bool | **[allPointsInMesh](classmodel_1_1_microstructure_generator#function-allpointsinmesh)**(const [std::vector](infinite_displacement_8m#function-vector)< VectorDimD > & points) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< 3 > & | **[ddBase](classmodel_1_1_microstructure_generator#variable-ddbase)**  |
| [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< 3 > | **[configIO](classmodel_1_1_microstructure_generator#variable-configio)**  |
| [DDauxIO](structmodel_1_1_d_daux_i_o)< 3 > | **[auxIO](classmodel_1_1_microstructure_generator#variable-auxio)**  |
| const bool | **[outputBinary](classmodel_1_1_microstructure_generator#variable-outputbinary)**  |
| const double | **[minSize](classmodel_1_1_microstructure_generator#variable-minsize)**  |
| const double | **[maxSize](classmodel_1_1_microstructure_generator#variable-maxsize)**  |
| std::map< VectorDimD, size_t, [CompareVectorsByComponent](structmodel_1_1_compare_vectors_by_component)< double, dim, float > > | **[uniqueNetworkNodeMap](classmodel_1_1_microstructure_generator#variable-uniquenetworknodemap)**  |

## Public Functions Documentation

### function traits

```cpp
const DDtraitsIO & traits() const
```


### function config

```cpp
const DDconfigIO< 3 > & config() const
```


### function aux

```cpp
const DDauxIO< 3 > & aux() const
```


### function config

```cpp
DDconfigIO< 3 > & config()
```


### function aux

```cpp
DDauxIO< 3 > & aux()
```


### function MicrostructureGenerator

```cpp
MicrostructureGenerator(
    DislocationDynamicsBase< 3 > & ddBase_in
)
```


### function readMicrostructureFile

```cpp
void readMicrostructureFile()
```


### function addShearLoopDensity

```cpp
void addShearLoopDensity(
    const ShearLoopDensitySpecification & spec
)
```


### function addShearLoopIndividual

```cpp
void addShearLoopIndividual(
    const ShearLoopIndividualSpecification & spec
)
```


### function addPeriodicDipoleDensity

```cpp
void addPeriodicDipoleDensity(
    const PeriodicDipoleDensitySpecification & spec
)
```


### function addPeriodicDipoleIndividual

```cpp
void addPeriodicDipoleIndividual(
    const PeriodicDipoleIndividualSpecification & spec
)
```


### function addPrismaticLoopDensity

```cpp
void addPrismaticLoopDensity(
    const PrismaticLoopDensitySpecification & spec
)
```


### function addPrismaticLoopIndividual

```cpp
void addPrismaticLoopIndividual(
    const PrismaticLoopIndividualSpecification & spec
)
```


### function addFrankLoopsDensity

```cpp
void addFrankLoopsDensity(
    const FrankLoopsDensitySpecification & spec
)
```


### function addFrankLoopsIndividual

```cpp
void addFrankLoopsIndividual(
    const FrankLoopsIndividualSpecification & spec
)
```


### function addStackingFaultTetrahedraDensity

```cpp
void addStackingFaultTetrahedraDensity(
    const StackingFaultTetrahedraDensitySpecification & spec
)
```


### function addStackingFaultTetrahedraIndividual

```cpp
void addStackingFaultTetrahedraIndividual(
    const StackingFaultTetrahedraIndividualSpecification & spec
)
```


### function addSphericalInclusionDensity

```cpp
void addSphericalInclusionDensity(
    const SphericalInclusionDensitySpecification & spec
)
```


### function addSphericalInclusionIndividual

```cpp
void addSphericalInclusionIndividual(
    const SphericalInclusionIndividualSpecification & spec
)
```


### function addPolyhedronInclusionIndividual

```cpp
void addPolyhedronInclusionIndividual(
    const PolyhedronInclusionIndividualSpecification & spec
)
```


### function addPlanarLoopIndividual

```cpp
void addPlanarLoopIndividual(
    const PlanarLoopIndividualSpecification & spec
)
```


### function addCircularCrackIndividual

```cpp
void addCircularCrackIndividual(
    const CircularCrackIndividualSpecification & spec
)
```


### function addCrackMeshIndividual

```cpp
void addCrackMeshIndividual(
    const CrackMeshIndividualSpecification & spec
)
```


### function insertLoop

```cpp
size_t insertLoop(
    const VectorDimD & b,
    const VectorDimD & unitNormal,
    const VectorDimD & P0,
    const size_t & grainID,
    const DislocationLoopType & loopType
)
```


### function insertLoopNode

```cpp
size_t insertLoopNode(
    const size_t & loopID,
    const VectorDimD & loopNodePos,
    const size_t & networkNodeID,
    const VectorDimD & loopNodeShift,
    const std::pair< short int, short int > & periodicEdgeIDs
)
```


### function insertLoopLinks

```cpp
std::vector< size_t > insertLoopLinks(
    const size_t & loopID,
    const std::vector< size_t > & loopNodeIDs
)
```


### function insertNetworkNode

```cpp
size_t insertNetworkNode(
    const VectorDimD & networkNodePos
)
```


### function insertInclusion

```cpp
size_t insertInclusion(
    const VectorDimD & pos,
    const double & R,
    const Eigen::Matrix< double, dim, dim > & eT,
    const double & vrc,
    const int & type
)
```


### function insertInclusion

```cpp
size_t insertInclusion(
    const std::map< size_t, Eigen::Vector3d > & nodes,
    const std::map< size_t, std::vector< size_t >> & faceMap,
    const Eigen::Matrix< double, dim, dim > & eT,
    const double & vrc,
    const int & type
)
```


### function writeConfigFiles

```cpp
void writeConfigFiles(
    const size_t & fileID
)
```


### function insertJunctionLoop

```cpp
bool insertJunctionLoop(
    const std::vector< VectorDimD > & loopNodePos,
    const std::shared_ptr< PeriodicGlidePlane< 3 >> & periodicPlane,
    const VectorDimD & b,
    const VectorDimD & unitNormal,
    const VectorDimD & P0,
    const size_t & grainID,
    const DislocationLoopIO< dim >::DislocationLoopType & loopType
)
```


### function insertCrackMesh

```cpp
bool insertCrackMesh(
    const std::vector< VectorDimD > & nodes,
    const std::vector< VectorDimD > & burgers,
    const std::vector< VectorDimI > & triangles
)
```


### function allPointsInGrain

```cpp
bool allPointsInGrain(
    const std::vector< VectorDimD > & points,
    const int & grainID
)
```


### function allPointsInMesh

```cpp
bool allPointsInMesh(
    const std::vector< VectorDimD > & points
)
```


## Public Attributes Documentation

### variable ddBase

```cpp
DislocationDynamicsBase< 3 > & ddBase;
```


### variable configIO

```cpp
DDconfigIO< 3 > configIO;
```


### variable auxIO

```cpp
DDauxIO< 3 > auxIO;
```


### variable outputBinary

```cpp
const bool outputBinary;
```


### variable minSize

```cpp
const double minSize;
```


### variable maxSize

```cpp
const double maxSize;
```


### variable uniqueNetworkNodeMap

```cpp
std::map< VectorDimD, size_t, CompareVectorsByComponent< double, dim, float > > uniqueNetworkNodeMap;
```


-------------------------------

Updated on 2026-07-29 at 15:56:19 +0000
