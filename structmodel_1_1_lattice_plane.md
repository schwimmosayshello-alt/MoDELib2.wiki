---
title: model::LatticePlane

---

# model::LatticePlane






`#include <LatticePlane.h>`

Inherited by [model::GlidePlane< dim >](Classes/structmodel_1_1_glide_plane.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim), 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[LatticeVectorType](Classes/structmodel_1_1_lattice_plane.md#typedef-latticevectortype)**  |
| typedef Eigen::Matrix< double, [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim), 1 > | **[VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd)**  |
| typedef [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[LatticeVectorType](Classes/structmodel_1_1_lattice_plane.md#typedef-latticevectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::pair< bool, long int > | **[computeHeight](Classes/structmodel_1_1_lattice_plane.md#function-computeheight)**(const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r, const [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) & P) |
| std::pair< bool, long int > | **[computeHeight](Classes/structmodel_1_1_lattice_plane.md#function-computeheight)**(const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r, const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & L) |
| std::pair< bool, long int > | **[computeHeight](Classes/structmodel_1_1_lattice_plane.md#function-computeheight)**(const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r, const [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) & P) |
| std::pair< bool, long int > | **[computeHeight](Classes/structmodel_1_1_lattice_plane.md#function-computeheight)**(const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r, const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & L) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & L, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const long int & hin, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) | **[planeOrigin](Classes/structmodel_1_1_lattice_plane.md#function-planeorigin)**() const |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const [LatticeVector](Classes/classmodel_1_1_lattice_vector.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & L, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| | **[LatticePlane](Classes/structmodel_1_1_lattice_plane.md#function-latticeplane)**(const long int & hin, const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > & r) |
| [VectorDimD](Classes/structmodel_1_1_lattice_plane.md#typedef-vectordimd) | **[planeOrigin](Classes/structmodel_1_1_lattice_plane.md#function-planeorigin)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim)**  |
| const [LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[key](Classes/structmodel_1_1_lattice_plane.md#variable-key)**  |
| const [ReciprocalLatticeDirection](Classes/structmodel_1_1_reciprocal_lattice_direction.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) > | **[n](Classes/structmodel_1_1_lattice_plane.md#variable-n)**  |
| const [LatticePlaneKey](Classes/structmodel_1_1_lattice_plane_key.md)< [dim](Classes/structmodel_1_1_lattice_plane.md#variable-dim) >::LongIntType | **[planeIndex](Classes/structmodel_1_1_lattice_plane.md#variable-planeindex)**  |

## Public Types Documentation

### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::LatticePlane::VectorDimD;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::LatticePlane::LatticeVectorType;
```


### typedef VectorDimD

```cpp
typedef Eigen::Matrix<double,dim,1> model::LatticePlane::VectorDimD;
```


### typedef LatticeVectorType

```cpp
typedef LatticeVector<dim> model::LatticePlane::LatticeVectorType;
```


## Public Functions Documentation

### function computeHeight

```cpp
static std::pair< bool, long int > computeHeight(
    const ReciprocalLatticeDirection< dim > & r,
    const VectorDimD & P
)
```


????

????


### function computeHeight

```cpp
static std::pair< bool, long int > computeHeight(
    const ReciprocalLatticeDirection< dim > & r,
    const LatticeVector< dim > & L
)
```


????

????


### function computeHeight

```cpp
static std::pair< bool, long int > computeHeight(
    const ReciprocalLatticeDirection< dim > & r,
    const VectorDimD & P
)
```


### function computeHeight

```cpp
static std::pair< bool, long int > computeHeight(
    const ReciprocalLatticeDirection< dim > & r,
    const LatticeVector< dim > & L
)
```


### function LatticePlane

```cpp
LatticePlane(
    const VectorDimD & P,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function LatticePlane

```cpp
LatticePlane(
    const LatticeVector< dim > & L,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function LatticePlane

```cpp
LatticePlane(
    const long int & hin,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function planeOrigin

```cpp
VectorDimD planeOrigin() const
```


### function LatticePlane

```cpp
LatticePlane(
    const VectorDimD & P,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function LatticePlane

```cpp
LatticePlane(
    const LatticeVector< dim > & L,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function LatticePlane

```cpp
LatticePlane(
    const long int & hin,
    const ReciprocalLatticeDirection< dim > & r
)
```


### function planeOrigin

```cpp
VectorDimD planeOrigin() const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr int dim =3;
```


### variable key

```cpp
const LatticePlaneKey< dim > key;
```


### variable n

```cpp
const ReciprocalLatticeDirection< dim > n;
```


### variable planeIndex

```cpp
const LatticePlaneKey< dim >::LongIntType planeIndex;
```


-------------------------------

Updated on 2026-07-27 at 18:56:10 +0000