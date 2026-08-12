---

![Diagram](images/classmodel_1_1_galerkin_climb_solver__inherit__graph.jpg)
title: model::GalerkinClimbSolver

---

# model::GalerkinClimbSolver



 [More...](#detailed-description)


`#include <GalerkinClimbSolver.h>`

Inherits from [model::DislocationClimbSolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_climb_solver_base), [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base), std::vector< Eigen::Array< double, 1, ClusterDynamicsParameters< TypeTraits< DislocationNetworkType >::dim >::mSize > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GalerkinClimbSolver](classmodel_1_1_galerkin_climb_solver#function-galerkinclimbsolver)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & , const [ClusterDynamics](structmodel_1_1_cluster_dynamics)< dim > * const ) |
| virtual Eigen::VectorXd | **[getNodeVelocities](classmodel_1_1_galerkin_climb_solver#function-getnodevelocities)**() const override |
| virtual void | **[computeClimbScalarVelocities](classmodel_1_1_galerkin_climb_solver#function-computeclimbscalarvelocities)**(const bool & updateStiffness) override |

## Additional inherited members

**Public Types inherited from [model::DislocationClimbSolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_climb_solver_base)**

|                | Name           |
| -------------- | -------------- |
| typedef [std::vector](infinite_displacement_8m#function-vector)< Eigen::Array< double, 1, [ClusterDynamicsParameters](structmodel_1_1_cluster_dynamics_parameters)< [dim](structmodel_1_1_dislocation_climb_solver_base#variable-dim) >::mSize > > | **[ScalarVelocitiesContainerType](structmodel_1_1_dislocation_climb_solver_base#typedef-scalarvelocitiescontainertype)**  |

**Public Functions inherited from [model::DislocationClimbSolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_climb_solver_base)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationClimbSolverBase](structmodel_1_1_dislocation_climb_solver_base#function-dislocationclimbsolverbase)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN, const [ClusterDynamics](structmodel_1_1_cluster_dynamics)< [dim](structmodel_1_1_dislocation_climb_solver_base#variable-dim) > * const CD_in) |
| double | **[getVclimbRef](structmodel_1_1_dislocation_climb_solver_base#function-getvclimbref)**() const |
| const [ScalarVelocitiesContainerType](structmodel_1_1_dislocation_climb_solver_base#typedef-scalarvelocitiescontainertype) & | **[scalarVelocities](structmodel_1_1_dislocation_climb_solver_base#function-scalarvelocities)**() const |
| [ScalarVelocitiesContainerType](structmodel_1_1_dislocation_climb_solver_base#typedef-scalarvelocitiescontainertype) & | **[scalarVelocities](structmodel_1_1_dislocation_climb_solver_base#function-scalarvelocities)**() |

**Public Attributes inherited from [model::DislocationClimbSolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_climb_solver_base)**

|                | Name           |
| -------------- | -------------- |
| const double | **[glideEquilibriumRate](structmodel_1_1_dislocation_climb_solver_base#variable-glideequilibriumrate)**  |
| const [ClusterDynamics](structmodel_1_1_cluster_dynamics)< [dim](structmodel_1_1_dislocation_climb_solver_base#variable-dim) > *const | **[CD](structmodel_1_1_dislocation_climb_solver_base#variable-cd)**  |
| const double | **[vClimbRef](structmodel_1_1_dislocation_climb_solver_base#variable-vclimbref)**  |

**Public Functions inherited from [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationVelocitySolverBase](structmodel_1_1_dislocation_velocity_solver_base#function-dislocationvelocitysolverbase)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| virtual | **[~DislocationVelocitySolverBase](structmodel_1_1_dislocation_velocity_solver_base#function-~dislocationvelocitysolverbase)**() =default |

**Public Attributes inherited from [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base)**

|                | Name           |
| -------------- | -------------- |
| const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & | **[DN](structmodel_1_1_dislocation_velocity_solver_base#variable-dn)**  |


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


**Reimplements**: [model::DislocationVelocitySolverBase::getNodeVelocities](structmodel_1_1_dislocation_velocity_solver_base#function-getnodevelocities)


### function computeClimbScalarVelocities

```cpp
virtual void computeClimbScalarVelocities(
    const bool & updateStiffness
) override
```


**Reimplements**: [model::DislocationClimbSolverBase::computeClimbScalarVelocities](structmodel_1_1_dislocation_climb_solver_base#function-computeclimbscalarvelocities)


-------------------------------

Updated on 2026-08-12 at 16:21:11 +0000
