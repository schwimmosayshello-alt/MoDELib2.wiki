---

![Diagram](images/structmodel_1_1_lattice_line__coll__graph.jpg)
title: model::LatticeLine

---

# model::LatticeLine






`#include <LatticeLine.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< 3 > | **[LatticeVectorType](structmodel_1_1_lattice_line#typedef-latticevectortype)**  |
| typedef [LatticeDirection](structmodel_1_1_lattice_direction)< 3 > | **[LatticeDirectionType](structmodel_1_1_lattice_line#typedef-latticedirectiontype)**  |
| typedef [LatticeVectorType::VectorDimD](classmodel_1_1_lattice_vector_3_013_01_4#typedef-vectordimd) | **[VectorDimD](structmodel_1_1_lattice_line#typedef-vectordimd)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[LatticeLine](structmodel_1_1_lattice_line#function-latticeline)**(const [LatticeVectorType](structmodel_1_1_lattice_line#typedef-latticevectortype) & P_in, const [LatticeVectorType](structmodel_1_1_lattice_line#typedef-latticevectortype) & d_in) |
| [LatticeVectorType](structmodel_1_1_lattice_line#typedef-latticevectortype) | **[snapToLattice](structmodel_1_1_lattice_line#function-snaptolattice)**(const [LatticeVectorType](structmodel_1_1_lattice_line#typedef-latticevectortype) & P0) const |
| [LatticeVectorType](structmodel_1_1_lattice_line#typedef-latticevectortype) | **[snapToLattice](structmodel_1_1_lattice_line#function-snaptolattice)**(const [VectorDimD](structmodel_1_1_lattice_line#typedef-vectordimd) & P0) const |
| [VectorDimD](structmodel_1_1_lattice_line#typedef-vectordimd) | **[snapToLine](structmodel_1_1_lattice_line#function-snaptoline)**(const [VectorDimD](structmodel_1_1_lattice_line#typedef-vectordimd) & P0) const |
| bool | **[contains](structmodel_1_1_lattice_line#function-contains)**(const [LatticeVectorType](structmodel_1_1_lattice_line#typedef-latticevectortype) & P0) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [LatticeVectorType](structmodel_1_1_lattice_line#typedef-latticevectortype) | **[P](structmodel_1_1_lattice_line#variable-p)**  |
| const [LatticeDirectionType](structmodel_1_1_lattice_line#typedef-latticedirectiontype) | **[d](structmodel_1_1_lattice_line#variable-d)**  |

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

Updated on 2026-08-12 at 16:16:27 +0000
