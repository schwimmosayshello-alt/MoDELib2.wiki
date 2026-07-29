---

![Diagram](images/struct_object__inherit__graph.jpg)
title: Object

---

# Object



 [More...](#detailed-description)

Inherited by [Vehicle](struct_vehicle)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [Object](struct_object) * | **[objRef](struct_object#function-objref)**([Object](struct_object) * obj) |
| [Object](struct_object) * | **[objUnref](struct_object#function-objunref)**([Object](struct_object) * obj) |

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

Updated on 2026-07-29 at 15:38:55 +0000
