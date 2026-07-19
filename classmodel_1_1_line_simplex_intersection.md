---
title: model::LineSimplexIntersection

---

# model::LineSimplexIntersection



 [More...](#detailed-description)


`#include <LineSimplexIntersection.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::map< float, VectorDim > | **[lineTriangleIntersection](Classes/classmodel_1_1_line_simplex_intersection.md#function-linetriangleintersection)**(const VectorDim & X, const VectorDim & s, const VectorDim & P1, const VectorDim & P2, const VectorDim & P3) |

## Detailed Description

```cpp
template <int dim>
class model::LineSimplexIntersection;
```

## Public Functions Documentation

### function lineTriangleIntersection

```cpp
static std::map< float, VectorDim > lineTriangleIntersection(
    const VectorDim & X,
    const VectorDim & s,
    const VectorDim & P1,
    const VectorDim & P2,
    const VectorDim & P3
)
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000