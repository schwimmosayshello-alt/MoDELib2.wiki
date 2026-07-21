---
title: model::LatticeLine

---

# model::LatticeLine






`#include <LatticeLine.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< 3 > | **[LatticeVectorType](Classes/structmodel_1_1_lattice_line.md#typedef-latticevectortype)**  |
| typedef [LatticeDirection](Classes/structmodel_1_1_lattice_direction.md)< 3 > | **[LatticeDirectionType](Classes/structmodel_1_1_lattice_line.md#typedef-latticedirectiontype)**  |
| typedef [LatticeVectorType::VectorDimD](Classes/classmodel_1_1_lattice_vector_3_013_01_4.md#typedef-vectordimd) | **[VectorDimD](Classes/structmodel_1_1_lattice_line.md#typedef-vectordimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LatticeLine](Classes/structmodel_1_1_lattice_line.md#function-latticeline)**(const [LatticeVectorType](Classes/structmodel_1_1_lattice_line.md#typedef-latticevectortype) & P_in, const [LatticeVectorType](Classes/structmodel_1_1_lattice_line.md#typedef-latticevectortype) & d_in) |
| [LatticeVectorType](Classes/structmodel_1_1_lattice_line.md#typedef-latticevectortype) | **[snapToLattice](Classes/structmodel_1_1_lattice_line.md#function-snaptolattice)**(const [LatticeVectorType](Classes/structmodel_1_1_lattice_line.md#typedef-latticevectortype) & P0) const |
| [LatticeVectorType](Classes/structmodel_1_1_lattice_line.md#typedef-latticevectortype) | **[snapToLattice](Classes/structmodel_1_1_lattice_line.md#function-snaptolattice)**(const [VectorDimD](Classes/structmodel_1_1_lattice_line.md#typedef-vectordimd) & P0) const |
| [VectorDimD](Classes/structmodel_1_1_lattice_line.md#typedef-vectordimd) | **[snapToLine](Classes/structmodel_1_1_lattice_line.md#function-snaptoline)**(const [VectorDimD](Classes/structmodel_1_1_lattice_line.md#typedef-vectordimd) & P0) const |
| bool | **[contains](Classes/structmodel_1_1_lattice_line.md#function-contains)**(const [LatticeVectorType](Classes/structmodel_1_1_lattice_line.md#typedef-latticevectortype) & P0) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [LatticeVectorType](Classes/structmodel_1_1_lattice_line.md#typedef-latticevectortype) | **[P](Classes/structmodel_1_1_lattice_line.md#variable-p)**  |
| const [LatticeDirectionType](Classes/structmodel_1_1_lattice_line.md#typedef-latticedirectiontype) | **[d](Classes/structmodel_1_1_lattice_line.md#variable-d)**  |

## Public Types Documentation

### typedef LatticeVectorType

```cpp
typedef LatticeVector<3> model::LatticeLine::LatticeVectorType;
```


### typedef LatticeDirectionType

```cpp
typedef LatticeDirection<3> model::LatticeLine::LatticeDirectionType;
```


### typedef VectorDimD

```cpp
typedef LatticeVectorType::VectorDimD model::LatticeLine::VectorDimD;
```


## Public Functions Documentation

### function LatticeLine

```cpp
LatticeLine(
    const LatticeVectorType & P_in,
    const LatticeVectorType & d_in
)
```


### function snapToLattice

```cpp
LatticeVectorType snapToLattice(
    const LatticeVectorType & P0
) const
```


### function snapToLattice

```cpp
LatticeVectorType snapToLattice(
    const VectorDimD & P0
) const
```


### function snapToLine

```cpp
VectorDimD snapToLine(
    const VectorDimD & P0
) const
```


### function contains

```cpp
bool contains(
    const LatticeVectorType & P0
) const
```


## Public Attributes Documentation

### variable P

```cpp
const LatticeVectorType P;
```


### variable d

```cpp
const LatticeDirectionType d;
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000