---

![Diagram](images/structmodel_1_1_uniform_controller__coll__graph.jpg)
title: model::UniformController

---

# model::UniformController



 [More...](#detailed-description)


`#include <UniformController.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, voigtSize, 1 > | **[VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt)**  |
| typedef Eigen::Matrix< double, voigtSize, voigtSize > | **[MatrixVoigt](structmodel_1_1_uniform_controller#typedef-matrixvoigt)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[UniformController](structmodel_1_1_uniform_controller#function-uniformcontroller)**(const double & t0_in, const [MatrixVoigt](structmodel_1_1_uniform_controller#typedef-matrixvoigt) & A_in, const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) & alpha_in, const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) & g0_in, const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) & g0Dot_in, const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) & f0_in, const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) & f0Dot_in) |
| [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) | **[flux](structmodel_1_1_uniform_controller#function-flux)**(const double & t) const |
| [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) | **[grad](structmodel_1_1_uniform_controller#function-grad)**(const double & t) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const double | **[t0](structmodel_1_1_uniform_controller#variable-t0)**  |
| const [MatrixVoigt](structmodel_1_1_uniform_controller#typedef-matrixvoigt) | **[A](structmodel_1_1_uniform_controller#variable-a)**  |
| const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) | **[alpha](structmodel_1_1_uniform_controller#variable-alpha)**  |
| const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) | **[g0](structmodel_1_1_uniform_controller#variable-g0)**  |
| const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) | **[g0Dot](structmodel_1_1_uniform_controller#variable-g0dot)**  |
| const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) | **[f0](structmodel_1_1_uniform_controller#variable-f0)**  |
| const [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) | **[f0Dot](structmodel_1_1_uniform_controller#variable-f0dot)**  |
| const [MatrixVoigt](structmodel_1_1_uniform_controller#typedef-matrixvoigt) | **[D](structmodel_1_1_uniform_controller#variable-d)**  |
| const [MatrixVoigt](structmodel_1_1_uniform_controller#typedef-matrixvoigt) | **[MG](structmodel_1_1_uniform_controller#variable-mg)**  |
| const [MatrixVoigt](structmodel_1_1_uniform_controller#typedef-matrixvoigt) | **[MF](structmodel_1_1_uniform_controller#variable-mf)**  |
| [VectorVoigt](structmodel_1_1_uniform_controller#typedef-vectorvoigt) | **[gs](structmodel_1_1_uniform_controller#variable-gs)**  |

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

Updated on 2026-07-29 at 15:47:13 +0000
