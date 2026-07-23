---
title: model::PyGlideSolver

---

# model::PyGlideSolver



 [More...](#detailed-description)


`#include <PyGlideSolver.h>`

Inherits from [model::DislocationGlideSolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_glide_solver_base.md), [model::DislocationVelocitySolverBase< DislocationNetworkType >](Classes/structmodel_1_1_dislocation_velocity_solver_base.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::MatrixXd | **[updateUnconnectedNodePythonVelocity](Classes/classmodel_1_1_py_glide_solver.md#function-updateunconnectednodepythonvelocity)**(const Eigen::MatrixXd & nodePythonVelocity, const std::map< size_t, size_t > & removedNodeIDmap) const |
| Eigen::MatrixXd | **[updateBoundaryNodePythonVelocity](Classes/classmodel_1_1_py_glide_solver.md#function-updateboundarynodepythonvelocity)**(const Eigen::MatrixXd & nodePythonVelocity, const std::map< size_t, size_t > & removedNodeIDmap) const |
| | **[PyGlideSolver](Classes/classmodel_1_1_py_glide_solver.md#function-pyglidesolver)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN_in) |
| virtual Eigen::VectorXd | **[getNodeVelocities](Classes/classmodel_1_1_py_glide_solver.md#function-getnodevelocities)**() const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[pyModuleName](Classes/classmodel_1_1_py_glide_solver.md#variable-pymodulename)**  |
| pybind11::module | **[pyModule](Classes/classmodel_1_1_py_glide_solver.md#variable-pymodule)**  |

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
class model::PyGlideSolver;
```

## Public Functions Documentation

### function updateUnconnectedNodePythonVelocity

```cpp
Eigen::MatrixXd updateUnconnectedNodePythonVelocity(
    const Eigen::MatrixXd & nodePythonVelocity,
    const std::map< size_t, size_t > & removedNodeIDmap
) const
```


### function updateBoundaryNodePythonVelocity

```cpp
Eigen::MatrixXd updateBoundaryNodePythonVelocity(
    const Eigen::MatrixXd & nodePythonVelocity,
    const std::map< size_t, size_t > & removedNodeIDmap
) const
```


### function PyGlideSolver

```cpp
PyGlideSolver(
    const DislocationNetworkType & DN_in
)
```


### function getNodeVelocities

```cpp
virtual Eigen::VectorXd getNodeVelocities() const override
```


**Reimplements**: [model::DislocationVelocitySolverBase::getNodeVelocities](Classes/structmodel_1_1_dislocation_velocity_solver_base.md#function-getnodevelocities)


## Public Attributes Documentation

### variable pyModuleName

```cpp
const std::string pyModuleName;
```


### variable pyModule

```cpp
pybind11::module pyModule;
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000