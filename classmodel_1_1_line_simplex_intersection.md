---

![Diagram](images/classmodel_1_1_line_simplex_intersection__coll__graph.jpg)
title: model::LineSimplexIntersection

---

# model::LineSimplexIntersection



 [More...](#detailed-description)


`#include <LineSimplexIntersection.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::map< float, VectorDim > | **[lineTriangleIntersection](classmodel_1_1_line_simplex_intersection#function-linetriangleintersection)**(const VectorDim & X, const VectorDim & s, const VectorDim & P1, const VectorDim & P2, const VectorDim & P3) |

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

Updated on 2026-07-29 at 15:56:19 +0000
