---
title: model::MicrostructureGenerator

---

# model::MicrostructureGenerator






`#include <MicrostructureGenerator.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & | **[traits](Classes/classmodel_1_1_microstructure_generator.md#function-traits)**() const |
| const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< 3 > & | **[config](Classes/classmodel_1_1_microstructure_generator.md#function-config)**() const |
| const [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< 3 > & | **[aux](Classes/classmodel_1_1_microstructure_generator.md#function-aux)**() const |
| [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< 3 > & | **[config](Classes/classmodel_1_1_microstructure_generator.md#function-config)**() |
| [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< 3 > & | **[aux](Classes/classmodel_1_1_microstructure_generator.md#function-aux)**() |
| | **[MicrostructureGenerator](Classes/classmodel_1_1_microstructure_generator.md#function-microstructuregenerator)**([DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< 3 > & ddBase_in) |
| void | **[readMicrostructureFile](Classes/classmodel_1_1_microstructure_generator.md#function-readmicrostructurefile)**() |
| void | **[addShearLoopDensity](Classes/classmodel_1_1_microstructure_generator.md#function-addshearloopdensity)**(const [ShearLoopDensitySpecification](Classes/structmodel_1_1_shear_loop_density_specification.md) & spec) |
| void | **[addShearLoopIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addshearloopindividual)**(const [ShearLoopIndividualSpecification](Classes/structmodel_1_1_shear_loop_individual_specification.md) & spec) |
| void | **[addPeriodicDipoleDensity](Classes/classmodel_1_1_microstructure_generator.md#function-addperiodicdipoledensity)**(const [PeriodicDipoleDensitySpecification](Classes/structmodel_1_1_periodic_dipole_density_specification.md) & spec) |
| void | **[addPeriodicDipoleIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addperiodicdipoleindividual)**(const [PeriodicDipoleIndividualSpecification](Classes/structmodel_1_1_periodic_dipole_individual_specification.md) & spec) |
| void | **[addPrismaticLoopDensity](Classes/classmodel_1_1_microstructure_generator.md#function-addprismaticloopdensity)**(const [PrismaticLoopDensitySpecification](Classes/structmodel_1_1_prismatic_loop_density_specification.md) & spec) |
| void | **[addPrismaticLoopIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addprismaticloopindividual)**(const [PrismaticLoopIndividualSpecification](Classes/structmodel_1_1_prismatic_loop_individual_specification.md) & spec) |
| void | **[addFrankLoopsDensity](Classes/classmodel_1_1_microstructure_generator.md#function-addfrankloopsdensity)**(const [FrankLoopsDensitySpecification](Classes/structmodel_1_1_frank_loops_density_specification.md) & spec) |
| void | **[addFrankLoopsIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addfrankloopsindividual)**(const [FrankLoopsIndividualSpecification](Classes/structmodel_1_1_frank_loops_individual_specification.md) & spec) |
| void | **[addStackingFaultTetrahedraDensity](Classes/classmodel_1_1_microstructure_generator.md#function-addstackingfaulttetrahedradensity)**(const [StackingFaultTetrahedraDensitySpecification](Classes/structmodel_1_1_stacking_fault_tetrahedra_density_specification.md) & spec) |
| void | **[addStackingFaultTetrahedraIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addstackingfaulttetrahedraindividual)**(const [StackingFaultTetrahedraIndividualSpecification](Classes/structmodel_1_1_stacking_fault_tetrahedra_individual_specification.md) & spec) |
| void | **[addSphericalInclusionDensity](Classes/classmodel_1_1_microstructure_generator.md#function-addsphericalinclusiondensity)**(const [SphericalInclusionDensitySpecification](Classes/structmodel_1_1_spherical_inclusion_density_specification.md) & spec) |
| void | **[addSphericalInclusionIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addsphericalinclusionindividual)**(const [SphericalInclusionIndividualSpecification](Classes/structmodel_1_1_spherical_inclusion_individual_specification.md) & spec) |
| void | **[addPolyhedronInclusionIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addpolyhedroninclusionindividual)**(const [PolyhedronInclusionIndividualSpecification](Classes/structmodel_1_1_polyhedron_inclusion_individual_specification.md) & spec) |
| void | **[addPlanarLoopIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addplanarloopindividual)**(const [PlanarLoopIndividualSpecification](Classes/structmodel_1_1_planar_loop_individual_specification.md) & spec) |
| void | **[addCircularCrackIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addcircularcrackindividual)**(const [CircularCrackIndividualSpecification](Classes/structmodel_1_1_circular_crack_individual_specification.md) & spec) |
| void | **[addCrackMeshIndividual](Classes/classmodel_1_1_microstructure_generator.md#function-addcrackmeshindividual)**(const [CrackMeshIndividualSpecification](Classes/structmodel_1_1_crack_mesh_individual_specification.md) & spec) |
| size_t | **[insertLoop](Classes/classmodel_1_1_microstructure_generator.md#function-insertloop)**(const VectorDimD & b, const VectorDimD & unitNormal, const VectorDimD & P0, const size_t & grainID, const [DislocationLoopType](Classes/structmodel_1_1_dislocation_loop_i_o.md#enum-dislocationlooptype) & loopType) |
| size_t | **[insertLoopNode](Classes/classmodel_1_1_microstructure_generator.md#function-insertloopnode)**(const size_t & loopID, const VectorDimD & loopNodePos, const size_t & networkNodeID, const VectorDimD & loopNodeShift, const std::pair< short int, short int > & periodicEdgeIDs) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< size_t > | **[insertLoopLinks](Classes/classmodel_1_1_microstructure_generator.md#function-insertlooplinks)**(const size_t & loopID, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< size_t > & loopNodeIDs) |
| size_t | **[insertNetworkNode](Classes/classmodel_1_1_microstructure_generator.md#function-insertnetworknode)**(const VectorDimD & networkNodePos) |
| size_t | **[insertInclusion](Classes/classmodel_1_1_microstructure_generator.md#function-insertinclusion)**(const VectorDimD & pos, const double & R, const Eigen::Matrix< double, dim, dim > & eT, const double & vrc, const int & type) |
| size_t | **[insertInclusion](Classes/classmodel_1_1_microstructure_generator.md#function-insertinclusion)**(const std::map< size_t, Eigen::Vector3d > & nodes, const std::map< size_t, [std::vector](Files/infinite_displacement_8m.md#function-vector)< size_t >> & faceMap, const Eigen::Matrix< double, dim, dim > & eT, const double & vrc, const int & type) |
| void | **[writeConfigFiles](Classes/classmodel_1_1_microstructure_generator.md#function-writeconfigfiles)**(const size_t & fileID) |
| bool | **[insertJunctionLoop](Classes/classmodel_1_1_microstructure_generator.md#function-insertjunctionloop)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< VectorDimD > & loopNodePos, const std::shared_ptr< [PeriodicGlidePlane](Classes/classmodel_1_1_periodic_glide_plane.md)< 3 >> & periodicPlane, const VectorDimD & b, const VectorDimD & unitNormal, const VectorDimD & P0, const size_t & grainID, const [DislocationLoopIO](Classes/structmodel_1_1_dislocation_loop_i_o.md)< dim >::[DislocationLoopType](Classes/structmodel_1_1_dislocation_loop_i_o.md#enum-dislocationlooptype) & loopType) |
| bool | **[insertCrackMesh](Classes/classmodel_1_1_microstructure_generator.md#function-insertcrackmesh)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< VectorDimD > & nodes, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< VectorDimD > & burgers, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< VectorDimI > & triangles) |
| bool | **[allPointsInGrain](Classes/classmodel_1_1_microstructure_generator.md#function-allpointsingrain)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< VectorDimD > & points, const int & grainID) |
| bool | **[allPointsInMesh](Classes/classmodel_1_1_microstructure_generator.md#function-allpointsinmesh)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< VectorDimD > & points) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< 3 > & | **[ddBase](Classes/classmodel_1_1_microstructure_generator.md#variable-ddbase)**  |
| [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< 3 > | **[configIO](Classes/classmodel_1_1_microstructure_generator.md#variable-configio)**  |
| [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< 3 > | **[auxIO](Classes/classmodel_1_1_microstructure_generator.md#variable-auxio)**  |
| const bool | **[outputBinary](Classes/classmodel_1_1_microstructure_generator.md#variable-outputbinary)**  |
| const double | **[minSize](Classes/classmodel_1_1_microstructure_generator.md#variable-minsize)**  |
| const double | **[maxSize](Classes/classmodel_1_1_microstructure_generator.md#variable-maxsize)**  |
| std::map< VectorDimD, size_t, [CompareVectorsByComponent](Classes/structmodel_1_1_compare_vectors_by_component.md)< double, dim, float > > | **[uniqueNetworkNodeMap](Classes/classmodel_1_1_microstructure_generator.md#variable-uniquenetworknodemap)**  |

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

Updated on 2026-07-21 at 19:07:55 +0000