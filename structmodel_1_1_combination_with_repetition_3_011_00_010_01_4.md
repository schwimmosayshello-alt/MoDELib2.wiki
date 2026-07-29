---

![Diagram](images/structmodel_1_1_combination_with_repetition_3_011_00_010_01_4__coll__graph.jpg)
title: model::CombinationWithRepetition< 1, 0 >

---

# model::CombinationWithRepetition< 1, 0 >






`#include <CombinationWithRepetition.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[N](structmodel_1_1_combination_with_repetition_3_011_00_010_01_4#variable-n)**  |
| constexpr int | **[k](structmodel_1_1_combination_with_repetition_3_011_00_010_01_4#variable-k)**  |
| constexpr int | **[value](structmodel_1_1_combination_with_repetition_3_011_00_010_01_4#variable-value)**  |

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

Updated on 2026-07-29 at 15:53:54 +0000
