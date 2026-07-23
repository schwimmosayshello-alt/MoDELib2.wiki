---
title: model::QuadratureDynamic< dim, QuadratureRule, order >

---

# model::QuadratureDynamic< dim, QuadratureRule, order >



 [More...](#detailed-description)


`#include <QuadratureDynamic.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [VectorDimTypeSelector](Classes/structmodel_1_1_vector_dim_type_selector.md)< dim, [order](Files/triangle_8cpp.md#variable-order) >::[VectorDim](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const double & | **[weight](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-weight)**(const short unsigned int & N, const short unsigned int & k) |
| const [VectorDim](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#typedef-vectordim) | **[abscissa](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-abscissa)**(const short unsigned int & N, const short unsigned int & k) |
| template <typename IntegrandType \> <br>void | **[integrate](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-integrate)**(const short unsigned int & N, IntegrandType(*)(const double &) fp, IntegrandType & intgrl) |
| template <typename AnyClass ,typename IntegrandType ,typename ... Args\> <br>void | **[integrate](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-integrate)**(const short unsigned int & N, const AnyClass *const C, IntegrandType & intgrl, IntegrandType(AnyClass::*)(const [VectorDim](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#typedef-vectordim) &, const Args &...) const mfp, const Args &... args) |
| template <typename AnyClass ,typename IntegrandType ,typename ... Args\> <br>void | **[integrate](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-integrate)**(const short unsigned int & N, const AnyClass *const C, IntegrandType & intgrl, IntegrandType(AnyClass::*)(const int &, const Args &...) const mfp, const Args &... args) |
| template <typename AnyClass ,typename ... Args\> <br>void | **[execute](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-execute)**(const short unsigned int & N, AnyClass *const C, void(AnyClass::*)(const [VectorDim](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#typedef-vectordim) &, const Args &...) mfp, const Args &... args) |
| template <typename AnyClass ,typename ... Args\> <br>void | **[execute](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-execute)**(const short unsigned int & N, AnyClass *const C, void(AnyClass::*)(const int &, const Args &...) mfp, const Args &... args) |
| std::set< int > | **[fillSet](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-fillset)**(std::set< int > & temp) |
| std::set< int > | **[fillSet](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#function-fillset)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const std::set< int > | **[orderSet](Classes/structmodel_1_1_quadrature_dynamic_3_01dim_00_01_quadrature_rule_00_01order_01_4.md#variable-orderset)**  |

## Detailed Description

```cpp
template <short unsigned int dim,
template< short unsigned int, size_t > class QuadratureRule,
int order>
struct model::QuadratureDynamic< dim, QuadratureRule, order >;
```

## Public Types Documentation

### typedef VectorDim

```cpp
typedef VectorDimTypeSelector<dim,order>::VectorDim model::QuadratureDynamic< dim, QuadratureRule, order >::VectorDim;
```


## Public Functions Documentation

### function weight

```cpp
static inline const double & weight(
    const short unsigned int & N,
    const short unsigned int & k
)
```


### function abscissa

```cpp
static inline const VectorDim abscissa(
    const short unsigned int & N,
    const short unsigned int & k
)
```


### function integrate

```cpp
template <typename IntegrandType >
static inline void integrate(
    const short unsigned int & N,
    IntegrandType(*)(const double &) fp,
    IntegrandType & intgrl
)
```


### function integrate

```cpp
template <typename AnyClass ,
typename IntegrandType ,
typename ... Args>
static inline void integrate(
    const short unsigned int & N,
    const AnyClass *const C,
    IntegrandType & intgrl,
    IntegrandType(AnyClass::*)(const VectorDim &, const Args &...) const mfp,
    const Args &... args
)
```


### function integrate

```cpp
template <typename AnyClass ,
typename IntegrandType ,
typename ... Args>
static inline void integrate(
    const short unsigned int & N,
    const AnyClass *const C,
    IntegrandType & intgrl,
    IntegrandType(AnyClass::*)(const int &, const Args &...) const mfp,
    const Args &... args
)
```


### function execute

```cpp
template <typename AnyClass ,
typename ... Args>
static inline void execute(
    const short unsigned int & N,
    AnyClass *const C,
    void(AnyClass::*)(const VectorDim &, const Args &...) mfp,
    const Args &... args
)
```


### function execute

```cpp
template <typename AnyClass ,
typename ... Args>
static inline void execute(
    const short unsigned int & N,
    AnyClass *const C,
    void(AnyClass::*)(const int &, const Args &...) mfp,
    const Args &... args
)
```


### function fillSet

```cpp
static inline std::set< int > fillSet(
    std::set< int > & temp
)
```


### function fillSet

```cpp
static inline std::set< int > fillSet()
```


## Public Attributes Documentation

### variable orderSet

```cpp
static const std::set< int > orderSet =QuadratureDynamic<dim,QuadratureRule,order>::fillSet();
```


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000