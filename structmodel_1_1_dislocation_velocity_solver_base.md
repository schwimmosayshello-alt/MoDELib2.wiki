---
title: model::DislocationVelocitySolverBase

---

# model::DislocationVelocitySolverBase



 [More...](#detailed-description)


`#include <DislocationVelocitySolverBase.h>`

Inherited by [model::DislocationClimbSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_climb_solver_base.md), [model::DislocationGlideSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_glide_solver_base.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationVelocitySolverBase](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-dislocationvelocitysolverbase)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| virtual | **[~DislocationVelocitySolverBase](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-~dislocationvelocitysolverbase)**() =default |
| virtual Eigen::VectorXd | **[getNodeVelocities](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-getnodevelocities)**() const =0 |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & | **[DN](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#variable-dn)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
struct model::DislocationVelocitySolverBase;
```

## Public Functions Documentation

### function DislocationVelocitySolverBase

```cpp
DislocationVelocitySolverBase(
    const DislocationNetworkType & DN_in
)
```


### function ~DislocationVelocitySolverBase

```cpp
virtual ~DislocationVelocitySolverBase() =default
```


### function getNodeVelocities

```cpp
virtual Eigen::VectorXd getNodeVelocities() const =0
```


**Reimplemented by**: [model::GalerkinClimbSolver::getNodeVelocities](Classes/classmodel_1_1_galerkin_climb_solver.md#function-getnodevelocities), [model::GalerkinGlideSolver::getNodeVelocities](Classes/classmodel_1_1_galerkin_glide_solver.md#function-getnodevelocities), [model::PyGlideSolver::getNodeVelocities](Classes/classmodel_1_1_py_glide_solver.md#function-getnodevelocities)


## Public Attributes Documentation

### variable DN

```cpp
const DislocationNetworkType & DN;
```


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000