---
title: model::SingleFieldPoint

---

# model::SingleFieldPoint



 [More...](#detailed-description)


`#include <SingleFieldPoint.h>`

Inherits from [model::FieldPoint< SingleFieldPoint< Field >, Field::dim, Field >](Classes/structmodel_1_1_field_point.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SingleFieldPoint](Classes/structmodel_1_1_single_field_point.md#function-singlefieldpoint)**(const Eigen::Matrix< double, Field::dim, 1 > & Pin, const bool & enabled) |
| Field::MatrixType | **[field](Classes/structmodel_1_1_single_field_point.md#function-field)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, Field::dim, 1 > | **[P](Classes/structmodel_1_1_single_field_point.md#variable-p)**  |

## Detailed Description

```cpp
template <typename Field >
struct model::SingleFieldPoint;
```

## Public Functions Documentation

### function SingleFieldPoint

```cpp
inline SingleFieldPoint(
    const Eigen::Matrix< double, Field::dim, 1 > & Pin,
    const bool & enabled
)
```


### function field

```cpp
inline Field::MatrixType field() const
```


## Public Attributes Documentation

### variable P

```cpp
const Eigen::Matrix< double, Field::dim, 1 > P;
```


-------------------------------

Updated on 2026-07-23 at 17:57:59 +0000