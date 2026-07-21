---
title: model::DislocationGlideSolverBase

---

# model::DislocationGlideSolverBase



 [More...](#detailed-description)


`#include <DislocationGlideSolverFactory.h>`

Inherits from [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md)

Inherited by [model::GalerkinGlideSolver< DislocationNetworkType >](Classes/classmodel_1_1_galerkin_glide_solver.md), [model::PyGlideSolver< DislocationNetworkType >](Classes/classmodel_1_1_py_glide_solver.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationGlideSolverBase](Classes/structmodel_1_1_dislocation_glide_solver_base.md#function-dislocationglidesolverbase)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN) |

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
struct model::DislocationGlideSolverBase;
```

## Public Functions Documentation

### function DislocationGlideSolverBase

```cpp
DislocationGlideSolverBase(
    const DislocationNetworkType & DN
)
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000