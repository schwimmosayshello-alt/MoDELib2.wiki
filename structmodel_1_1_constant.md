---

![Diagram](images/structmodel_1_1_constant__inherit__graph.jpg)
title: model::Constant

---

# model::Constant



 [More...](#detailed-description)


`#include <Constant.h>`

Inherits from [model::EvalFunction< Constant< T, _rows, _cols > >](structmodel_1_1_eval_function)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Constant](structmodel_1_1_constant#function-constant)**(const T & c_in) |
| template <typename ElementType ,typename BaryType \> <br>const T & | **[operator()](structmodel_1_1_constant#function-operator())**(const ElementType & , const BaryType & ) const |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static int | **[rows](structmodel_1_1_constant#variable-rows)**  |
| constexpr static int | **[cols](structmodel_1_1_constant#variable-cols)**  |
| const T | **[c](structmodel_1_1_constant#variable-c)**  |

## Additional inherited members

**Public Functions inherited from [model::EvalFunction< Constant< T, _rows, _cols > >](structmodel_1_1_eval_function)**

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() |
| Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() |
| const Derived & | **[derived](structmodel_1_1_eval_function#function-derived)**() const |
| const Derived * | **[p_derived](structmodel_1_1_eval_function#function-p-derived)**() const |
| | **[operator const Derived &](structmodel_1_1_eval_function#function-operator-const-derived-&)**() const |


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

Updated on 2026-08-04 at 19:58:17 +0000
