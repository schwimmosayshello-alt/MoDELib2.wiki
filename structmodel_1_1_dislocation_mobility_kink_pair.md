---
title: model::DislocationMobilityKinkPair

---

# model::DislocationMobilityKinkPair






`#include <DislocationMobilityKinkPair.h>`

Inherits from [model::DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md), [model::StaticID< DislocationMobilityBase >](Classes/classmodel_1_1_static_i_d.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| double | **[sigmoid](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#function-sigmoid)**(const double & x) |
| | **[DislocationMobilityKinkPair](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#function-dislocationmobilitykinkpair)**(const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) & material, const double & h, const double & w, const double & B0_SI, const double & B1_SI, const double & Bk_SI, const double & dH0_SI, const double & p_in, const double & q_in, const double & T0_SI, const double & tauC_SI, const double & a0_in, const double & a1_in, const double & a2_in, const double & a3_in, const double & conjugateAngle_deg) |
| virtual double | **[velocity](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#function-velocity)**(const [MatrixDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-matrixdim) & S, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim) & b, const [VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_eV](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-kb-ev)**  |
| const double | **[kB](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-kb)**  |
| const double | **[h](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-h)**  |
| const double | **[w](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-w)**  |
| const double | **[B0](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-b0)**  |
| const double | **[B1](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-b1)**  |
| const double | **[Bk](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-bk)**  |
| const double | **[dH0](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-dh0)**  |
| const double | **[p](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-p)**  |
| const double | **[q](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-q)**  |
| const double | **[T0](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-t0)**  |
| const double | **[tauC](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-tauc)**  |
| const double | **[a0](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-a0)**  |
| const double | **[a1](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-a1)**  |
| const double | **[a2](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-a2)**  |
| const double | **[a3](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-a3)**  |
| const double | **[conjugateAngle](Classes/structmodel_1_1_dislocation_mobility_kink_pair.md#variable-conjugateangle)**  |

## Additional inherited members

**Public Types inherited from [model::DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](Classes/structmodel_1_1_dislocation_mobility_base.md#typedef-vectordim)**  |

**Public Functions inherited from [model::DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md#function-dislocationmobilitybase)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name_in) |
| virtual | **[~DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md#function-~dislocationmobilitybase)**() |

**Public Attributes inherited from [model::DislocationMobilityBase](Classes/structmodel_1_1_dislocation_mobility_base.md)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](Classes/structmodel_1_1_dislocation_mobility_base.md#variable-kb-si)**  |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[name](Classes/structmodel_1_1_dislocation_mobility_base.md#variable-name)**  |

**Public Functions inherited from [model::StaticID< DislocationMobilityBase >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< DislocationMobilityBase >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Public Functions Documentation

### function sigmoid

```cpp
static double sigmoid(
    const double & x
)
```


### function DislocationMobilityKinkPair

```cpp
DislocationMobilityKinkPair(
    const PolycrystallineMaterialBase & material,
    const double & h,
    const double & w,
    const double & B0_SI,
    const double & B1_SI,
    const double & Bk_SI,
    const double & dH0_SI,
    const double & p_in,
    const double & q_in,
    const double & T0_SI,
    const double & tauC_SI,
    const double & a0_in,
    const double & a1_in,
    const double & a2_in,
    const double & a3_in,
    const double & conjugateAngle_deg
)
```


### function velocity

```cpp
virtual double velocity(
    const MatrixDim & S,
    const VectorDim & b,
    const VectorDim & n,
    const double & T,
    const double & dL,
    const double & dt,
    const std::shared_ptr< StochasticForceGenerator > & sfg
) const override
```


**Reimplements**: [model::DislocationMobilityBase::velocity](Classes/structmodel_1_1_dislocation_mobility_base.md#function-velocity)


## Public Attributes Documentation

### variable kB_eV

```cpp
static constexpr double kB_eV =8.617e-5;
```


### variable kB

```cpp
const double kB;
```


### variable h

```cpp
const double h;
```


### variable w

```cpp
const double w;
```


### variable B0

```cpp
const double B0;
```


### variable B1

```cpp
const double B1;
```


### variable Bk

```cpp
const double Bk;
```


### variable dH0

```cpp
const double dH0;
```


### variable p

```cpp
const double p;
```


### variable q

```cpp
const double q;
```


### variable T0

```cpp
const double T0;
```


### variable tauC

```cpp
const double tauC;
```


### variable a0

```cpp
const double a0;
```


### variable a1

```cpp
const double a1;
```


### variable a2

```cpp
const double a2;
```


### variable a3

```cpp
const double a3;
```


### variable conjugateAngle

```cpp
const double conjugateAngle;
```


-------------------------------

Updated on 2026-07-23 at 17:38:50 +0000