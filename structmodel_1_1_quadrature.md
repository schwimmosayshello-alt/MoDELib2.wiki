---
title: model::Quadrature
summary: A static class template for generating quadrature abcsissas and weights for arbitrary-order and QuadratureRule and dimension. 

---

# model::Quadrature



[A](Classes/class_a.md) static class template for generating quadrature abcsissas and weights for arbitrary-order and QuadratureRule and dimension.  [More...](#detailed-description)


`#include <Quadrature.h>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [VectorDimTypeSelector](Classes/structmodel_1_1_vector_dim_type_selector.md)< dim, qOrder >::[VectorDim](Classes/structmodel_1_1_quadrature.md#typedef-vectordim) | **[VectorDim](Classes/structmodel_1_1_quadrature.md#typedef-vectordim)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const double & | **[weight](Classes/structmodel_1_1_quadrature.md#function-weight)**(const short unsigned int & k) |
| const [VectorDim](Classes/structmodel_1_1_quadrature.md#typedef-vectordim) | **[abscissa](Classes/structmodel_1_1_quadrature.md#function-abscissa)**(const short unsigned int & k) |
| template <typename IntegrandType \> <br>void | **[integrate](Classes/structmodel_1_1_quadrature.md#function-integrate)**(IntegrandType(*)(const double &) fp, IntegrandType & intgrl) |
| template <typename AnyClass ,typename IntegrandType ,typename ... Args\> <br>void | **[integrate](Classes/structmodel_1_1_quadrature.md#function-integrate)**(const AnyClass *const C, IntegrandType & intgrl, IntegrandType(AnyClass::*)(const [VectorDim](Classes/structmodel_1_1_quadrature.md#typedef-vectordim) &, const Args &...) const mfp, const Args &... args) |
| template <typename AnyClass ,typename IntegrandType ,typename ... Args\> <br>void | **[integrate](Classes/structmodel_1_1_quadrature.md#function-integrate)**(const AnyClass *const C, IntegrandType & intgrl, IntegrandType(AnyClass::*)(const int &, const Args &...) const mfp, const Args &... args) |
| template <typename AnyClass ,typename ... Args\> <br>void | **[execute](Classes/structmodel_1_1_quadrature.md#function-execute)**(AnyClass *const C, void(AnyClass::*)(const [VectorDim](Classes/structmodel_1_1_quadrature.md#typedef-vectordim) &, const Args &...) mfp, const Args &... args) |
| template <typename AnyClass ,typename ... Args\> <br>void | **[execute](Classes/structmodel_1_1_quadrature.md#function-execute)**(AnyClass *const C, void(AnyClass::*)(const int &, const Args &...) mfp, const Args &... args) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static size_t | **[quadratureOrder](Classes/structmodel_1_1_quadrature.md#variable-quadratureorder)**  |
| const Eigen::MatrixXd | **[abscissas](Classes/structmodel_1_1_quadrature.md#variable-abscissas)** <br>the static matrix storing abcsissa values  |
| const Eigen::MatrixXd | **[weights](Classes/structmodel_1_1_quadrature.md#variable-weights)** <br>the static vector storing weight values  |

## Detailed Description

```cpp
template <short unsigned int dim,
size_t qOrder,
template< short unsigned int, size_t > class QuadratureRule =GaussLegendre>
struct model::Quadrature;
```

[A](Classes/class_a.md) static class template for generating quadrature abcsissas and weights for arbitrary-order and QuadratureRule and dimension. 
## Public Types Documentation

### typedef VectorDim

```cpp
typedef VectorDimTypeSelector<dim,qOrder>::VectorDim model::Quadrature< dim, qOrder, QuadratureRule >::VectorDim;
```


## Public Functions Documentation

### function weight

```cpp
static inline const double & weight(
    const short unsigned int & k
)
```


### function abscissa

```cpp
static inline const VectorDim abscissa(
    const short unsigned int & k
)
```


### function integrate

```cpp
template <typename IntegrandType >
static inline void integrate(
    IntegrandType(*)(const double &) fp,
    IntegrandType & intgrl
)
```


Integrates function in range [0,1] fpthe function pointer. 

intgrlthe returned integral (values are accumulated)


Sample code:

```cpp
#include <iostream>
#include <Eigen/Dense>
#include <Quadrature.h>

Eigen::Matrix<double,3,3> integrand(const double& u) 
{
    return Eigen::Matrix<double,3,3>::Ones()*u*u;
}

int main()
{
    Eigen::Matrix<double,3,3> I=Eigen::Matrix<double,3,3>::Zero();
    Q.integrate(&integrand,I);
        std::cout<< I <<std::endl;
        return 0;
}
```


### function integrate

```cpp
template <typename AnyClass ,
typename IntegrandType ,
typename ... Args>
static inline void integrate(
    const AnyClass *const C,
    IntegrandType & intgrl,
    IntegrandType(AnyClass::*)(const VectorDim &, const Args &...) const mfp,
    const Args &... args
)
```


Integrates non-static member function of arbitrary class in range [0,1] [C](Classes/class_c.md)The pointer to the class instance 

intgrlthe returned integral (values are accumulated) 

mfpthe member function pointer.


Sample code:

```cpp
#include <iostream>
#include <Eigen/Dense>
#include <Quadrature.h>

class SomeClass
{

    Eigen::Matrix<double,3,3> integrand(const double& u) const 
{
        return Eigen::Matrix<double,3,3>::Ones()*u*u;
    }

    public:

    template <size_t qOrder>
    void compute_integral()
{
        Eigen::Matrix<double,3,3> I=Eigen::Matrix<double,3,3>::Zero();
        model::Quadrature<1,qOrder,model::GaussLegendre>::integrate(this,&SomeClass::integrand,I);
        std::cout<< I <<std::endl;
    }

};

int main()
{
        SomeClass sc;
    sc.compute_integral<16>();
        return 0;
}
```


### function integrate

```cpp
template <typename AnyClass ,
typename IntegrandType ,
typename ... Args>
static inline void integrate(
    const AnyClass *const C,
    IntegrandType & intgrl,
    IntegrandType(AnyClass::*)(const int &, const Args &...) const mfp,
    const Args &... args
)
```


Integrates non-static member function of arbitrary class in range [0,1] intgrlThe memory area to copy to. 

mfpThe member function pointer. 

[C](Classes/class_c.md)The pointer to ...


Sample code:

```cpp
#include <iostream>
#include <Eigen/Dense>
#include <Quadrature.h>

class SomeClass{

    Eigen::Matrix<double,3,3> integrand(const double& u) const {
        return Eigen::Matrix<double,3,3>::Ones()*u*u;
    }

    public:

    template <size_t qOrder>
    void compute_integral(){
        Eigen::Matrix<double,3,3> I=Eigen::Matrix<double,3,3>::Zero();
        model::Quadrature<1,qOrder,model::GaussLegendre>::integrate(this,&SomeClass::integrand,I);
        std::cout<< I <<std::endl;
    }

};

int main(){
        SomeClass sc;
 sc.compute_integral<16>();
        return 0;
}
```


### function execute

```cpp
template <typename AnyClass ,
typename ... Args>
static inline void execute(
    AnyClass *const C,
    void(AnyClass::*)(const VectorDim &, const Args &...) mfp,
    const Args &... args
)
```


Execute non-static member function of arbitrary class, at quadrature points in range [0,1]


### function execute

```cpp
template <typename AnyClass ,
typename ... Args>
static inline void execute(
    AnyClass *const C,
    void(AnyClass::*)(const int &, const Args &...) mfp,
    const Args &... args
)
```


Execute non-static member function of arbitrary class, at quadrature points in range [0,1]


## Public Attributes Documentation

### variable quadratureOrder

```cpp
static constexpr static size_t quadratureOrder =qOrder;
```


### variable abscissas

```cpp
static const Eigen::MatrixXd abscissas =QuadratureRule<dim,qOrder>::abcsissasAndWeights().template block<dim,qOrder>(0,0);
```

the static matrix storing abcsissa values 

The static const member data abscissas is initialized only once when Quadrature<1,qOrder,QuadratureRule> is first encountered. 


### variable weights

```cpp
static const Eigen::MatrixXd weights =QuadratureRule<dim,qOrder>::abcsissasAndWeights().template block<1,qOrder>(dim,0);
```

the static vector storing weight values 

The static const member data abscissas is initialized only once when Quadrature<1,qOrder,QuadratureRule> is first encountered. 


-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000