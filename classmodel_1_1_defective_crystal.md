---
title: model::DefectiveCrystal

---

# model::DefectiveCrystal



 [More...](#detailed-description)


`#include <DefectiveCrystal.h>`

Inherits from [model::MicrostructureContainer< _dim >](Classes/structmodel_1_1_microstructure_container.md), [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md), std::vector< std::shared_ptr< MicrostructureBase< dim > > >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< [dim](Classes/classmodel_1_1_defective_crystal.md#variable-dim) >::[MatrixDim](Classes/classmodel_1_1_defective_crystal.md#typedef-matrixdim) | **[MatrixDim](Classes/classmodel_1_1_defective_crystal.md#typedef-matrixdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< [dim](Classes/classmodel_1_1_defective_crystal.md#variable-dim) >::[VectorDim](Classes/classmodel_1_1_defective_crystal.md#typedef-vectordim) | **[VectorDim](Classes/classmodel_1_1_defective_crystal.md#typedef-vectordim)**  |
| typedef [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< _dim > | **[MicrostructureContainerType](Classes/classmodel_1_1_defective_crystal.md#typedef-microstructurecontainertype)**  |
| typedef [InclusionMicrostructure](Classes/structmodel_1_1_inclusion_microstructure.md)< [dim](Classes/classmodel_1_1_defective_crystal.md#variable-dim) > | **[InclusionMicrostructureType](Classes/classmodel_1_1_defective_crystal.md#typedef-inclusionmicrostructuretype)**  |
| typedef [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< [dim](Classes/classmodel_1_1_defective_crystal.md#variable-dim) > | **[DislocationNetworkType](Classes/classmodel_1_1_defective_crystal.md#typedef-dislocationnetworktype)**  |
| typedef [ClusterDynamics](Classes/structmodel_1_1_cluster_dynamics.md)< [dim](Classes/classmodel_1_1_defective_crystal.md#variable-dim) > | **[ClusterDynamicsType](Classes/classmodel_1_1_defective_crystal.md#typedef-clusterdynamicstype)**  |
| typedef [ElasticDeformation](Classes/structmodel_1_1_elastic_deformation.md)< [dim](Classes/classmodel_1_1_defective_crystal.md#variable-dim) > | **[ElasticDeformationType](Classes/classmodel_1_1_defective_crystal.md#typedef-elasticdeformationtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DefectiveCrystal](Classes/classmodel_1_1_defective_crystal.md#function-defectivecrystal)**([DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< _dim > & ddBase_in) |
| void | **[initializeConfiguration](Classes/classmodel_1_1_defective_crystal.md#function-initializeconfiguration)**(const [DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< [dim](Classes/classmodel_1_1_defective_crystal.md#variable-dim) > & configIO) |
| void | **[runSteps](Classes/classmodel_1_1_defective_crystal.md#function-runsteps)**() |
| void | **[runSingleStep](Classes/classmodel_1_1_defective_crystal.md#function-runsinglestep)**() |
| const [DislocationNetwork](Classes/classmodel_1_1_dislocation_network.md)< _dim > & | **[dislocationNetwork](Classes/classmodel_1_1_defective_crystal.md#function-dislocationnetwork)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/classmodel_1_1_defective_crystal.md#variable-dim)**  |

## Additional inherited members

**Public Types inherited from [model::MicrostructureContainer< _dim >](Classes/structmodel_1_1_microstructure_container.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_microstructure_container.md#typedef-elementtype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) | **[NodeType](Classes/structmodel_1_1_microstructure_container.md#typedef-nodetype)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) | **[SimplexDim](Classes/structmodel_1_1_microstructure_container.md#typedef-simplexdim)**  |
| typedef [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim >::[VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[VectorMSize](Classes/structmodel_1_1_microstructure_container.md#typedef-vectormsize)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::shared_ptr< [MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md)< dim > > > | **[BaseContainerType](Classes/structmodel_1_1_microstructure_container.md#typedef-basecontainertype)**  |

**Public Functions inherited from [model::MicrostructureContainer< _dim >](Classes/structmodel_1_1_microstructure_container.md)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md#function-microstructurecontainer)**([DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & ddBase_in) |
| const [BaseContainerType](Classes/structmodel_1_1_microstructure_container.md#typedef-basecontainertype) & | **[microstructures](Classes/structmodel_1_1_microstructure_container.md#function-microstructures)**() const |
| [BaseContainerType](Classes/structmodel_1_1_microstructure_container.md#typedef-basecontainertype) & | **[microstructures](Classes/structmodel_1_1_microstructure_container.md#function-microstructures)**() |
| virtual void | **[solve](Classes/structmodel_1_1_microstructure_container.md#function-solve)**() override |
| virtual void | **[reSolve](Classes/structmodel_1_1_microstructure_container.md#function-resolve)**() override |
| virtual double | **[getDt](Classes/structmodel_1_1_microstructure_container.md#function-getdt)**() const override |
| virtual void | **[output](Classes/structmodel_1_1_microstructure_container.md#function-output)**([DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const override |
| virtual void | **[updateConfiguration](Classes/structmodel_1_1_microstructure_container.md#function-updateconfiguration)**() override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/structmodel_1_1_microstructure_container.md#function-averageplasticdistortion)**() const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/structmodel_1_1_microstructure_container.md#function-averageplasticdistortionrate)**() const override |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[displacement](Classes/structmodel_1_1_microstructure_container.md#function-displacement)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_microstructure_container.md#function-stress)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averageStress](Classes/structmodel_1_1_microstructure_container.md#function-averagestress)**() const override |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/structmodel_1_1_microstructure_container.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| virtual [VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[mobileConcentration](Classes/structmodel_1_1_microstructure_container.md#function-mobileconcentration)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const guess) const override |
| template <typename MicrostructureType \> <br>std::set< std::shared_ptr< MicrostructureType > > | **[getTypedMicrostructures](Classes/structmodel_1_1_microstructure_container.md#function-gettypedmicrostructures)**() const |
| template <typename MicrostructureType \> <br>std::shared_ptr< MicrostructureType > | **[getUniqueTypedMicrostructure](Classes/structmodel_1_1_microstructure_container.md#function-getuniquetypedmicrostructure)**() const |

**Public Attributes inherited from [model::MicrostructureContainer< _dim >](Classes/structmodel_1_1_microstructure_container.md)**

|                | Name           |
| -------------- | -------------- |
| [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim > & | **[ddBase](Classes/structmodel_1_1_microstructure_container.md#variable-ddbase)**  |

**Public Types inherited from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [Simplex](Classes/classmodel_1_1_simplex.md)< dim, dim > | **[SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim)**  |
| typedef [DislocationDynamicsBase](Classes/structmodel_1_1_dislocation_dynamics_base.md)< dim >::[ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) | **[ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype)**  |
| typedef [FiniteElement](Classes/classmodel_1_1_finite_element.md)< [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) > | **[FiniteElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-finiteelementtype)**  |
| typedef ElementType::NodeType | **[NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype)**  |
| typedef Eigen::Matrix< double, [mSize](Classes/structmodel_1_1_microstructure_base.md#variable-msize), 1 > | **[VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize)**  |

**Public Functions inherited from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md#function-microstructurebase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & tag_in, [MicrostructureContainer](Classes/structmodel_1_1_microstructure_container.md)< dim > & m_in) |
| virtual | **[~MicrostructureBase](Classes/structmodel_1_1_microstructure_base.md#function-~microstructurebase)**() =default |
| double | **[timeSinceLastUpdate](Classes/structmodel_1_1_microstructure_base.md#function-timesincelastupdate)**() const |
| std::set< const [Grain](Classes/classmodel_1_1_grain.md)< dim > * > | **[pointGrains](Classes/structmodel_1_1_microstructure_base.md#function-pointgrains)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & x, const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) *const node, const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) *const ele, const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) *const guess) const |
| virtual void | **[solve](Classes/structmodel_1_1_microstructure_base.md#function-solve)**() =0 |
| virtual void | **[reSolve](Classes/structmodel_1_1_microstructure_base.md#function-resolve)**() =0 |
| virtual double | **[getDt](Classes/structmodel_1_1_microstructure_base.md#function-getdt)**() const =0 |
| virtual void | **[output](Classes/structmodel_1_1_microstructure_base.md#function-output)**([DDconfigIO](Classes/classmodel_1_1_d_dconfig_i_o.md)< dim > & configIO, [DDauxIO](Classes/structmodel_1_1_d_daux_i_o.md)< dim > & auxIO, std::ofstream & f_file, std::ofstream & F_labels) const =0 |
| virtual void | **[updateConfiguration](Classes/structmodel_1_1_microstructure_base.md#function-updateconfiguration)**() =0 |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortion](Classes/structmodel_1_1_microstructure_base.md#function-averageplasticdistortion)**() const =0 |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averagePlasticDistortionRate](Classes/structmodel_1_1_microstructure_base.md#function-averageplasticdistortionrate)**() const =0 |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[displacement](Classes/structmodel_1_1_microstructure_base.md#function-displacement)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const =0 |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[stress](Classes/structmodel_1_1_microstructure_base.md#function-stress)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const =0 |
| virtual [MatrixDim](Classes/structmodel_1_1_microstructure_base.md#typedef-matrixdim) | **[averageStress](Classes/structmodel_1_1_microstructure_base.md#function-averagestress)**() const =0 |
| virtual [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) | **[inelasticDisplacementRate](Classes/structmodel_1_1_microstructure_base.md#function-inelasticdisplacementrate)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const =0 |
| virtual [VectorMSize](Classes/structmodel_1_1_microstructure_base.md#typedef-vectormsize) | **[mobileConcentration](Classes/structmodel_1_1_microstructure_base.md#function-mobileconcentration)**(const [VectorDim](Classes/structmodel_1_1_microstructure_base.md#typedef-vectordim) & , const [NodeType](Classes/structmodel_1_1_microstructure_base.md#typedef-nodetype) * const , const [ElementType](Classes/structmodel_1_1_microstructure_base.md#typedef-elementtype) * const , const [SimplexDim](Classes/structmodel_1_1_microstructure_base.md#typedef-simplexdim) * const ) const =0 |
| Eigen::Matrix< double, Eigen::Dynamic, dim > | **[displacement](Classes/structmodel_1_1_microstructure_base.md#function-displacement)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points) const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, dim, dim > > | **[stress](Classes/structmodel_1_1_microstructure_base.md#function-stress)**(Eigen::Ref< const Eigen::Matrix< double, Eigen::Dynamic, dim >> points) const |

**Public Attributes inherited from [model::MicrostructureBase< dim >](Classes/structmodel_1_1_microstructure_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[mSize](Classes/structmodel_1_1_microstructure_base.md#variable-msize)**  |
| constexpr int | **[iSize](Classes/structmodel_1_1_microstructure_base.md#variable-isize)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[tag](Classes/structmodel_1_1_microstructure_base.md#variable-tag)**  |
| [MicrostructureContainerType](Classes/structmodel_1_1_microstructure_base.md#typedef-microstructurecontainertype) & | **[microstructures](Classes/structmodel_1_1_microstructure_base.md#variable-microstructures)**  |
| double | **[lastUpdateTime](Classes/structmodel_1_1_microstructure_base.md#variable-lastupdatetime)**  |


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

Updated on 2026-07-21 at 18:47:51 +0000