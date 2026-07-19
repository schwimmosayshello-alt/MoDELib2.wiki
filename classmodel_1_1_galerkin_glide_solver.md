---
title: model::GalerkinGlideSolver

---

# model::GalerkinGlideSolver



 [More...](#detailed-description)


`#include <GalerkinGlideSolver.h>`

Inherits from [model::DislocationGlideSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_glide_solver_base.md), [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GalerkinGlideSolver](Classes/classmodel_1_1_galerkin_glide_solver.md#function-galerkinglidesolver)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| virtual Eigen::VectorXd | **[getNodeVelocities](Classes/classmodel_1_1_galerkin_glide_solver.md#function-getnodevelocities)**() const override |

## Additional inherited members

**Public Functions inherited from [model::DislocationGlideSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_glide_solver_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationGlideSolverBase](Classes/structmodel_1_1_dislocation_glide_solver_base.md#function-dislocationglidesolverbase)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN) |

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
class model::GalerkinGlideSolver;
```

## Public Functions Documentation

### function GalerkinGlideSolver

```cpp
GalerkinGlideSolver(
    const DislocationNetworkType & DN_in
)
```


### function getNodeVelocities

```cpp
virtual Eigen::VectorXd getNodeVelocities() const override
```


**Reimplements**: [model::DislocationVelocitySolverBase::getNodeVelocities](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-getnodevelocities)


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000