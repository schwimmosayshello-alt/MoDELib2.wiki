---
title: model::CRTP
summary: Implementation of the Curiously Recurring Template Pattern (CRTP). CRTP achieves static polyphormism by offerings access to the derived class within the base class. 

---

# model::CRTP



Implementation of the Curiously Recurring Template Pattern ([CRTP]()). [CRTP]() achieves static polyphormism by offerings access to the derived class within the base class.  [More...](#detailed-description)


`#include <CRTP.h>`

Inherited by [model::Loop< DislocationLoop< _dim > >](Classes/classmodel_1_1_loop.md), [model::LoopLink< DislocationLoopLink< dim > >](Classes/classmodel_1_1_loop_link.md), [model::LoopNetwork< DislocationNetwork< dim > >](Classes/classmodel_1_1_loop_network.md), [model::LoopNode< DislocationLoopNode< dim > >](Classes/classmodel_1_1_loop_node.md), [model::NetworkLink< DislocationSegment< dim > >](Classes/classmodel_1_1_network_link.md), [model::NetworkNode< DislocationNode< dim > >](Classes/classmodel_1_1_network_node.md), [model::KeyConstructableSharedPtrFactory< Derived, ValueType >](Classes/structmodel_1_1_key_constructable_shared_ptr_factory.md), [model::Loop< Derived >](Classes/classmodel_1_1_loop.md), [model::LoopLink< Derived >](Classes/classmodel_1_1_loop_link.md), [model::LoopNetwork< Derived >](Classes/classmodel_1_1_loop_network.md), [model::LoopNode< Derived >](Classes/classmodel_1_1_loop_node.md), [model::NetworkLink< Derived >](Classes/classmodel_1_1_network_link.md), [model::NetworkNode< Derived >](Classes/classmodel_1_1_network_node.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](Classes/classmodel_1_1_c_r_t_p.md#function-crtp)**()<br>The default constructor.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**()<br>[A](Classes/class_a.md) reference to the derived object.  |
| Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**()<br>[A](Classes/class_a.md) pointer to the derived object.  |
| const Derived & | **[derived](Classes/classmodel_1_1_c_r_t_p.md#function-derived)**() const<br>[A](Classes/class_a.md) reference to the const derived object.  |
| const Derived * | **[p_derived](Classes/classmodel_1_1_c_r_t_p.md#function-p-derived)**() const<br>[A](Classes/class_a.md) pointer to the const derived object.  |

## Detailed Description

```cpp
template <typename Derived >
class model::CRTP;
```

Implementation of the Curiously Recurring Template Pattern ([CRTP]()). [CRTP]() achieves static polyphormism by offerings access to the derived class within the base class. 
## Public Functions Documentation

### function CRTP

```cpp
inline CRTP()
```

The default constructor. 

Sample use:

```cpp
#include <iostream>
#include <CRTP.h>

template <typename Derived>
class BaseClass : public CRTP<Derived>{
       public:
       void print() const {std::cout<<"Base class of DerivedClass"<< this->p_derived()->id()<<std::endl;}
};

class DerivedClass1 : public BaseClass<DerivedClass1>{
       public:
       int id() const {return 1;}
};

class DerivedClass2 : public BaseClass<DerivedClass2>{
       public:
       int id() const {return 2;}
};

int main(){
       DerivedClass1 dc1;
       DerivedClass2 dc2;
       dc1.print();
       dc2.print();
}      
```


## Protected Functions Documentation

### function derived

```cpp
inline Derived & derived()
```

[A](Classes/class_a.md) reference to the derived object. 

### function p_derived

```cpp
inline Derived * p_derived()
```

[A](Classes/class_a.md) pointer to the derived object. 

### function derived

```cpp
inline const Derived & derived() const
```

[A](Classes/class_a.md) reference to the const derived object. 

### function p_derived

```cpp
inline const Derived * p_derived() const
```

[A](Classes/class_a.md) pointer to the const derived object. 

-------------------------------

Updated on 2026-07-23 at 17:34:06 +0000