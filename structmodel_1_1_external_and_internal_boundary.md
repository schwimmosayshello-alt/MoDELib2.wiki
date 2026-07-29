---

![Diagram](images/structmodel_1_1_external_and_internal_boundary__coll__graph.jpg)
title: model::ExternalAndInternalBoundary

---

# model::ExternalAndInternalBoundary






`#include <ExternalAndInternalBoundary.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[ExternalAndInternalBoundary](structmodel_1_1_external_and_internal_boundary#function-externalandinternalboundary)**(const FiniteElementType & fe) |
| template <typename NodeType \> <br>bool | **[operator()](structmodel_1_1_external_and_internal_boundary#function-operator())**(const NodeType & node) const |

## Public Functions Documentation

### function ExternalAndInternalBoundary

```cpp
template <typename FiniteElementType >
inline ExternalAndInternalBoundary(
    const FiniteElementType & fe
)
```


### function operator()

```cpp
template <typename NodeType >
inline bool operator()(
    const NodeType & node
) const
```


-------------------------------

Updated on 2026-07-29 at 15:53:54 +0000
