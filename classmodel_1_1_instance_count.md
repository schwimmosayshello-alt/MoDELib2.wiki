---
title: model::InstanceCount
summary: A class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 

---

# model::InstanceCount



[A](Classes/class_a.md) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance.  [More...](#detailed-description)


`#include <InstanceCount.h>`

Inherited by [model::TrialFunction< 'd', mSize, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialFunction< 'z', dim, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialFunction< 'i', iSize, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialFunction< 'm', mSize, FiniteElementType >](Classes/classmodel_1_1_trial_function.md), [model::TrialFunction< 'u', dim, FiniteElementType >](Classes/classmodel_1_1_trial_function.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[InstanceCount](Classes/classmodel_1_1_instance_count.md#function-instancecount)**() |
| | **[InstanceCount](Classes/classmodel_1_1_instance_count.md#function-instancecount)**(const [InstanceCount](Classes/classmodel_1_1_instance_count.md) & ) |
| | **[~InstanceCount](Classes/classmodel_1_1_instance_count.md#function-~instancecount)**() |
| size_t & | **[counter](Classes/classmodel_1_1_instance_count.md#function-counter)**() |

## Detailed Description

```cpp
template <typename Derived >
class model::InstanceCount;
```

[A](Classes/class_a.md) class template that implements a counter of the number of instances of Derived type that are created at runtime. It also provides a unique increasing static identifier (sID) for each instance. 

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

Updated on 2026-07-21 at 18:47:52 +0000