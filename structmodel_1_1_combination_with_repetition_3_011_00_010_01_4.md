---
title: model::CombinationWithRepetition< 1, 0 >

---

# model::CombinationWithRepetition< 1, 0 >






`#include <CombinationWithRepetition.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[N](Classes/structmodel_1_1_combination_with_repetition_3_011_00_010_01_4.md#variable-n)**  |
| constexpr int | **[k](Classes/structmodel_1_1_combination_with_repetition_3_011_00_010_01_4.md#variable-k)**  |
| constexpr int | **[value](Classes/structmodel_1_1_combination_with_repetition_3_011_00_010_01_4.md#variable-value)**  |

## Public Attributes Documentation

### variable N

```cpp
static constexpr int N =1;
```


### variable k

```cpp
static constexpr int k =0;
```


### variable value

```cpp
static constexpr int value =CTM::binomial(N+k-1,k);
```


-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000