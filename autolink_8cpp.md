---
title: examples/autolink.cpp

---

# examples/autolink.cpp

 [More...](#detailed-description)

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Autolink_Test](class_autolink___test)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum| **[GlobEnum](autolink_8cpp#enum-globenum)** { GVal1, GVal2} |
| typedef [Autolink_Test](class_autolink___test) | **[B](autolink_8cpp#typedef-b)**  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| int | **[globVar](autolink_8cpp#variable-globvar)**  |

## Detailed Description


Testing automatic link generation.

[A](class_a) link to a member of the [Autolink_Test](class_autolink___test) class: [Autolink_Test::member](class_autolink___test#function-member),

More specific links to the each of the overloaded members: [Autolink_Test::member(int)](class_autolink___test#function-member) and [Autolink_Test::member(int,int)](class_autolink___test#function-member)

[A](class_a) link to a protected member variable of [Autolink_Test](class_autolink___test): [Autolink_Test::var](class_autolink___test#variable-var),

[A](class_a) link to the global enumeration type [GlobEnum](autolink_8cpp#enum-globenum).

[A](class_a) link to the define #ABS(x).

[A](class_a) link to the destructor of the [Autolink_Test](class_autolink___test) class: [Autolink_Test::~Autolink_Test](class_autolink___test#function-~autolink-test),

[A](class_a) link to the typedef [B](class_b).

[A](class_a) link to the enumeration type [Autolink_Test::EType](class_autolink___test#enum-etype)

[A](class_a) link to some enumeration values [Autolink_Test::Val1](class_autolink___test#enumvalue-val1) and [GVal2](autolink_8cpp#enumvalue-gval2)

## Types Documentation

### enum GlobEnum

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| GVal1 | |  global enum value 1  |
| GVal2 | |  global enum value 2  |




[A](class_a) global enum. 


### typedef B

```cpp
typedef Autolink_Test B;
```


[A](class_a) type definition. 




## Attributes Documentation

### variable globVar

```cpp
int globVar;
```


[A](class_a) global variable. 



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

Updated on 2026-07-29 at 15:47:15 +0000
