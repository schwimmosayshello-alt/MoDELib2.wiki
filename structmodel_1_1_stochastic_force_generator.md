---

![Diagram](images/structmodel_1_1_stochastic_force_generator__coll__graph.jpg)
title: model::StochasticForceGenerator

---

# model::StochasticForceGenerator






`#include <DislocationMobilityBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::default_random_engine | **[T](structmodel_1_1_stochastic_force_generator#typedef-t)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StochasticForceGenerator](structmodel_1_1_stochastic_force_generator#function-stochasticforcegenerator)**(const [DDtraitsIO](structmodel_1_1_d_dtraits_i_o) & traitsIO) |
| double | **[stochasticVelocity](structmodel_1_1_stochastic_force_generator#function-stochasticvelocity)**(const double & kB, const double & T, const double & B, const double & L, const double & dt) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](infinite_displacement_8m#function-vector)< [T](structmodel_1_1_stochastic_force_generator#typedef-t) > | **[generators](structmodel_1_1_stochastic_force_generator#variable-generators)**  |
| [std::vector](infinite_displacement_8m#function-vector)< std::normal_distribution< double > > | **[distributions](structmodel_1_1_stochastic_force_generator#variable-distributions)**  |
| const int | **[stochasticForceSeed](structmodel_1_1_stochastic_force_generator#variable-stochasticforceseed)**  |
| const int | **[seed](structmodel_1_1_stochastic_force_generator#variable-seed)**  |

## Public Types Documentation

### typedef T

```cpp
typedef std::default_random_engine model::StochasticForceGenerator::T;
```


## Public Functions Documentation

### function StochasticForceGenerator

```cpp
StochasticForceGenerator(
    const DDtraitsIO & traitsIO
)
```


### function stochasticVelocity

```cpp
double stochasticVelocity(
    const double & kB,
    const double & T,
    const double & B,
    const double & L,
    const double & dt
)
```


## Public Attributes Documentation

### variable generators

```cpp
std::vector< T > generators;
```


### variable distributions

```cpp
std::vector< std::normal_distribution< double > > distributions;
```


### variable stochasticForceSeed

```cpp
const int stochasticForceSeed;
```


### variable seed

```cpp
const int seed;
```


-------------------------------

Updated on 2026-07-29 at 15:56:19 +0000
