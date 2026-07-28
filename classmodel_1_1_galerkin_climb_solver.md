---
title: model::GalerkinClimbSolver

---

# model::GalerkinClimbSolver



 [More...](#detailed-description)


`#include <GalerkinClimbSolver.h>`

Inherits from [model::DislocationClimbSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_climb_solver_base.md), [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md), std::vector< Eigen::Array< double, 1, ClusterDynamicsParameters< TypeTraits< DislocationNetworkType >::dim >::mSize > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GalerkinClimbSolver](Classes/classmodel_1_1_galerkin_climb_solver.md#function-galerkinclimbsolver)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & , const [ClusterDynamics](Classes/structmodel_1_1_cluster_dynamics.md)< dim > * const ) |
| virtual Eigen::VectorXd | **[getNodeVelocities](Classes/classmodel_1_1_galerkin_climb_solver.md#function-getnodevelocities)**() const override |
| virtual void | **[computeClimbScalarVelocities](Classes/classmodel_1_1_galerkin_climb_solver.md#function-computeclimbscalarvelocities)**(const bool & updateStiffness) override |

## Additional inherited members

**Public Types inherited from [model::DislocationClimbSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_climb_solver_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Array< double, 1, [ClusterDynamicsParameters](Classes/structmodel_1_1_cluster_dynamics_parameters.md)< [dim](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-dim) >::mSize > > | **[ScalarVelocitiesContainerType](Classes/structmodel_1_1_dislocation_climb_solver_base.md#typedef-scalarvelocitiescontainertype)**  |

**Public Functions inherited from [model::DislocationClimbSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_climb_solver_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationClimbSolverBase](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-dislocationclimbsolverbase)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN, const [ClusterDynamics](Classes/structmodel_1_1_cluster_dynamics.md)< [dim](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-dim) > * const CD_in) |
| double | **[getVclimbRef](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-getvclimbref)**() const |
| const [ScalarVelocitiesContainerType](Classes/structmodel_1_1_dislocation_climb_solver_base.md#typedef-scalarvelocitiescontainertype) & | **[scalarVelocities](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-scalarvelocities)**() const |
| [ScalarVelocitiesContainerType](Classes/structmodel_1_1_dislocation_climb_solver_base.md#typedef-scalarvelocitiescontainertype) & | **[scalarVelocities](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-scalarvelocities)**() |

**Public Attributes inherited from [model::DislocationClimbSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_climb_solver_base.md)**

|                | Name           |
| -------------- | -------------- |
| const double | **[glideEquilibriumRate](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-glideequilibriumrate)**  |
| const [ClusterDynamics](Classes/structmodel_1_1_cluster_dynamics.md)< [dim](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-dim) > *const | **[CD](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-cd)**  |
| const double | **[vClimbRef](Classes/structmodel_1_1_dislocation_climb_solver_base.md#variable-vclimbref)**  |

**Public Functions inherited from [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationVelocitySolverBase](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-dislocationvelocitysolverbase)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| virtual | **[~DislocationVelocitySolverBase](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-~dislocationvelocitysolverbase)**() =default |

**Public Attributes inherited from [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md)**

|                | Name           |
| -------------- | -------------- |
| const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & | **[DN](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#variable-dn)**  |


## Detailed Description

```cpp
template <typename DislocationNetworkType >
class model::GalerkinClimbSolver;
```

## Public Functions Documentation

### function GalerkinClimbSolver

```cpp
GalerkinClimbSolver(
    const DislocationNetworkType & ,
    const ClusterDynamics< dim > * const 
)
```


### function getNodeVelocities

```cpp
virtual Eigen::VectorXd getNodeVelocities() const override
```


**Reimplements**: [model::DislocationVelocitySolverBase::getNodeVelocities](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-getnodevelocities)


### function computeClimbScalarVelocities

```cpp
virtual void computeClimbScalarVelocities(
    const bool & updateStiffness
) override
```


**Reimplements**: [model::DislocationClimbSolverBase::computeClimbScalarVelocities](Classes/structmodel_1_1_dislocation_climb_solver_base.md#function-computeclimbscalarvelocities)


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000