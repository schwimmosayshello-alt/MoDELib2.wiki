---

![Diagram](images/structmodel_1_1_sym_tensor_to_voigt__coll__graph.jpg)
title: model::SymTensorToVoigt

---

# model::SymTensorToVoigt



 [More...](#detailed-description)


`#include <SymTensorToVoigt.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| int | **[t2v](structmodel_1_1_sym_tensor_to_voigt#function-t2v)**(const int & i, const int & j) |

## Detailed Description

```cpp
template <int dim>
struct model::SymTensorToVoigt;
```

## Public Functions Documentation

### function t2v

```cpp
static inline int t2v(
    const int & i,
    const int & j
)
```


Lower diagonals have equation i=j+k. The k-th diagaonl has dim-k elements. So, letting k=i-j, the return is k*dim-k*(k-1)/2+j


-------------------------------

Updated on 2026-07-29 at 15:38:55 +0000
