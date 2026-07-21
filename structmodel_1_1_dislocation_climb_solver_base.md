---
title: model::DislocationClimbSolverBase

---

# model::DislocationClimbSolverBase



 [More...](#detailed-description)


`#include <DislocationClimbSolverFactory.h>`

Inherits from [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md), std::vector< Eigen::Array< double, 1, ClusterDynamicsParameters< TypeTraits< DislocationNetworkType >::dim >::mSize > >

Inherited by [model::GalerkinClimbSolver< DislocationNetworkType >](Classes/classmodel_1_1_galerkin_climb_solver.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Array< double, 1, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< [dim](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-dim) >::mSize > > | **[ScalarVelocitiesContainerType](Classes/structmodel_1_1_dislocation_climb_solver_base.md#typedef-scalarvelocitiescontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationClimbSolverBase](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-dislocationclimbsolverbase)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN, const [ClusterDynamics](Classes/structmodel_1_1_cluster_dynamics.md)< [dim](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-dim) > * const CD_in) |
| double | **[getVclimbRef](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-getvclimbref)**() const |
| virtual void | **[computeClimbScalarVelocities](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-computeclimbscalarvelocities)**(const bool & updateStiffness) =0 |
| const [ScalarVelocitiesContainerType](Classes/structmodel_1_1_dislocation_climb_solver_base.md#typedef-scalarvelocitiescontainertype) & | **[scalarVelocities](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-scalarvelocities)**() const |
| [ScalarVelocitiesContainerType](Classes/structmodel_1_1_dislocation_climb_solver_base.md#typedef-scalarvelocitiescontainertype) & | **[scalarVelocities](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-scalarvelocities)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-dim)**  |
| const double | **[glideEquilibriumRate](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-glideequilibriumrate)**  |
| const [ClusterDynamics](Classes/structmodel_1_1_cluster_dynamics.md)< [dim](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-dim) > *const | **[CD](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-cd)**  |
| const double | **[vClimbRef](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-vclimbref)**  |

## Additional inherited members

**Public Functions inherited from [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationVelocitySolverBase](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-dislocationvelocitysolverbase)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| virtual | **[~DislocationVelocitySolverBase](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-~dislocationvelocitysolverbase)**() =default |
| virtual Eigen::VectorXd | **[getNodeVelocities](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-getnodevelocities)**() const =0 |

**Public Attributes inherited from [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & | **[DN](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#variable-dn)**  |


## Detailed Description

```cpp
template <typename DislocationNetworkType >
struct model::DislocationClimbSolverBase;
```

## Public Types Documentation

### typedef ScalarVelocitiesContainerType

```cpp
typedef std::vector<Eigen::Array<double,1,ClusterDynamicsParameters<dim>::mSize> > model::DislocationClimbSolverBase< DislocationNetworkType >::ScalarVelocitiesContainerType;
```


## Public Functions Documentation

### function DislocationClimbSolverBase

```cpp
DislocationClimbSolverBase(
    const DislocationNetworkType & DN,
    const ClusterDynamics< dim > * const CD_in
)
```


### function getVclimbRef

```cpp
double getVclimbRef() const
```


### function computeClimbScalarVelocities

```cpp
virtual void computeClimbScalarVelocities(
    const bool & updateStiffness
) =0
```


**Reimplemented by**: [model::GalerkinClimbSolver::computeClimbScalarVelocities](Classes/classmodel_1_1_galerkin_climb_solver.md#function-computeclimbscalarvelocities)


### function scalarVelocities

```cpp
const ScalarVelocitiesContainerType & scalarVelocities() const
```


### function scalarVelocities

```cpp
ScalarVelocitiesContainerType & scalarVelocities()
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =TypeTraits<DislocationNetworkType>::dim;
```


### variable glideEquilibriumRate

```cpp
const double glideEquilibriumRate;
```


### variable CD

```cpp
const ClusterDynamics< dim > *const CD;
```


### variable vClimbRef

```cpp
const double vClimbRef;
```


-------------------------------

Updated on 2026-07-21 at 18:47:51 +0000