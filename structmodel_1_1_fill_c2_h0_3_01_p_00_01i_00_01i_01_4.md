---

![Diagram](images/structmodel_1_1_fill_c2_h0_3_01_p_00_01i_00_01i_01_4__inherit__graph.jpg)
title: model::FillC2H0< P, i, i >

---

# model::FillC2H0< P, i, i >



 [More...](#detailed-description)


`#include <Coeff2Hermite.h>`

Inherits from [model::FillC2H0< P, i, i-1 >](structmodel_1_1_fill_c2_h0)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@1](structmodel_1_1_fill_c2_h0_3_01_p_00_01i_00_01i_01_4#enum-@1)** { j =i} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FillC2H0](structmodel_1_1_fill_c2_h0_3_01_p_00_01i_00_01i_01_4#function-fillc2h0)**(Eigen::Matrix< double,(P+1)/2,(P+1)> & C2H0) |

## Detailed Description

```cpp
template <short unsigned int P,
short unsigned int i>
struct model::FillC2H0< P, i, i >;
```

## Public Types Documentation

### enum @1

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| j | =i|   |




## Public Functions Documentation

### function FillC2H0

```cpp
inline FillC2H0(
    Eigen::Matrix< double,(P+1)/2,(P+1)> & C2H0
)
```


-------------------------------

Updated on 2026-08-28 at 17:55:27 +0000
