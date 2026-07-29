---

![Diagram](images/structmodel_1_1_field_point__coll__graph.jpg)
title: model::FieldPoint
summary: A class template that contains the underlying FieldType data of the Derived particle. 

---

# model::FieldPoint



[A](class_a) class template that contains the underlying FieldType data of the Derived particle.  [More...](#detailed-description)

## Detailed Description

```cpp
template <typename Derived ,
short unsigned int _dim,
typename ... FieldTypes>
struct model::FieldPoint;
```

[A](class_a) class template that contains the underlying FieldType data of the Derived particle. 

If MPI is not used, the data is stored locally in the based class Eigen::Matrix<scalar,rows,cols>.

In case that MPI is used, the underlying data is not stored with the object but is deallocated to a static vector that can efficiently be syncronized using MPI_Allgatherv, and conveniently used as an [Eigen](namespace_eigen) object via the Eigen::Map class. 

-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
