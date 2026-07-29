---

![Diagram](images/classmodel_1_1_c_r_t_p__inherit__graph.jpg)
title: model::CRTP
summary: Implementation of the Curiously Recurring Template Pattern (CRTP). CRTP achieves static polyphormism by offerings access to the derived class within the base class. 

---

# model::CRTP



Implementation of the Curiously Recurring Template Pattern ([CRTP]()). [CRTP]() achieves static polyphormism by offerings access to the derived class within the base class.  [More...](#detailed-description)


`#include <CRTP.h>`

Inherited by [model::Loop< DislocationLoop< _dim > >](classmodel_1_1_loop), [model::LoopLink< DislocationLoopLink< dim > >](classmodel_1_1_loop_link), [model::LoopNetwork< DislocationNetwork< dim > >](classmodel_1_1_loop_network), [model::LoopNode< DislocationLoopNode< dim > >](classmodel_1_1_loop_node), [model::NetworkLink< DislocationSegment< dim > >](classmodel_1_1_network_link), [model::NetworkNode< DislocationNode< dim > >](classmodel_1_1_network_node), [model::KeyConstructableSharedPtrFactory< Derived, ValueType >](structmodel_1_1_key_constructable_shared_ptr_factory), [model::Loop< Derived >](classmodel_1_1_loop), [model::LoopLink< Derived >](classmodel_1_1_loop_link), [model::LoopNetwork< Derived >](classmodel_1_1_loop_network), [model::LoopNode< Derived >](classmodel_1_1_loop_node), [model::NetworkLink< Derived >](classmodel_1_1_network_link), [model::NetworkNode< Derived >](classmodel_1_1_network_node)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CRTP](classmodel_1_1_c_r_t_p#function-crtp)**()<br>The default constructor.  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**()<br>[A](class_a) reference to the derived object.  |
| Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**()<br>[A](class_a) pointer to the derived object.  |
| const Derived & | **[derived](classmodel_1_1_c_r_t_p#function-derived)**() const<br>[A](class_a) reference to the const derived object.  |
| const Derived * | **[p_derived](classmodel_1_1_c_r_t_p#function-p-derived)**() const<br>[A](class_a) pointer to the const derived object.  |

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

[A](class_a) reference to the derived object. 

### function p_derived

```cpp
inline Derived * p_derived()
```

[A](class_a) pointer to the derived object. 

### function derived

```cpp
inline const Derived & derived() const
```

[A](class_a) reference to the const derived object. 

### function p_derived

```cpp
inline const Derived * p_derived() const
```

[A](class_a) pointer to the const derived object. 

-------------------------------

Updated on 2026-07-29 at 15:48:49 +0000
