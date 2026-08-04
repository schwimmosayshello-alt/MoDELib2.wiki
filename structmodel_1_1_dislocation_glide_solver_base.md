---

![Diagram](images/structmodel_1_1_dislocation_glide_solver_base__inherit__graph.jpg)
title: model::DislocationGlideSolverBase

---

# model::DislocationGlideSolverBase



 [More...](#detailed-description)


`#include <DislocationGlideSolverFactory.h>`

Inherits from [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base)

Inherited by [model::GalerkinGlideSolver< DislocationNetworkType >](classmodel_1_1_galerkin_glide_solver), [model::PyGlideSolver< DislocationNetworkType >](classmodel_1_1_py_glide_solver)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DislocationGlideSolverBase](structmodel_1_1_dislocation_glide_solver_base#function-dislocationglidesolverbase)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN) |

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

Updated on 2026-08-04 at 19:58:17 +0000
