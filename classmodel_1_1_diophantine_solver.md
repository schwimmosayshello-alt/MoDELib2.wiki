---
title: model::DiophantineSolver

---

# model::DiophantineSolver






`#include <DiophantineSolver.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| long int | **[extended_gcd](Classes/classmodel_1_1_diophantine_solver.md#function-extended-gcd)**(long int a, long int b, long int & x, long int & y) |
| void | **[solveDiophantine2vars](Classes/classmodel_1_1_diophantine_solver.md#function-solvediophantine2vars)**(long int a, long int b, long int c, long int & x, long int & y) |
| void | **[solveDiophantine3vars](Classes/classmodel_1_1_diophantine_solver.md#function-solvediophantine3vars)**(const Eigen::Matrix< long int, 3, 1 > & alphas, const long int t1, Eigen::Matrix< long int, 3, 1 > & sols) |

## Public Functions Documentation

### function extended_gcd

```cpp
static inline long int extended_gcd(
    long int a,
    long int b,
    long int & x,
    long int & y
)
```


### function solveDiophantine2vars

```cpp
static inline void solveDiophantine2vars(
    long int a,
    long int b,
    long int c,
    long int & x,
    long int & y
)
```


### function solveDiophantine3vars

```cpp
static inline void solveDiophantine3vars(
    const Eigen::Matrix< long int, 3, 1 > & alphas,
    const long int t1,
    Eigen::Matrix< long int, 3, 1 > & sols
)
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000