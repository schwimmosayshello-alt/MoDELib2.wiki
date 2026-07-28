---
title: QTstyle_Test
summary: A test class. 

---

# QTstyle_Test



[A]() test class.  [More...](#detailed-description)

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum| **[TEnum](Classes/class_q_tstyle___test.md#enum-tenum)** { TVal1, TVal2, TVal3}<br>An enum.  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[QTstyle_Test](Classes/class_q_tstyle___test.md#function-qtstyle-test)**()<br>[A]() constructor.  |
| | **[~QTstyle_Test](Classes/class_q_tstyle___test.md#function-~qtstyle-test)**()<br>[A]() destructor.  |
| int | **[testMe](Classes/class_q_tstyle___test.md#function-testme)**(int a, const char * s)<br>[A]() normal member taking two arguments and returning an integer value.  |
| virtual void | **[testMeToo](Classes/class_q_tstyle___test.md#function-testmetoo)**(char c1, char c2) =0<br>[A]() pure virtual member.  |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| enum [QTstyle_Test::TEnum](Classes/class_q_tstyle___test.md#enum-tenum) * | **[enumPtr](Classes/class_q_tstyle___test.md#variable-enumptr)** <br>Enum pointer.  |
| enum [QTstyle_Test::TEnum](Classes/class_q_tstyle___test.md#enum-tenum) | **[enumVar](Classes/class_q_tstyle___test.md#variable-enumvar)** <br>Enum variable.  |
| int | **[publicVar](Classes/class_q_tstyle___test.md#variable-publicvar)** <br>[A]() public variable.  |
| int(*)(int a, int b) | **[handler](Classes/class_q_tstyle___test.md#variable-handler)** <br>[A]() function variable.  |

## Detailed Description

```cpp
class QTstyle_Test;
```

[A]() test class. 

[A](Classes/class_a.md) more elaborate class description. 

## Public Types Documentation

### enum TEnum

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| TVal1 | |  Enum value TVal1.  |
| TVal2 | |  Enum value TVal2.  |
| TVal3 | |  Enum value TVal3.  |



An enum. 

More detailed enum description. 


## Public Functions Documentation

### function QTstyle_Test

```cpp
QTstyle_Test()
```

[A]() constructor. 

[A](Classes/class_a.md) more elaborate description of the constructor. 


### function ~QTstyle_Test

```cpp
~QTstyle_Test()
```

[A]() destructor. 

[A](Classes/class_a.md) more elaborate description of the destructor. 


### function testMe

```cpp
int testMe(
    int a,
    const char * s
)
```

[A]() normal member taking two arguments and returning an integer value. 

**Parameters**: 

  * **a** an integer argument. 
  * **s** a constant character pointer. 


**See**: [QTstyle_Test()](Classes/class_q_tstyle___test.md#function-qtstyle-test), [~QTstyle_Test()](Classes/class_q_tstyle___test.md#function-~qtstyle-test), [testMeToo()](Classes/class_q_tstyle___test.md#function-testmetoo) and [publicVar()](Classes/class_q_tstyle___test.md#variable-publicvar)

**Return**: The test results 

### function testMeToo

```cpp
virtual void testMeToo(
    char c1,
    char c2
) =0
```

[A]() pure virtual member. 

**Parameters**: 

  * **c1** the first argument. 
  * **c2** the second argument. 


**See**: [testMe()](Classes/class_q_tstyle___test.md#function-testme)

## Public Attributes Documentation

### variable enumPtr

```cpp
enum QTstyle_Test::TEnum * enumPtr;
```

Enum pointer. 

Details. 


### variable enumVar

```cpp
enum QTstyle_Test::TEnum enumVar;
```

Enum variable. 

Details. 


### variable publicVar

```cpp
int publicVar;
```

[A]() public variable. 

Details. 


### variable handler

```cpp
int(*)(int a, int b) handler;
```

[A]() function variable. 

Details. 


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000