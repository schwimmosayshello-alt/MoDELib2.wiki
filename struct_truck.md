---

![Diagram](images/struct_truck__inherit__graph.jpg)
title: Truck

---

# Truck



 [More...](#detailed-description)

Inherits from [Vehicle](struct_vehicle), [Object](struct_object)

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Vehicle](struct_vehicle) | **[base](struct_truck#variable-base)** <br>Base class.  |

## Additional inherited members

**Public Functions inherited from [Vehicle](struct_vehicle)**

|                | Name           |
| -------------- | -------------- |
| void | **[vehicleStart](struct_vehicle#function-vehiclestart)**([Vehicle](struct_vehicle) * obj) |
| void | **[vehicleStop](struct_vehicle#function-vehiclestop)**([Vehicle](struct_vehicle) * obj) |

**Public Functions inherited from [Object](struct_object)**

|                | Name           |
| -------------- | -------------- |
| [Object](struct_object) * | **[objRef](struct_object#function-objref)**([Object](struct_object) * obj) |
| [Object](struct_object) * | **[objUnref](struct_object#function-objunref)**([Object](struct_object) * obj) |


## Detailed Description

```cpp
struct Truck;
```


[Truck](struct_truck) class. 

## Protected Attributes Documentation

### variable base

```cpp
Vehicle base;
```

Base class. 

-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
