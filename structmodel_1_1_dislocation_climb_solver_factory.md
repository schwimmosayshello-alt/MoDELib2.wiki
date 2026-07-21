---
title: model::DislocationClimbSolverFactory

---

# model::DislocationClimbSolverFactory



 [More...](#detailed-description)


`#include <DislocationClimbSolverFactory.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [DislocationClimbSolverBase](Classes/structmodel_1_1_dislocation_climb_solver_base.md)< [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) > > | **[getClimbSolver](Classes/structmodel_1_1_dislocation_climb_solver_factory.md#function-getclimbsolver)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN, const [std::string](Files/triangle_8cpp.md#variable-string) & solverType) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_dislocation_climb_solver_factory.md#variable-dim)**  |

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

Updated on 2026-07-21 at 19:07:54 +0000