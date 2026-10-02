---

![Diagram](images/structmodel_1_1_simplex_observer_base__inherit__graph.jpg)
title: model::SimplexObserverBase

---

# model::SimplexObserverBase



 [More...](#detailed-description)


`#include <SimplexObserver.h>`

Inherits from std::map< SimplexTraits< dim, order >::SimplexIDType, const Simplex< dim, order > *const >

Inherited by [model::SimplexObserverRecursion< dim, dim >](structmodel_1_1_simplex_observer_recursion), [model::SimplexObserverRecursion< dim, order >](structmodel_1_1_simplex_observer_recursion)

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) | **[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype)**  |
| typedef [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > | **[SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype)**  |
| typedef std::map< typename [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::[SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype), const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > *const  > | **[SimplexMapType](structmodel_1_1_simplex_observer_base#typedef-simplexmaptype)**  |
| typedef SimplexMapType::const_iterator | **[const_iterator](structmodel_1_1_simplex_observer_base#typedef-const-iterator)**  |
| typedef SimplexMapType::iterator | **[iterator](structmodel_1_1_simplex_observer_base#typedef-iterator)**  |
| typedef std::shared_ptr< [SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype) > | **[SharedPtrType](structmodel_1_1_simplex_observer_base#typedef-sharedptrtype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const [SimplexMapType](structmodel_1_1_simplex_observer_base#typedef-simplexmaptype) & | **[simplices](structmodel_1_1_simplex_observer_base#function-simplices)**() const |
| [SharedPtrType](structmodel_1_1_simplex_observer_base#typedef-sharedptrtype) | **[sharedSimplex](structmodel_1_1_simplex_observer_base#function-sharedsimplex)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > *const mesh, const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) |
| const [SimplexType](structmodel_1_1_simplex_observer_base#typedef-simplextype) & | **[simplex](structmodel_1_1_simplex_observer_base#function-simplex)**(const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) const |
| std::array< std::shared_ptr< [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order)-1 > >, [SimplexTraits](structmodel_1_1_simplex_traits)< dim, [order](triangle_8cpp#variable-order) >::nFaces > | **[faces](structmodel_1_1_simplex_observer_base#function-faces)**([SimplicialMesh](classmodel_1_1_simplicial_mesh)< dim > *const mesh, const [SimplexIDType](structmodel_1_1_simplex_observer_base#typedef-simplexidtype) & xID) |
| void | **[insertSimplex](structmodel_1_1_simplex_observer_base#function-insertsimplex)**(const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > & s) |
| void | **[removeSimplex](structmodel_1_1_simplex_observer_base#function-removesimplex)**(const [Simplex](classmodel_1_1_simplex)< dim, [order](triangle_8cpp#variable-order) > & s) |

## Detailed Description

```cpp
template <short int dim,
short int order>
struct model::SimplexObserverBase;
```

## Public Types Documentation

### typedef SimplexIDType

```cpp
typedef SimplexTraits<dim,order>::SimplexIDType model::SimplexObserverBase< dim, order >::SimplexIDType;
```


### typedef SimplexType

```cpp
typedef Simplex<dim,order> model::SimplexObserverBase< dim, order >::SimplexType;
```


### typedef SimplexMapType

```cpp
typedef std::map<typename SimplexTraits<dim,order>::SimplexIDType, const Simplex<dim,order>* const> model::SimplexObserverBase< dim, order >::SimplexMapType;
```


### typedef const_iterator

```cpp
typedef SimplexMapType::const_iterator model::SimplexObserverBase< dim, order >::const_iterator;
```


### typedef iterator

```cpp
typedef SimplexMapType::iterator model::SimplexObserverBase< dim, order >::iterator;
```


### typedef SharedPtrType

```cpp
typedef std::shared_ptr<SimplexType> model::SimplexObserverBase< dim, order >::SharedPtrType;
```


## Public Functions Documentation

### function simplices

```cpp
inline const SimplexMapType & simplices() const
```


### function sharedSimplex

```cpp
inline SharedPtrType sharedSimplex(
    SimplicialMesh< dim > *const mesh,
    const SimplexIDType & xID
)
```


### function simplex

```cpp
inline const SimplexType & simplex(
    const SimplexIDType & xID
) const
```


### function faces

```cpp
inline std::array< std::shared_ptr< Simplex< dim, order-1 > >, SimplexTraits< dim, order >::nFaces > faces(
    SimplicialMesh< dim > *const mesh,
    const SimplexIDType & xID
)
```


### function insertSimplex

```cpp
inline void insertSimplex(
    const Simplex< dim, order > & s
)
```


### function removeSimplex

```cpp
inline void removeSimplex(
    const Simplex< dim, order > & s
)
```


-------------------------------

Updated on 2026-10-02 at 16:59:02 +0000
