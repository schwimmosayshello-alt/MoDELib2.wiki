---

![Diagram](images/classmodel_1_1_l_p_tpartitioner__inherit__graph.jpg)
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
| typedef std::multimap< double, T * > | **[BaseMapType](classmodel_1_1_l_p_tpartitioner#typedef-basemaptype)**  |
| typedef std::deque< T * > | **[BaseDequeType](classmodel_1_1_l_p_tpartitioner#typedef-basedequetype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [BaseDequeType](classmodel_1_1_l_p_tpartitioner#typedef-basedequetype) > | **[BaseDequeVectorType](classmodel_1_1_l_p_tpartitioner#typedef-basedequevectortype)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< double > | **[BaseWeightVectorType](classmodel_1_1_l_p_tpartitioner#typedef-baseweightvectortype)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[clear](classmodel_1_1_l_p_tpartitioner#function-clear)**() |
| void | **[insert](classmodel_1_1_l_p_tpartitioner#function-insert)**(const double & w, T * pT) |
| void | **[partition](classmodel_1_1_l_p_tpartitioner#function-partition)**(const int & nProc) |
| double | **[totalWeight](classmodel_1_1_l_p_tpartitioner#function-totalweight)**() const |
| size_t | **[bins](classmodel_1_1_l_p_tpartitioner#function-bins)**() const |
| const [BaseDequeType](classmodel_1_1_l_p_tpartitioner#typedef-basedequetype) & | **[bin](classmodel_1_1_l_p_tpartitioner#function-bin)**(const int & k) const |
| const double & | **[weight](classmodel_1_1_l_p_tpartitioner#function-weight)**(const int & k) const |
| void | **[show](classmodel_1_1_l_p_tpartitioner#function-show)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| bool | **[partitionIsValid](classmodel_1_1_l_p_tpartitioner#variable-partitionisvalid)**  |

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

Updated on 2026-08-28 at 17:55:27 +0000
