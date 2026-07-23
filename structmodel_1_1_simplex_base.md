---
title: model::SimplexBase

---

# model::SimplexBase



 [More...](#detailed-description)


`#include <SimplexBase.h>`

Inherits from [model::StaticID< SimplexBase< _dim, order > >](Classes/classmodel_1_1_static_i_d.md)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > | **[SimplexTraitsType](Classes/structmodel_1_1_simplex_base.md#typedef-simplextraitstype)**  |
| typedef [SimplexTraitsType::SimplexIDType](Classes/structmodel_1_1_simplex_traits.md#typedef-simplexidtype) | **[SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplexBase](Classes/structmodel_1_1_simplex_base.md#function-simplexbase)**([SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const m, const [SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype) & vIN) |
| [SimplexObserverBase](Classes/structmodel_1_1_simplex_observer_base.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) > & | **[observer](Classes/structmodel_1_1_simplex_base.md#function-observer)**() |
| std::array< const [Simplex](Classes/classmodel_1_1_simplex.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), 0 > *, [SimplexTraits](Classes/structmodel_1_1_simplex_traits.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim), [order](Files/triangle_8cpp.md#variable-order) >::nVertices > | **[vertices](Classes/structmodel_1_1_simplex_base.md#function-vertices)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr short int | **[dim](Classes/structmodel_1_1_simplex_base.md#variable-dim)**  |
| [SimplicialMesh](Classes/classmodel_1_1_simplicial_mesh.md)< [dim](Classes/structmodel_1_1_simplex_base.md#variable-dim) > *const | **[mesh](Classes/structmodel_1_1_simplex_base.md#variable-mesh)**  |
| const [SimplexIDType](Classes/structmodel_1_1_simplex_base.md#typedef-simplexidtype) | **[xID](Classes/structmodel_1_1_simplex_base.md#variable-xid)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< SimplexBase< _dim, order > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**() |
| | **[StaticID](Classes/classmodel_1_1_static_i_d.md#function-staticid)**(const [StaticID](Classes/classmodel_1_1_static_i_d.md) & ) |
| size_t | **[nextID](Classes/classmodel_1_1_static_i_d.md#function-nextid)**() |
| size_t & | **[get_count](Classes/classmodel_1_1_static_i_d.md#function-get-count)**() |
| void | **[set_count](Classes/classmodel_1_1_static_i_d.md#function-set-count)**(const size_t & newCount) |
| void | **[force_count](Classes/classmodel_1_1_static_i_d.md#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](Classes/classmodel_1_1_static_i_d.md#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< SimplexBase< _dim, order > >](Classes/classmodel_1_1_static_i_d.md)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](Classes/classmodel_1_1_static_i_d.md#variable-sid)** <br>The static ID of this.  |


## Detailed Description

```cpp
template <short int _dim,
short int order>
struct model::SimplexBase;
```

## Public Types Documentation

### typedef SimplexTraitsType

```cpp
typedef SimplexTraits<dim,order> model::SimplexBase< _dim, order >::SimplexTraitsType;
```


### typedef SimplexIDType

```cpp
typedef SimplexTraitsType::SimplexIDType model::SimplexBase< _dim, order >::SimplexIDType;
```


## Public Functions Documentation

### function SimplexBase

```cpp
inline SimplexBase(
    SimplicialMesh< dim > *const m,
    const SimplexIDType & vIN
)
```


### function observer

```cpp
inline SimplexObserverBase< dim, order > & observer()
```


### function vertices

```cpp
inline std::array< const Simplex< dim, 0 > *, SimplexTraits< dim, order >::nVertices > vertices() const
```


## Public Attributes Documentation

### variable dim

```cpp
static constexpr short int dim =_dim;
```


### variable mesh

```cpp
SimplicialMesh< dim > *const mesh;
```


### variable xID

```cpp
const SimplexIDType xID;
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000