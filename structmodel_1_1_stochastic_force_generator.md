---
title: model::StochasticForceGenerator

---

# model::StochasticForceGenerator






`#include <DislocationMobilityBase.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::default_random_engine | **[T](Classes/structmodel_1_1_stochastic_force_generator.md#typedef-t)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md#function-stochasticforcegenerator)**(const [DDtraitsIO](Classes/structmodel_1_1_d_dtraits_i_o.md) & traitsIO) |
| double | **[stochasticVelocity](Classes/structmodel_1_1_stochastic_force_generator.md#function-stochasticvelocity)**(const double & kB, const double & T, const double & B, const double & L, const double & dt) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [T](Classes/structmodel_1_1_stochastic_force_generator.md#typedef-t) > | **[generators](Classes/structmodel_1_1_stochastic_force_generator.md#variable-generators)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::normal_distribution< double > > | **[distributions](Classes/structmodel_1_1_stochastic_force_generator.md#variable-distributions)**  |
| const int | **[stochasticForceSeed](Classes/structmodel_1_1_stochastic_force_generator.md#variable-stochasticforceseed)**  |
| const int | **[seed](Classes/structmodel_1_1_stochastic_force_generator.md#variable-seed)**  |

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

Updated on 2026-07-23 at 17:34:06 +0000