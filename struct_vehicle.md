---

![Diagram](images/struct_vehicle__inherit__graph.jpg)
title: Vehicle

---

# Vehicle



 [More...](#detailed-description)

Inherits from [Object](struct_object)

Inherited by [Car](struct_car), [Truck](struct_truck)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vehicleStart](struct_vehicle#function-vehiclestart)**([Vehicle](struct_vehicle) * obj) |
| void | **[vehicleStop](struct_vehicle#function-vehiclestop)**([Vehicle](struct_vehicle) * obj) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Object](struct_object) | **[base](struct_vehicle#variable-base)** <br>Base class.  |

## Additional inherited members

**Public Functions inherited from [Object](struct_object)**

|                | Name           |
| -------------- | -------------- |
| [Object](struct_object) * | **[objRef](struct_object#function-objref)**([Object](struct_object) * obj) |
| [Object](struct_object) * | **[objUnref](struct_object#function-objunref)**([Object](struct_object) * obj) |


## Detailed Description

```cpp
struct Vehicle;
```


[Vehicle](struct_vehicle) class. 

## Public Functions Documentation

### function vehicleStart

```cpp
void vehicleStart(
    Vehicle * obj
)
```


Starts the vehicle. 


### function vehicleStop

```cpp
void vehicleStop(
    Vehicle * obj
)
```


Stops the vehicle. 


## Protected Attributes Documentation

### variable base

```cpp
Object base;
```

Base class. 

-------------------------------

Updated on 2026-07-29 at 15:48:48 +0000
