---
title: model::UniformController

---

# model::UniformController



 [More...](#detailed-description)


`#include <UniformController.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, voigtSize, 1 > | **[VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt)**  |
| typedef Eigen::Matrix< double, voigtSize, voigtSize > | **[MatrixVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-matrixvoigt)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[UniformController](Classes/structmodel_1_1_uniform_controller.md#function-uniformcontroller)**(const double & t0_in, const [MatrixVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-matrixvoigt) & A_in, const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) & alpha_in, const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) & g0_in, const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) & g0Dot_in, const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) & f0_in, const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) & f0Dot_in) |
| [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) | **[flux](Classes/structmodel_1_1_uniform_controller.md#function-flux)**(const double & t) const |
| [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) | **[grad](Classes/structmodel_1_1_uniform_controller.md#function-grad)**(const double & t) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[t0](Classes/structmodel_1_1_uniform_controller.md#variable-t0)**  |
| const [MatrixVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-matrixvoigt) | **[A](Classes/structmodel_1_1_uniform_controller.md#variable-a)**  |
| const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) | **[alpha](Classes/structmodel_1_1_uniform_controller.md#variable-alpha)**  |
| const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) | **[g0](Classes/structmodel_1_1_uniform_controller.md#variable-g0)**  |
| const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) | **[g0Dot](Classes/structmodel_1_1_uniform_controller.md#variable-g0dot)**  |
| const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) | **[f0](Classes/structmodel_1_1_uniform_controller.md#variable-f0)**  |
| const [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) | **[f0Dot](Classes/structmodel_1_1_uniform_controller.md#variable-f0dot)**  |
| const [MatrixVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-matrixvoigt) | **[D](Classes/structmodel_1_1_uniform_controller.md#variable-d)**  |
| const [MatrixVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-matrixvoigt) | **[MG](Classes/structmodel_1_1_uniform_controller.md#variable-mg)**  |
| const [MatrixVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-matrixvoigt) | **[MF](Classes/structmodel_1_1_uniform_controller.md#variable-mf)**  |
| [VectorVoigt](Classes/structmodel_1_1_uniform_controller.md#typedef-vectorvoigt) | **[gs](Classes/structmodel_1_1_uniform_controller.md#variable-gs)**  |

## Detailed Description

```cpp
template <int voigtSize>
struct model::UniformController;
```

## Public Types Documentation

### typedef VectorVoigt

```cpp
typedef Eigen::Matrix<double,voigtSize,1> model::UniformController< voigtSize >::VectorVoigt;
```


### typedef MatrixVoigt

```cpp
typedef Eigen::Matrix<double,voigtSize,voigtSize> model::UniformController< voigtSize >::MatrixVoigt;
```


## Public Functions Documentation

### function UniformController

```cpp
inline UniformController(
    const double & t0_in,
    const MatrixVoigt & A_in,
    const VectorVoigt & alpha_in,
    const VectorVoigt & g0_in,
    const VectorVoigt & g0Dot_in,
    const VectorVoigt & f0_in,
    const VectorVoigt & f0Dot_in
)
```


### function flux

```cpp
inline VectorVoigt flux(
    const double & t
) const
```


### function grad

```cpp
inline VectorVoigt grad(
    const double & t
) const
```


## Public Attributes Documentation

### variable t0

```cpp
const double t0;
```


### variable A

```cpp
const MatrixVoigt A;
```


### variable alpha

```cpp
const VectorVoigt alpha;
```


### variable g0

```cpp
const VectorVoigt g0;
```


### variable g0Dot

```cpp
const VectorVoigt g0Dot;
```


### variable f0

```cpp
const VectorVoigt f0;
```


### variable f0Dot

```cpp
const VectorVoigt f0Dot;
```


### variable D

```cpp
const MatrixVoigt D;
```


### variable MG

```cpp
const MatrixVoigt MG;
```


### variable MF

```cpp
const MatrixVoigt MF;
```


### variable gs

```cpp
VectorVoigt gs;
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000