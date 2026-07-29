---

![Diagram](images/classmodel_1_1_instance_count__inherit__graph.jpg)
title: model::InstanceCount
summary: A class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 

---

# model::InstanceCount



[A](class_a) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance.  [More...](#detailed-description)


`#include <InstanceCount.h>`

Inherited by [model::TrialFunction< 'd', mSize, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialFunction< 'z', dim, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialFunction< 'i', iSize, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialFunction< 'm', mSize, FiniteElementType >](classmodel_1_1_trial_function), [model::TrialFunction< 'u', dim, FiniteElementType >](classmodel_1_1_trial_function)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InstanceCount](classmodel_1_1_instance_count#function-instancecount)**() |
| | **[InstanceCount](classmodel_1_1_instance_count#function-instancecount)**(const [InstanceCount](classmodel_1_1_instance_count) & ) |
| | **[~InstanceCount](classmodel_1_1_instance_count#function-~instancecount)**() |
| size_t & | **[counter](classmodel_1_1_instance_count#function-counter)**() |

## Detailed Description

```cpp
template <typename Derived >
class model::InstanceCount;
```

[A](class_a) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 

Example: ```cpp

```

_Filename: test/test_InstanceCount/main.cpp_

 Output: ```txt

```

_Filename: test/test_InstanceCount/output.txt_

## Public Functions Documentation

### function InstanceCount

```cpp
inline InstanceCount()
```


### function InstanceCount

```cpp
inline InstanceCount(
    const InstanceCount & 
)
```


### function ~InstanceCount

```cpp
inline ~InstanceCount()
```


### function counter

```cpp
static inline size_t & counter()
```


-------------------------------

Updated on 2026-07-29 at 15:48:49 +0000
