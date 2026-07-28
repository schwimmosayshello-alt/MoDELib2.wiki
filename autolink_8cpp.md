---
title: examples/autolink.cpp

---

# examples/autolink.cpp

 [More...](#detailed-description)

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Autolink_Test](Classes/class_autolink___test.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[GlobEnum](Files/autolink_8cpp.md#enum-globenum)** { GVal1, GVal2} |
| typedef [Autolink_Test](Classes/class_autolink___test.md) | **[B](Files/autolink_8cpp.md#typedef-b)**  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[globVar](Files/autolink_8cpp.md#variable-globvar)**  |

## Detailed Description


Testing automatic link generation.

[A](Classes/class_a.md) link to a member of the [Autolink_Test](Classes/class_autolink___test.md) class: [Autolink_Test::member](Classes/class_autolink___test.md#function-member),

More specific links to the each of the overloaded members: [Autolink_Test::member(int)](Classes/class_autolink___test.md#function-member) and [Autolink_Test::member(int,int)](Classes/class_autolink___test.md#function-member)

[A](Classes/class_a.md) link to a protected member variable of [Autolink_Test](Classes/class_autolink___test.md): [Autolink_Test::var](Classes/class_autolink___test.md#variable-var),

[A](Classes/class_a.md) link to the global enumeration type [GlobEnum](Files/autolink_8cpp.md#enum-globenum).

[A](Classes/class_a.md) link to the define #ABS(x).

[A](Classes/class_a.md) link to the destructor of the [Autolink_Test](Classes/class_autolink___test.md) class: [Autolink_Test::~Autolink_Test](Classes/class_autolink___test.md#function-~autolink-test),

[A](Classes/class_a.md) link to the typedef [B](Classes/class_b.md).

[A](Classes/class_a.md) link to the enumeration type [Autolink_Test::EType](Classes/class_autolink___test.md#enum-etype)

[A](Classes/class_a.md) link to some enumeration values [Autolink_Test::Val1](Classes/class_autolink___test.md#enumvalue-val1) and [GVal2](Files/autolink_8cpp.md#enumvalue-gval2)

## Types Documentation

### enum GlobEnum

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| GVal1 | |  global enum value 1  |
| GVal2 | |  global enum value 2  |




[A](Classes/class_a.md) global enum. 


### typedef B

```cpp
typedef Autolink_Test B;
```


[A](Classes/class_a.md) type definition. 




## Attributes Documentation

### variable globVar

```cpp
int globVar;
```


[A](Classes/class_a.md) global variable. 



## Source code

```cpp

class Autolink_Test
{
  public:
    Autolink_Test();               
   ~Autolink_Test();               
    void member(int);     
    void member(int,int); 
    enum EType { 
      Val1,               
      Val2                
    };                

  protected:
    int var;              
};

Autolink_Test::Autolink_Test() { }

Autolink_Test::~Autolink_Test() { }

int globVar;

enum GlobEnum { 
                GVal1,    
                GVal2     
              };

#define ABS(x) (((x)>0)?(x):-(x))

typedef Autolink_Test B;
```


-------------------------------

Updated on 2026-07-28 at 14:46:05 +0000
