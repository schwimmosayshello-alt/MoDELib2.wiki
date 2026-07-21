---
title: model::FieldPoint
summary: A class template that contains the underlying FieldType data of the Derived particle. 

---

# model::FieldPoint



[A](Classes/class_a.md) class template that contains the underlying FieldType data of the Derived particle.  [More...](#detailed-description)

## Detailed Description

```cpp
template <typename Derived ,
short unsigned int _dim,
typename ... FieldTypes>
struct model::FieldPoint;
```

[A](Classes/class_a.md) class template that contains the underlying FieldType data of the Derived particle. 

If MPI is not used, the data is stored locally in the based class Eigen::Matrix<scalar,rows,cols>.

In case that MPI is used, the underlying data is not stored with the object but is deallocated to a static vector that can efficiently be syncronized using MPI_Allgatherv, and conveniently used as an [Eigen](Namespaces/namespace_eigen.md) object via the Eigen::Map class. 

-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000