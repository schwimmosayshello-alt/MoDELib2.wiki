---
title: model::DislocationGlideSolverFactory

---

# model::DislocationGlideSolverFactory



 [More...](#detailed-description)


`#include <DislocationGlideSolverFactory.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [DislocationGlideSolverBase](Classes/structmodel_1_1_dislocation_glide_solver_base.md)< [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) > > | **[getGlideSolver](Classes/structmodel_1_1_dislocation_glide_solver_factory.md#function-getglidesolver)**(const [DislocationNetworkType](Files/py_mo_d_e_lib_8cxx.md#typedef-dislocationnetworktype) & DN, const [std::string](Files/triangle_8cpp.md#variable-string) & solverType) |

## Detailed Description

```cpp
template <typename DislocationNetworkType >
struct model::DislocationGlideSolverFactory;
```

## Public Functions Documentation

### function getGlideSolver

```cpp
static std::shared_ptr< DislocationGlideSolverBase< DislocationNetworkType > > getGlideSolver(
    const DislocationNetworkType & DN,
    const std::string & solverType
)
```


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000