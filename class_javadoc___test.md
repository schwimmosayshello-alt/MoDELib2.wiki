---
title: Javadoc_Test

---

# Javadoc_Test



 [More...](#detailed-description)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[TEnum](Classes/class_javadoc___test.md#enum-tenum)** { TVal1, TVal2, TVal3} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Javadoc_Test](Classes/class_javadoc___test.md#function-javadoc-test)**() |
| | **[~Javadoc_Test](Classes/class_javadoc___test.md#function-~javadoc-test)**() |
| int | **[testMe](Classes/class_javadoc___test.md#function-testme)**(int a, const char * s) |
| virtual void | **[testMeToo](Classes/class_javadoc___test.md#function-testmetoo)**(char c1, char c2) =0 |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| enum [Javadoc_Test::TEnum](Classes/class_javadoc___test.md#enum-tenum) * | **[enumPtr](Classes/class_javadoc___test.md#variable-enumptr)**  |
| enum [Javadoc_Test::TEnum](Classes/class_javadoc___test.md#enum-tenum) | **[enumVar](Classes/class_javadoc___test.md#variable-enumvar)**  |
| int | **[publicVar](Classes/class_javadoc___test.md#variable-publicvar)**  |
| int(*)(int a, int b) | **[handler](Classes/class_javadoc___test.md#variable-handler)**  |

## Detailed Description

```cpp
class Javadoc_Test;
```


[A](Classes/class_a.md) test class. [A](Classes/class_a.md) more elaborate class description. 

## Public Types Documentation

### enum TEnum

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| TVal1 | |  enum value TVal1.  |
| TVal2 | |  enum value TVal2.  |
| TVal3 | |  enum value TVal3.  |




An enum. More detailed enum description. 


## Public Functions Documentation

### function Javadoc_Test

```cpp
Javadoc_Test()
```


[A](Classes/class_a.md) constructor. [A](Classes/class_a.md) more elaborate description of the constructor. 


### function ~Javadoc_Test

```cpp
~Javadoc_Test()
```


[A](Classes/class_a.md) destructor. [A](Classes/class_a.md) more elaborate description of the destructor. 


### function testMe

```cpp
int testMe(
    int a,
    const char * s
)
```


**Parameters**: 

  * **a** an integer argument. 
  * **s** a constant character pointer. 


**See**: 

  * [Javadoc_Test()](Classes/class_javadoc___test.md#function-javadoc-test)
  * [~Javadoc_Test()](Classes/class_javadoc___test.md#function-~javadoc-test)
  * [testMeToo()](Classes/class_javadoc___test.md#function-testmetoo)
  * [publicVar()](Classes/class_javadoc___test.md#variable-publicvar)


**Return**: The test results 

a normal member taking two arguments and returning an integer value. 


### function testMeToo

```cpp
virtual void testMeToo(
    char c1,
    char c2
) =0
```


**Parameters**: 

  * **c1** the first argument. 
  * **c2** the second argument. 


**See**: [testMe()](Classes/class_javadoc___test.md#function-testme)

[A](Classes/class_a.md) pure virtual member. 


## Public Attributes Documentation

### variable enumPtr

```cpp
enum Javadoc_Test::TEnum * enumPtr;
```


enum pointer. Details. 


### variable enumVar

```cpp
enum Javadoc_Test::TEnum enumVar;
```


enum variable. Details. 


### variable publicVar

```cpp
int publicVar;
```


a public variable. Details. 


### variable handler

```cpp
int(*)(int a, int b) handler;
```


a function variable. Details. 


-------------------------------

Updated on 2026-07-21 at 18:38:10 +0000