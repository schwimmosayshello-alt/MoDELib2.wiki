---
title: model::OnMaxAxis

---

# model::OnMaxAxis



 [More...](#detailed-description)


`#include <OnMaxAxis.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| template <typename FiniteElementType \> <br>| **[OnMaxAxis](Classes/classmodel_1_1_on_max_axis.md#function-onmaxaxis)**(const FiniteElementType & fe) |
| template <typename NodeType \> <br>bool | **[operator()](Classes/classmodel_1_1_on_max_axis.md#function-operator())**(const NodeType & node) const |

## Detailed Description

```cpp
template <int i>
class model::OnMaxAxis;
```

## Public Functions Documentation

### function OnMaxAxis

```cpp
template <typename FiniteElementType >
inline OnMaxAxis(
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

Updated on 2026-07-28 at 14:36:35 +0000