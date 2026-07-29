---

![Diagram](images/structmodel_1_1_fourier_interpolant__coll__graph.jpg)
title: model::FourierInterpolant

---

# model::FourierInterpolant






`#include <FourierInterpolant.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FourierInterpolant](structmodel_1_1_fourier_interpolant#function-fourierinterpolant)**(const Eigen::Matrix< double, Eigen::Dynamic, 2 > & XiFi, const Eigen::Matrix< double, Eigen::Dynamic, 2 > & XidFi) |
| double | **[f](structmodel_1_1_fourier_interpolant#function-f)**(const double & x) const |
| Eigen::VectorXd | **[getW](structmodel_1_1_fourier_interpolant#function-getw)**(const Eigen::VectorXd & Xi) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, Eigen::Dynamic, 2 > | **[XiYi](structmodel_1_1_fourier_interpolant#variable-xiyi)**  |
| const Eigen::VectorXd | **[W](structmodel_1_1_fourier_interpolant#variable-w)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
