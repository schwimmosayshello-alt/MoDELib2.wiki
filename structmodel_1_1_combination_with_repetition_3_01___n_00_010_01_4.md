---

![Diagram](images/structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4__coll__graph.jpg)
title: model::CombinationWithRepetition< _N, 0 >

---

# model::CombinationWithRepetition< _N, 0 >



 [More...](#detailed-description)


`#include <CombinationWithRepetition.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[N](structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4#variable-n)**  |
| constexpr int | **[k](structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4#variable-k)**  |
| constexpr int | **[value](structmodel_1_1_combination_with_repetition_3_01___n_00_010_01_4#variable-value)**  |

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

Updated on 2026-07-29 at 15:38:56 +0000
