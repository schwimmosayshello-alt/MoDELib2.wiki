---

![Diagram](images/structmodel_1_1_simplex_base__inherit__graph.jpg)
title: model::SimplexBase

---

# model::SimplexBase



 [More...](#detailed-description)


`#include <SimplexBase.h>`

Inherits from [model::StaticID< SimplexBase< _dim, order > >](classmodel_1_1_static_i_d)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > | **[SimplexTraitsType](structmodel_1_1_simplex_base#typedef-simplextraitstype)**  |
| typedef [SimplexTraitsType::SimplexIDType](structmodel_1_1_simplex_traits#typedef-simplexidtype) | **[SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SimplexBase](structmodel_1_1_simplex_base#function-simplexbase)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const m, const [SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype) & vIN) |
| [SimplexObserverBase](structmodel_1_1_simplex_observer_base)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) > & | **[observer](structmodel_1_1_simplex_base#function-observer)**() |
| std::array< const [Simplex](classmodel_1_1_simplex)< [dim](structmodel_1_1_simplex_base#variable-dim), 0 > *, [SimplexTraits](structmodel_1_1_simplex_traits)< [dim](structmodel_1_1_simplex_base#variable-dim), [order](triangle_8cpp#variable-order) >::nVertices > | **[vertices](structmodel_1_1_simplex_base#function-vertices)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr short int | **[dim](structmodel_1_1_simplex_base#variable-dim)**  |
| [SimplicialMesh](classmodel_1_1_simplicial_mesh)< [dim](structmodel_1_1_simplex_base#variable-dim) > *const | **[mesh](structmodel_1_1_simplex_base#variable-mesh)**  |
| const [SimplexIDType](structmodel_1_1_simplex_base#typedef-simplexidtype) | **[xID](structmodel_1_1_simplex_base#variable-xid)**  |

## Additional inherited members

**Public Functions inherited from [model::StaticID< SimplexBase< _dim, order > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**() |
| | **[StaticID](classmodel_1_1_static_i_d#function-staticid)**(const [StaticID](classmodel_1_1_static_i_d) & ) |
| size_t | **[nextID](classmodel_1_1_static_i_d#function-nextid)**() |
| size_t & | **[get_count](classmodel_1_1_static_i_d#function-get-count)**() |
| void | **[set_count](classmodel_1_1_static_i_d#function-set-count)**(const size_t & newCount) |
| void | **[force_count](classmodel_1_1_static_i_d#function-force-count)**(const size_t & newCount) |
| void | **[set_increment](classmodel_1_1_static_i_d#function-set-increment)**(const size_t & newIncrement) |

**Public Attributes inherited from [model::StaticID< SimplexBase< _dim, order > >](classmodel_1_1_static_i_d)**

|                | Name           |
| -------------- | -------------- |
| const size_t | **[sID](classmodel_1_1_static_i_d#variable-sid)** <br>The static ID of this.  |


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

Updated on 2026-08-12 at 16:16:27 +0000
