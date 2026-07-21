---
title: model::FourierInterpolant

---

# model::FourierInterpolant






`#include <FourierInterpolant.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FourierInterpolant](Classes/structmodel_1_1_fourier_interpolant.md#function-fourierinterpolant)**(const Eigen::Matrix< double, Eigen::Dynamic, 2 > & XiFi, const Eigen::Matrix< double, Eigen::Dynamic, 2 > & XidFi) |
| double | **[f](Classes/structmodel_1_1_fourier_interpolant.md#function-f)**(const double & x) const |
| Eigen::VectorXd | **[getW](Classes/structmodel_1_1_fourier_interpolant.md#function-getw)**(const Eigen::VectorXd & Xi) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[XiYi](Classes/structmodel_1_1_fourier_interpolant.md#variable-xiyi)**  |
| const Eigen::VectorXd | **[W](Classes/structmodel_1_1_fourier_interpolant.md#variable-w)**  |

## Public Functions Documentation

### function FourierInterpolant

```cpp
FourierInterpolant(
    const Eigen::Matrix< double, Eigen::Dynamic, 2 > & XiFi,
    const Eigen::Matrix< double, Eigen::Dynamic, 2 > & XidFi
)
```


### function f

```cpp
double f(
    const double & x
) const
```


### function getW

```cpp
static Eigen::VectorXd getW(
    const Eigen::VectorXd & Xi
)
```


## Public Attributes Documentation

### variable XiYi

```cpp
const Eigen::Matrix< double, Eigen::Dynamic, 2 > XiYi;
```


### variable W

```cpp
const Eigen::VectorXd W;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000