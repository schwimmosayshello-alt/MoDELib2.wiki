---

![Diagram](images/class_javadoc___test__coll__graph.jpg)
title: Javadoc_Test

---

# Javadoc_Test



 [More...](#detailed-description)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[TEnum](class_javadoc___test#enum-tenum)** { TVal1, TVal2, TVal3} |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Javadoc_Test](class_javadoc___test#function-javadoc-test)**() |
| | **[~Javadoc_Test](class_javadoc___test#function-~javadoc-test)**() |
| int | **[testMe](class_javadoc___test#function-testme)**(int a, const char * s) |
| virtual void | **[testMeToo](class_javadoc___test#function-testmetoo)**(char c1, char c2) =0 |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| enum [Javadoc_Test::TEnum](class_javadoc___test#enum-tenum) * | **[enumPtr](class_javadoc___test#variable-enumptr)**  |
| enum [Javadoc_Test::TEnum](class_javadoc___test#enum-tenum) | **[enumVar](class_javadoc___test#variable-enumvar)**  |
| int | **[publicVar](class_javadoc___test#variable-publicvar)**  |
| int(*)(int a, int b) | **[handler](class_javadoc___test#variable-handler)**  |

## Detailed Description

```cpp
class Javadoc_Test;
```


[A](class_a) test class. [A](class_a) more elaborate class description. 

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


[A](class_a) constructor. [A](class_a) more elaborate description of the constructor. 


### function ~Javadoc_Test

```cpp
~Javadoc_Test()
```


[A](class_a) destructor. [A](class_a) more elaborate description of the destructor. 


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

  * [Javadoc_Test()](class_javadoc___test#function-javadoc-test)
  * [~Javadoc_Test()](class_javadoc___test#function-~javadoc-test)
  * [testMeToo()](class_javadoc___test#function-testmetoo)
  * [publicVar()](class_javadoc___test#variable-publicvar)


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


**See**: [testMe()](class_javadoc___test#function-testme)

[A](class_a) pure virtual member. 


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

Updated on 2026-07-29 at 15:48:48 +0000
