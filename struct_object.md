---
title: Object

---

# Object



 [More...](#detailed-description)

Inherited by [Vehicle](Classes/struct_vehicle.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [Object](Classes/struct_object.md) * | **[objRef](Classes/struct_object.md#function-objref)**([Object](Classes/struct_object.md) * obj) |
| [Object](Classes/struct_object.md) * | **[objUnref](Classes/struct_object.md#function-objunref)**([Object](Classes/struct_object.md) * obj) |

## Detailed Description

```cpp
struct Object;
```


Base object class. 

## Public Functions Documentation

### function objRef

```cpp
Object * objRef(
    Object * obj
)
```


Increments object reference count by one. 


### function objUnref

```cpp
Object * objUnref(
    Object * obj
)
```


Decrements object reference count by one. 


-------------------------------

Updated on 2026-07-28 at 14:36:35 +0000