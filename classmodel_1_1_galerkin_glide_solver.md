---

![Diagram](images/classmodel_1_1_galerkin_glide_solver__inherit__graph.jpg)
title: model::GalerkinGlideSolver

---

# model::GalerkinGlideSolver



 [More...](#detailed-description)


`#include <GalerkinGlideSolver.h>`

Inherits from [model::DislocationGlideSolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_glide_solver_base), [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GalerkinGlideSolver](classmodel_1_1_galerkin_glide_solver#function-galerkinglidesolver)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| virtual Eigen::VectorXd | **[getNodeVelocities](classmodel_1_1_galerkin_glide_solver#function-getnodevelocities)**() const override |

## Additional inherited members

**Public Functions inherited from [model::DislocationGlideSolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_glide_solver_base)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationGlideSolverBase](structmodel_1_1_dislocation_glide_solver_base#function-dislocationglidesolverbase)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN) |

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


**Reimplements**: [model::DislocationVelocitySolverBase::getNodeVelocities](structmodel_1_1_dislocation_velocity_solver_base#function-getnodevelocities)


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
