---

![Diagram](images/structmodel_1_1_dislocation_glide_solver_factory__coll__graph.jpg)
title: model::DislocationGlideSolverFactory

---

# model::DislocationGlideSolverFactory



 [More...](#detailed-description)


`#include <DislocationGlideSolverFactory.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [DislocationGlideSolverBase](structmodel_1_1_dislocation_glide_solver_base)< [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) > > | **[getGlideSolver](structmodel_1_1_dislocation_glide_solver_factory#function-getglidesolver)**(const [DislocationNetworkType](py_mo_d_e_lib_8cxx#typedef-dislocationnetworktype) & DN, const [std::string](triangle_8cpp#variable-string) & solverType) |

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

Updated on 2026-07-29 at 15:38:55 +0000
