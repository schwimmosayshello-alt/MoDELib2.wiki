---
title: model::Constant

---

# model::Constant



 [More...](#detailed-description)


`#include <Constant.h>`

Inherits from [model::EvalFunction< Constant< T, _rows, _cols > >](Classes/structmodel_1_1_eval_function.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Constant](Classes/structmodel_1_1_constant.md#function-constant)**(const T & c_in) |
| template <typename ElementType ,typename BaryType \> <br>const T & | **[operator()](Classes/structmodel_1_1_constant.md#function-operator())**(const ElementType & , const BaryType & ) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](Classes/structmodel_1_1_constant.md#variable-rows)**  |
| constexpr static int | **[cols](Classes/structmodel_1_1_constant.md#variable-cols)**  |
| const T | **[c](Classes/structmodel_1_1_constant.md#variable-c)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< Constant< T, _rows, _cols > >](Classes/structmodel_1_1_eval_function.md)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/structmodel_1_1_eval_function.md#function-derived)**() |
| Derived * | **[p_derived](Classes/structmodel_1_1_eval_function.md#function-p-derived)**() |
| const Derived & | **[derived](Classes/structmodel_1_1_eval_function.md#function-derived)**() const |
| const Derived * | **[p_derived](Classes/structmodel_1_1_eval_function.md#function-p-derived)**() const |
| | **[operator const Derived &](Classes/structmodel_1_1_eval_function.md#function-operator-const-derived-&)**() const |


## Detailed Description

```cpp
template <typename T ,
int _rows,
int _cols>
struct model::Constant;
```

## Public Functions Documentation

### function Constant

```cpp
inline Constant(
    const T & c_in
)
```


### function operator()

```cpp
template <typename ElementType ,
typename BaryType >
inline const T & operator()(
    const ElementType & ,
    const BaryType & 
) const
```


elemthe element 

barythe barycentric cooridinate 

the constant c.


## Public Attributes Documentation

### variable rows

```cpp
static constexpr static int rows =_rows;
```


### variable cols

```cpp
static constexpr static int cols =_cols;
```


### variable c

```cpp
const T c;
```


-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000