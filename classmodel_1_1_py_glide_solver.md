---

![Diagram](images/classmodel_1_1_py_glide_solver__inherit__graph.jpg)
title: model::PyGlideSolver

---

# model::PyGlideSolver



 [More...](#detailed-description)


`#include <PyGlideSolver.h>`

Inherits from [model::DislocationGlideSolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_glide_solver_base), [model::DislocationVelocitySolverBase< DislocationNetworkType >](structmodel_1_1_dislocation_velocity_solver_base)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| Eigen::MatrixXd | **[updateUnconnectedNodePythonVelocity](classmodel_1_1_py_glide_solver#function-updateunconnectednodepythonvelocity)**(const Eigen::MatrixXd & nodePythonVelocity, const std::map< size_t, size_t > & removedNodeIDmap) const |
| Eigen::MatrixXd | **[updateBoundaryNodePythonVelocity](classmodel_1_1_py_glide_solver#function-updateboundarynodepythonvelocity)**(const Eigen::MatrixXd & nodePythonVelocity, const std::map< size_t, size_t > & removedNodeIDmap) const |
| | **[PyGlideSolver](classmodel_1_1_py_glide_solver#function-pyglidesolver)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN_in) |
| virtual Eigen::VectorXd | **[getNodeVelocities](classmodel_1_1_py_glide_solver#function-getnodevelocities)**() const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[pyModuleName](classmodel_1_1_py_glide_solver#variable-pymodulename)**  |
| pybind11::module | **[pyModule](classmodel_1_1_py_glide_solver#variable-pymodule)**  |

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


**Reimplements**: [model::DislocationVelocitySolverBase::getNodeVelocities](structmodel_1_1_dislocation_velocity_solver_base#function-getnodevelocities)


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

Updated on 2026-09-04 at 15:28:05 +0000
