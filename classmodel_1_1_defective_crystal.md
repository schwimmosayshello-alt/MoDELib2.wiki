---

![Diagram](images/classmodel_1_1_defective_crystal__inherit__graph.jpg)
title: model::DefectiveCrystal

---

# model::DefectiveCrystal



 [More...](#detailed-description)


`#include <DefectiveCrystal.h>`

Inherits from [model::MicrostructureContainer< _dim >](structmodel_1_1_microstructure_container), [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base), std::vector< std::shared_ptr< MicrostructureBase< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< [dim](classmodel_1_1_defective_crystal#variable-dim) >::[MatrixDim](classmodel_1_1_defective_crystal#typedef-matrixdim) | **[MatrixDim](classmodel_1_1_defective_crystal#typedef-matrixdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< [dim](classmodel_1_1_defective_crystal#variable-dim) >::[VectorDim](classmodel_1_1_defective_crystal#typedef-vectordim) | **[VectorDim](classmodel_1_1_defective_crystal#typedef-vectordim)**  |
| typedef [MicrostructureContainer](structmodel_1_1_microstructure_container)< _dim > | **[MicrostructureContainerType](classmodel_1_1_defective_crystal#typedef-microstructurecontainertype)**  |
| typedef [InclusionMicrostructure](structmodel_1_1_inclusion_microstructure)< [dim](classmodel_1_1_defective_crystal#variable-dim) > | **[InclusionMicrostructureType](classmodel_1_1_defective_crystal#typedef-inclusionmicrostructuretype)**  |
| typedef [DislocationNetwork](classmodel_1_1_dislocation_network)< [dim](classmodel_1_1_defective_crystal#variable-dim) > | **[DislocationNetworkType](classmodel_1_1_defective_crystal#typedef-dislocationnetworktype)**  |
| typedef [ClusterDynamics](structmodel_1_1_cluster_dynamics)< [dim](classmodel_1_1_defective_crystal#variable-dim) > | **[ClusterDynamicsType](classmodel_1_1_defective_crystal#typedef-clusterdynamicstype)**  |
| typedef [ElasticDeformation](structmodel_1_1_elastic_deformation)< [dim](classmodel_1_1_defective_crystal#variable-dim) > | **[ElasticDeformationType](classmodel_1_1_defective_crystal#typedef-elasticdeformationtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DefectiveCrystal](classmodel_1_1_defective_crystal#function-defectivecrystal)**([DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< _dim > & ddBase_in) |
| void | **[initializeConfiguration](classmodel_1_1_defective_crystal#function-initializeconfiguration)**(const [DDconfigIO](classmodel_1_1_d_dconfig_i_o)< [dim](classmodel_1_1_defective_crystal#variable-dim) > & configIO) |
| void | **[runSteps](classmodel_1_1_defective_crystal#function-runsteps)**() |
| void | **[runSingleStep](classmodel_1_1_defective_crystal#function-runsinglestep)**() |
| const [DislocationNetwork](classmodel_1_1_dislocation_network)< _dim > & | **[dislocationNetwork](classmodel_1_1_defective_crystal#function-dislocationnetwork)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](classmodel_1_1_defective_crystal#variable-dim)**  |

## Additional inherited members

**Public Types inherited from [model::MicrostructureContainer< _dim >](structmodel_1_1_microstructure_container)**

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) | **[ElementType](structmodel_1_1_microstructure_container#typedef-elementtype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) | **[NodeType](structmodel_1_1_microstructure_container#typedef-nodetype)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) | **[SimplexDim](structmodel_1_1_microstructure_container#typedef-simplexdim)**  |
| typedef [MicrostructureBase](structmodel_1_1_microstructure_base)< dim >::[VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[VectorMSize](structmodel_1_1_microstructure_container#typedef-vectormsize)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< std::shared_ptr< [MicrostructureBase](structmodel_1_1_microstructure_base)< dim > > > | **[BaseContainerType](structmodel_1_1_microstructure_container#typedef-basecontainertype)**  |

**Public Functions inherited from [model::MicrostructureContainer< _dim >](structmodel_1_1_microstructure_container)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureContainer](structmodel_1_1_microstructure_container#function-microstructurecontainer)**([DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & ddBase_in) |
| const [BaseContainerType](structmodel_1_1_microstructure_container#typedef-basecontainertype) & | **[microstructures](structmodel_1_1_microstructure_container#function-microstructures)**() const |
| [BaseContainerType](structmodel_1_1_microstructure_container#typedef-basecontainertype) & | **[microstructures](structmodel_1_1_microstructure_container#function-microstructures)**() |
| virtual void | **[solve](structmodel_1_1_microstructure_container#function-solve)**() override |
| virtual void | **[reSolve](structmodel_1_1_microstructure_container#function-resolve)**() override |
| virtual double | **[getDt](structmodel_1_1_microstructure_container#function-getdt)**() const override |
| virtual void | **[output](structmodel_1_1_microstructure_container#function-output)**([DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, [DDauxIO](structmodel_1_1_d_daux_i_o)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](structmodel_1_1_microstructure_container#function-updateconfiguration)**() override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortion](structmodel_1_1_microstructure_container#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortionRate](structmodel_1_1_microstructure_container#function-averageplasticdistortionrate)**() const override |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[displacement](structmodel_1_1_microstructure_container#function-displacement)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[stress](structmodel_1_1_microstructure_container#function-stress)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averageStress](structmodel_1_1_microstructure_container#function-averagestress)**() const override |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[inelasticDisplacementRate](structmodel_1_1_microstructure_container#function-inelasticdisplacementrate)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| virtual [VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[mobileConcentration](structmodel_1_1_microstructure_container#function-mobileconcentration)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const guess) const override |
| template <typename MicrostructureType \> <br>std::set< std::shared_ptr< MicrostructureType > > | **[getTypedMicrostructures](structmodel_1_1_microstructure_container#function-gettypedmicrostructures)**() const |
| template <typename MicrostructureType \> <br>std::shared_ptr< MicrostructureType > | **[getUniqueTypedMicrostructure](structmodel_1_1_microstructure_container#function-getuniquetypedmicrostructure)**() const |

**Public Attributes inherited from [model::MicrostructureContainer< _dim >](structmodel_1_1_microstructure_container)**

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim > & | **[ddBase](structmodel_1_1_microstructure_container#variable-ddbase)**  |

**Public Types inherited from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [Simplex](classmodel_1_1_simplex)< dim, dim > | **[SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim)**  |
| typedef [DislocationDynamicsBase](structmodel_1_1_dislocation_dynamics_base)< dim >::[ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) | **[ElementType](structmodel_1_1_microstructure_base#typedef-elementtype)**  |
| typedef [FiniteElement](classmodel_1_1_finite_element)< [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) > | **[FiniteElementType](structmodel_1_1_microstructure_base#typedef-finiteelementtype)**  |
| typedef ElementType::NodeType | **[NodeType](structmodel_1_1_microstructure_base#typedef-nodetype)**  |
| typedef Eigen::Matrix< double, [mSize](structmodel_1_1_microstructure_base#variable-msize), 1 > | **[VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize)**  |

**Public Functions inherited from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureBase](structmodel_1_1_microstructure_base#function-microstructurebase)**(const [std::string](triangle_8cpp#variable-string) & tag_in, [MicrostructureContainer](structmodel_1_1_microstructure_container)< dim > & m_in) |
| virtual | **[~MicrostructureBase](structmodel_1_1_microstructure_base#function-~microstructurebase)**() =default |
| double | **[timeSinceLastUpdate](structmodel_1_1_microstructure_base#function-timesincelastupdate)**() const |
| std::set< const [Grain](classmodel_1_1_grain)< dim > * > | **[pointGrains](structmodel_1_1_microstructure_base#function-pointgrains)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & x, const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) *const node, const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) *const ele, const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) *const guess) const |
| virtual void | **[solve](structmodel_1_1_microstructure_base#function-solve)**() =0 |
| virtual void | **[reSolve](structmodel_1_1_microstructure_base#function-resolve)**() =0 |
| virtual double | **[getDt](structmodel_1_1_microstructure_base#function-getdt)**() const =0 |
| virtual void | **[output](structmodel_1_1_microstructure_base#function-output)**([DDconfigIO](classmodel_1_1_d_dconfig_i_o)< dim > & configIO, [DDauxIO](structmodel_1_1_d_daux_i_o)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const =0 |
| virtual void | **[updateConfiguration](structmodel_1_1_microstructure_base#function-updateconfiguration)**() =0 |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortion](structmodel_1_1_microstructure_base#function-averageplasticdistortion)**() const =0 |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averagePlasticDistortionRate](structmodel_1_1_microstructure_base#function-averageplasticdistortionrate)**() const =0 |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[displacement](structmodel_1_1_microstructure_base#function-displacement)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const =0 |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[stress](structmodel_1_1_microstructure_base#function-stress)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const =0 |
| virtual [MatrixDim](structmodel_1_1_microstructure_base#typedef-matrixdim) | **[averageStress](structmodel_1_1_microstructure_base#function-averagestress)**() const =0 |
| virtual [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) | **[inelasticDisplacementRate](structmodel_1_1_microstructure_base#function-inelasticdisplacementrate)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const =0 |
| virtual [VectorMSize](structmodel_1_1_microstructure_base#typedef-vectormsize) | **[mobileConcentration](structmodel_1_1_microstructure_base#function-mobileconcentration)**(const [VectorDim](structmodel_1_1_microstructure_base#typedef-vectordim) & , const [NodeType](structmodel_1_1_microstructure_base#typedef-nodetype) * const , const [ElementType](structmodel_1_1_microstructure_base#typedef-elementtype) * const , const [SimplexDim](structmodel_1_1_microstructure_base#typedef-simplexdim) * const ) const =0 |
| Eigen::Matrix< double, Eigen::Dynamic, dim > | **[displacement](structmodel_1_1_microstructure_base#function-displacement)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points) const |
| [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, dim, dim > > | **[stress](structmodel_1_1_microstructure_base#function-stress)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points) const |

**Public Attributes inherited from [model::MicrostructureBase< dim >](structmodel_1_1_microstructure_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](structmodel_1_1_microstructure_base#variable-msize)**  |
| constexpr int | **[iSize](structmodel_1_1_microstructure_base#variable-isize)**  |
| const [std::string](triangle_8cpp#variable-string) | **[tag](structmodel_1_1_microstructure_base#variable-tag)**  |
| [MicrostructureContainerType](structmodel_1_1_microstructure_base#typedef-microstructurecontainertype) & | **[microstructures](structmodel_1_1_microstructure_base#variable-microstructures)**  |
| double | **[lastUpdateTime](structmodel_1_1_microstructure_base#variable-lastupdatetime)**  |


## Detailed Description

```cpp
template <int _dim>
class model::DefectiveCrystal;
```

## Public Types Documentation

### typedef MatrixDim

```cpp
typedef MicrostructureBase<dim>::MatrixDim model::DefectiveCrystal< _dim >::MatrixDim;
```


### typedef VectorDim

```cpp
typedef MicrostructureBase<dim>::VectorDim model::DefectiveCrystal< _dim >::VectorDim;
```


### typedef MicrostructureContainerType

```cpp
typedef MicrostructureContainer<_dim> model::DefectiveCrystal< _dim >::MicrostructureContainerType;
```


### typedef InclusionMicrostructureType

```cpp
typedef InclusionMicrostructure<dim> model::DefectiveCrystal< _dim >::InclusionMicrostructureType;
```


### typedef DislocationNetworkType

```cpp
typedef DislocationNetwork<dim> model::DefectiveCrystal< _dim >::DislocationNetworkType;
```


### typedef ClusterDynamicsType

```cpp
typedef ClusterDynamics<dim> model::DefectiveCrystal< _dim >::ClusterDynamicsType;
```


### typedef ElasticDeformationType

```cpp
typedef ElasticDeformation<dim> model::DefectiveCrystal< _dim >::ElasticDeformationType;
```


## Public Functions Documentation

### function DefectiveCrystal

```cpp
DefectiveCrystal(
    DislocationDynamicsBase< _dim > & ddBase_in
)
```


### function initializeConfiguration

```cpp
void initializeConfiguration(
    const DDconfigIO< dim > & configIO
)
```


### function runSteps

```cpp
void runSteps()
```


Runs a number of simulation time steps defined by simulationParameters.Nsteps


### function runSingleStep

```cpp
void runSingleStep()
```


### function dislocationNetwork

```cpp
const DislocationNetwork< _dim > & dislocationNetwork() const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =_dim;
```


-------------------------------

Updated on 2026-08-12 at 16:27:00 +0000
