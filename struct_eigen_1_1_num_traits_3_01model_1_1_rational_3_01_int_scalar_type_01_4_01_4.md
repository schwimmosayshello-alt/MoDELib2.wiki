---
title: Eigen::NumTraits< model::Rational< IntScalarType > >

---

# Eigen::NumTraits< model::Rational< IntScalarType > >



 [More...](#detailed-description)


`#include <Rational_NEW.h>`

Inherits from NumTraits< IntScalarType >

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[@17](Classes/struct_eigen_1_1_num_traits_3_01model_1_1_rational_3_01_int_scalar_type_01_4_01_4.md#enum-@17)** { IsComplex = 0, IsInteger = 1, IsSigned = 1, RequireInitialization = 1, ReadCost = int(NumTraits<IntScalarType>::ReadCost), AddCost = int(NumTraits<IntScalarType>::AddCost), MulCost = int(NumTraits<IntScalarType>::MulCost)} |
| typedef long int | **[Real](Classes/struct_eigen_1_1_num_traits_3_01model_1_1_rational_3_01_int_scalar_type_01_4_01_4.md#typedef-real)**  |
| typedef long int | **[NonInteger](Classes/struct_eigen_1_1_num_traits_3_01model_1_1_rational_3_01_int_scalar_type_01_4_01_4.md#typedef-noninteger)**  |
| typedef long int | **[Nested](Classes/struct_eigen_1_1_num_traits_3_01model_1_1_rational_3_01_int_scalar_type_01_4_01_4.md#typedef-nested)**  |

## Detailed Description

```cpp
template <typename IntScalarType >
struct Eigen::NumTraits< model::Rational< IntScalarType > >;
```

## Public Types Documentation

### enum @17

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| IsComplex | 0|   |
| IsInteger | 1|   |
| IsSigned | 1|   |
| RequireInitialization | 1|   |
| ReadCost | int(NumTraits<IntScalarType>::ReadCost)|   |
| AddCost | int(NumTraits<IntScalarType>::AddCost)|   |
| MulCost | int(NumTraits<IntScalarType>::MulCost)|   |




### typedef Real

```cpp
typedef long int Eigen::NumTraits< model::Rational< IntScalarType > >::Real;
```


### typedef NonInteger

```cpp
typedef long int Eigen::NumTraits< model::Rational< IntScalarType > >::NonInteger;
```


### typedef Nested

```cpp
typedef long int Eigen::NumTraits< model::Rational< IntScalarType > >::Nested;
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000