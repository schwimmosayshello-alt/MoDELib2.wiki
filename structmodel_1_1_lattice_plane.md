---

![Diagram](images/structmodel_1_1_lattice_plane__inherit__graph.jpg)
title: model::LatticePlane

---

# model::LatticePlane






`#include <LatticePlane.h>`

Inherited by [model::GlidePlane< dim >](structmodel_1_1_glide_plane)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_lattice_plane#variable-dim), 1 > | **[VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[LatticeVectorType](structmodel_1_1_lattice_plane#typedef-latticevectortype)**  |
| typedef Eigen::Matrix< double, [dim](structmodel_1_1_lattice_plane#variable-dim), 1 > | **[VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd)**  |
| typedef [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[LatticeVectorType](structmodel_1_1_lattice_plane#typedef-latticevectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::pair< bool, long int > | **[computeHeight](structmodel_1_1_lattice_plane#function-computeheight)**(const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r, const [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) & P) |
| std::pair< bool, long int > | **[computeHeight](structmodel_1_1_lattice_plane#function-computeheight)**(const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r, const [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & L) |
| std::pair< bool, long int > | **[computeHeight](structmodel_1_1_lattice_plane#function-computeheight)**(const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r, const [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) & P) |
| std::pair< bool, long int > | **[computeHeight](structmodel_1_1_lattice_plane#function-computeheight)**(const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r, const [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & L) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & L, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const long int & hin, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) | **[planeOrigin](structmodel_1_1_lattice_plane#function-planeorigin)**() const |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) & P, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const [LatticeVector](classmodel_1_1_lattice_vector)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & L, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| | **[LatticePlane](structmodel_1_1_lattice_plane#function-latticeplane)**(const long int & hin, const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > & r) |
| [VectorDimD](structmodel_1_1_lattice_plane#typedef-vectordimd) | **[planeOrigin](structmodel_1_1_lattice_plane#function-planeorigin)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr int | **[dim](structmodel_1_1_lattice_plane#variable-dim)**  |
| const [LatticePlaneKey](structmodel_1_1_lattice_plane_key)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[key](structmodel_1_1_lattice_plane#variable-key)**  |
| const [ReciprocalLatticeDirection](structmodel_1_1_reciprocal_lattice_direction)< [dim](structmodel_1_1_lattice_plane#variable-dim) > | **[n](structmodel_1_1_lattice_plane#variable-n)**  |
| const [LatticePlaneKey](structmodel_1_1_lattice_plane_key)< [dim](structmodel_1_1_lattice_plane#variable-dim) >::LongIntType | **[planeIndex](structmodel_1_1_lattice_plane#variable-planeindex)**  |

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

Updated on 2026-07-29 at 15:56:19 +0000
