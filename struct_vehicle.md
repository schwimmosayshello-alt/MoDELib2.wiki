---
title: Vehicle

---

# Vehicle



 [More...](#detailed-description)

Inherits from [Object](Classes/struct_object.md)

Inherited by [Car](Classes/struct_car.md), [Truck](Classes/struct_truck.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[vehicleStart](Classes/struct_vehicle.md#function-vehiclestart)**([Vehicle](Classes/struct_vehicle.md) * obj) |
| void | **[vehicleStop](Classes/struct_vehicle.md#function-vehiclestop)**([Vehicle](Classes/struct_vehicle.md) * obj) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Object](Classes/struct_object.md) | **[base](Classes/struct_vehicle.md#variable-base)** <br>Base class.  |

## Additional inherited members

**Public Functions inherited from [Object](Classes/struct_object.md)**

|                | Name           |
| -------------- | -------------- |
| [Object](Classes/struct_object.md) * | **[objRef](Classes/struct_object.md#function-objref)**([Object](Classes/struct_object.md) * obj) |
| [Object](Classes/struct_object.md) * | **[objUnref](Classes/struct_object.md#function-objunref)**([Object](Classes/struct_object.md) * obj) |


## Detailed Description

```cpp
struct Vehicle;
```


[Vehicle](Classes/struct_vehicle.md) class. 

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

Updated on 2026-07-23 at 17:34:05 +0000