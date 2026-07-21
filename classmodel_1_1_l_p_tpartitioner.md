---
title: model::LPTpartitioner
summary: Template implementation of the Longest Processing Time (LPT) algorithm for task partiotioning. 

---

# model::LPTpartitioner



Template implementation of the Longest Processing Time (LPT) algorithm for task partiotioning.  [More...](#detailed-description)


`#include <LPTpartitioner.h>`

Inherits from std::multimap< double, T * >, std::vector< std::deque< T * > >, std::vector< double >

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::multimap< double, T * > | **[BaseMapType](Classes/classmodel_1_1_l_p_tpartitioner.md#typedef-basemaptype)**  |
| typedef std::deque< T * > | **[BaseDequeType](Classes/classmodel_1_1_l_p_tpartitioner.md#typedef-basedequetype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [BaseDequeType](Classes/classmodel_1_1_l_p_tpartitioner.md#typedef-basedequetype) > | **[BaseDequeVectorType](Classes/classmodel_1_1_l_p_tpartitioner.md#typedef-basedequevectortype)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< double > | **[BaseWeightVectorType](Classes/classmodel_1_1_l_p_tpartitioner.md#typedef-baseweightvectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[clear](Classes/classmodel_1_1_l_p_tpartitioner.md#function-clear)**() |
| void | **[insert](Classes/classmodel_1_1_l_p_tpartitioner.md#function-insert)**(const double & w, T * pT) |
| void | **[partition](Classes/classmodel_1_1_l_p_tpartitioner.md#function-partition)**(const int & nProc) |
| double | **[totalWeight](Classes/classmodel_1_1_l_p_tpartitioner.md#function-totalweight)**() const |
| size_t | **[bins](Classes/classmodel_1_1_l_p_tpartitioner.md#function-bins)**() const |
| const [BaseDequeType](Classes/classmodel_1_1_l_p_tpartitioner.md#typedef-basedequetype) & | **[bin](Classes/classmodel_1_1_l_p_tpartitioner.md#function-bin)**(const int & k) const |
| const double & | **[weight](Classes/classmodel_1_1_l_p_tpartitioner.md#function-weight)**(const int & k) const |
| void | **[show](Classes/classmodel_1_1_l_p_tpartitioner.md#function-show)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[partitionIsValid](Classes/classmodel_1_1_l_p_tpartitioner.md#variable-partitionisvalid)**  |

## Detailed Description

```cpp
template <typename T >
class model::LPTpartitioner;
```

Template implementation of the Longest Processing Time (LPT) algorithm for task partiotioning. 
## Public Types Documentation

### typedef BaseMapType

```cpp
typedef std::multimap<double,T*> model::LPTpartitioner< T >::BaseMapType;
```


### typedef BaseDequeType

```cpp
typedef std::deque<T*> model::LPTpartitioner< T >::BaseDequeType;
```


### typedef BaseDequeVectorType

```cpp
typedef std::vector<BaseDequeType> model::LPTpartitioner< T >::BaseDequeVectorType;
```


### typedef BaseWeightVectorType

```cpp
typedef std::vector<double> model::LPTpartitioner< T >::BaseWeightVectorType;
```


## Public Functions Documentation

### function clear

```cpp
inline void clear()
```


### function insert

```cpp
inline void insert(
    const double & w,
    T * pT
)
```


### function partition

```cpp
inline void partition(
    const int & nProc
)
```


### function totalWeight

```cpp
inline double totalWeight() const
```


### function bins

```cpp
inline size_t bins() const
```


### function bin

```cpp
inline const BaseDequeType & bin(
    const int & k
) const
```


### function weight

```cpp
inline const double & weight(
    const int & k
) const
```


### function show

```cpp
inline void show() const
```


## Public Attributes Documentation

### variable partitionIsValid

```cpp
static bool partitionIsValid =false;
```


-------------------------------

Updated on 2026-07-21 at 18:47:52 +0000