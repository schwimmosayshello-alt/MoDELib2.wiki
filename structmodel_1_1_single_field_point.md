---

![Diagram](images/structmodel_1_1_single_field_point__inherit__graph.jpg)
title: model::SingleFieldPoint

---

# model::SingleFieldPoint



 [More...](#detailed-description)


`#include <SingleFieldPoint.h>`

Inherits from [model::FieldPoint< SingleFieldPoint< Field >, Field::dim, Field >](structmodel_1_1_field_point)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SingleFieldPoint](structmodel_1_1_single_field_point#function-singlefieldpoint)**(const Eigen::Matrix< double, Field::dim, 1 > & Pin, const bool & enabled) |
| Field::MatrixType | **[field](structmodel_1_1_single_field_point#function-field)**() const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const Eigen::Matrix< double, Field::dim, 1 > | **[P](structmodel_1_1_single_field_point#variable-p)**  |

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

Updated on 2026-08-28 at 15:30:38 +0000
