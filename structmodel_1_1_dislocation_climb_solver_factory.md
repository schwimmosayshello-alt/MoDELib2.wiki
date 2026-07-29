---

![Diagram](images/structmodel_1_1_dislocation_climb_solver_factory__coll__graph.jpg)
title: model::DislocationClimbSolverFactory

---

# model::DislocationClimbSolverFactory



 [More...](#detailed-description)


`#include <DislocationClimbSolverFactory.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [DislocationClimbSolverBase](structmodel_1_1_dislocation_climb_solver_base)< [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) > > | **[getClimbSolver](structmodel_1_1_dislocation_climb_solver_factory#function-getclimbsolver)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN, const [std::string](triangle_8cpp#variable-string) & solverType) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_dislocation_climb_solver_factory#variable-dim)**  |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
struct model::DislocationClimbSolverFactory;
```

## Public Functions Documentation

### function getClimbSolver

```cpp
static std::shared_ptr< DislocationClimbSolverBase< DislocationNetworkType > > getClimbSolver(
    const DislocationNetworkType & DN,
    const std::string & solverType
)
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =TypeTraits<DislocationNetworkType>::dim;
```


-------------------------------

Updated on 2026-07-29 at 15:47:12 +0000
