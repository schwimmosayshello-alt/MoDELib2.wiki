---
title: model::CombinationWithRepetition< _N, 0 >

---

# model::CombinationWithRepetition< _N, 0 >



 [More...](#detailed-description)


`#include <CombinationWithRepetition.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[N](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4.md#variable-n)**  |
| constexpr int | **[k](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4.md#variable-k)**  |
| constexpr int | **[value](Classes/structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4.md#variable-value)**  |

## Detailed Description

```cpp
template <int _N>
struct model::CombinationWithRepetition< _N, 0 >;
```

## Public Attributes Documentation

### variable N

```cpp
static constexpr int N =_N;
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

Updated on 2026-07-21 at 18:38:11 +0000