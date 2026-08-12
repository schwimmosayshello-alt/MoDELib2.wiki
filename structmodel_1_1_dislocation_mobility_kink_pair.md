---

![Diagram](images/structmodel_1_1_dislocation_mobility_kink_pair__inherit__graph.jpg)
title: model::DislocationMobilityKinkPair

---

# model::DislocationMobilityKinkPair






`#include <DislocationMobilityKinkPair.h>`

Inherits from [model::DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base), [model::StaticID< DislocationMobilityBase >](classmodel_1_1_static_i_d)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| double | **[sigmoid](structmodel_1_1_dislocation_mobility_kink_pair#function-sigmoid)**(const double & x) |
| | **[DislocationMobilityKinkPair](structmodel_1_1_dislocation_mobility_kink_pair#function-dislocationmobilitykinkpair)**(const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) & material, const double & h, const double & w, const double & B0_SI, const double & B1_SI, const double & Bk_SI, const double & dH0_SI, const double & p_in, const double & q_in, const double & T0_SI, const double & tauC_SI, const double & a0_in, const double & a1_in, const double & a2_in, const double & a3_in, const double & conjugateAngle_deg) |
| virtual double | **[velocity](structmodel_1_1_dislocation_mobility_kink_pair#function-velocity)**(const [MatrixDim](structmodel_1_1_dislocation_mobility_base#typedef-matrixdim) & S, const [VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim) & b, const [VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim) & n, const double & T, const double & dL, const double & dt, const std::shared_ptr< [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator) > & sfg) const override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_eV](structmodel_1_1_dislocation_mobility_kink_pair#variable-kb-ev)**  |
| const double | **[kB](structmodel_1_1_dislocation_mobility_kink_pair#variable-kb)**  |
| const double | **[h](structmodel_1_1_dislocation_mobility_kink_pair#variable-h)**  |
| const double | **[w](structmodel_1_1_dislocation_mobility_kink_pair#variable-w)**  |
| const double | **[B0](structmodel_1_1_dislocation_mobility_kink_pair#variable-b0)**  |
| const double | **[B1](structmodel_1_1_dislocation_mobility_kink_pair#variable-b1)**  |
| const double | **[Bk](structmodel_1_1_dislocation_mobility_kink_pair#variable-bk)**  |
| const double | **[dH0](structmodel_1_1_dislocation_mobility_kink_pair#variable-dh0)**  |
| const double | **[p](structmodel_1_1_dislocation_mobility_kink_pair#variable-p)**  |
| const double | **[q](structmodel_1_1_dislocation_mobility_kink_pair#variable-q)**  |
| const double | **[T0](structmodel_1_1_dislocation_mobility_kink_pair#variable-t0)**  |
| const double | **[tauC](structmodel_1_1_dislocation_mobility_kink_pair#variable-tauc)**  |
| const double | **[a0](structmodel_1_1_dislocation_mobility_kink_pair#variable-a0)**  |
| const double | **[a1](structmodel_1_1_dislocation_mobility_kink_pair#variable-a1)**  |
| const double | **[a2](structmodel_1_1_dislocation_mobility_kink_pair#variable-a2)**  |
| const double | **[a3](structmodel_1_1_dislocation_mobility_kink_pair#variable-a3)**  |
| const double | **[conjugateAngle](structmodel_1_1_dislocation_mobility_kink_pair#variable-conjugateangle)**  |

## Additional inherited members

**Public Types inherited from [model::DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base)**

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, 3, 3 > | **[MatrixDim](structmodel_1_1_dislocation_mobility_base#typedef-matrixdim)**  |
| typedef Eigen::Matrix< double, 3, 1 > | **[VectorDim](structmodel_1_1_dislocation_mobility_base#typedef-vectordim)**  |

**Public Functions inherited from [model::DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base)**

|                | Name           |
| -------------- | -------------- |
| | **[DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base#function-dislocationmobilitybase)**(const [std::string](triangle_8cpp#variable-string) & name_in) |
| virtual | **[~DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base#function-~dislocationmobilitybase)**() |

**Public Attributes inherited from [model::DislocationMobilityBase](structmodel_1_1_dislocation_mobility_base)**

|                | Name           |
| -------------- | -------------- |
| constexpr double | **[kB_SI](structmodel_1_1_dislocation_mobility_base#variable-kb-si)**  |
| const [std::string](triangle_8cpp#variable-string) | **[name](structmodel_1_1_dislocation_mobility_base#variable-name)**  |

**Public Functions inherited from [model::StaticID< DislocationMobilityBase >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< DislocationMobilityBase >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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


**Reimplements**: [model::DislocationMobilityBase::velocity](structmodel_1_1_dislocation_mobility_base#function-velocity)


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

Updated on 2026-08-12 at 16:16:26 +0000
