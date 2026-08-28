---

![Diagram](images/structmodel_1_1_dislocation_climb_solver_base__inherit__graph.jpg)
title: model::DislocationClimbSolverBase

---

# model::DislocationClimbSolverBase



 [More...](#detailed-description)


`#include <DislocationClimbSolverFactory.h>`

Inherits from [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base), std::vector< Eigen::Array< double, 1, ClusterDynamicsParameters< TypeTraits< DislocationNetworkType >::dim >::mSize > >

Inherited by [model::GalerkinClimbSolver< DislocationNetworkType >](classmodel_1_1_galerkin_climb_solver)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [std::vector](infinite_displacement_8m#function-vector)< Eigen::Array< double, 1, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< [dim](structmodel_1_1_dislocation_climb_solver_base#variable-dim) >::mSize > > | **[ScalarVelocitiesContainerType](structmodel_1_1_dislocation_climb_solver_base#typedef-scalarvelocitiescontainertype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationClimbSolverBase](structmodel_1_1_dislocation_climb_solver_base#function-dislocationclimbsolverbase)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN, const [ClusterDynamics](structmodel_1_1_cluster_dynamics)< [dim](structmodel_1_1_dislocation_climb_solver_base#variable-dim) > * const CD_in) |
| double | **[getVclimbRef](structmodel_1_1_dislocation_climb_solver_base#function-getvclimbref)**() const |
| virtual void | **[computeClimbScalarVelocities](structmodel_1_1_dislocation_climb_solver_base#function-computeclimbscalarvelocities)**(const bool & updateStiffness) =0 |
| const [ScalarVelocitiesContainerType](structmodel_1_1_dislocation_climb_solver_base#typedef-scalarvelocitiescontainertype) & | **[scalarVelocities](structmodel_1_1_dislocation_climb_solver_base#function-scalarvelocities)**() const |
| [ScalarVelocitiesContainerType](structmodel_1_1_dislocation_climb_solver_base#typedef-scalarvelocitiescontainertype) & | **[scalarVelocities](structmodel_1_1_dislocation_climb_solver_base#function-scalarvelocities)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_dislocation_climb_solver_base#variable-dim)**  |
| const double | **[glideEquilibriumRate](structmodel_1_1_dislocation_climb_solver_base#variable-glideequilibriumrate)**  |
| const [ClusterDynamics](structmodel_1_1_cluster_dynamics)< [dim](structmodel_1_1_dislocation_climb_solver_base#variable-dim) > *const | **[CD](structmodel_1_1_dislocation_climb_solver_base#variable-cd)**  |
| const double | **[vClimbRef](structmodel_1_1_dislocation_climb_solver_base#variable-vclimbref)**  |

## Additional inherited members

**Public Functions inherited from [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationVelocitySolverBase](structmodel_1_1_dislocation_velocity_solver_base#function-dislocationvelocitysolverbase)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| virtual | **[~DislocationVelocitySolverBase](structmodel_1_1_dislocation_velocity_solver_base#function-~dislocationvelocitysolverbase)**() =default |
| virtual Eigen::VectorXd | **[getNodeVelocities](structmodel_1_1_dislocation_velocity_solver_base#function-getnodevelocities)**() const =0 |

**Public Attributes inherited from [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base)**

|                | Name           |
| -------------- | -------------- |
| const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & | **[DN](structmodel_1_1_dislocation_velocity_solver_base#variable-dn)**  |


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


**Reimplemented by**: [model::GalerkinClimbSolver::computeClimbScalarVelocities](classmodel_1_1_galerkin_climb_solver#function-computeclimbscalarvelocities)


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

Updated on 2026-08-28 at 17:55:26 +0000
