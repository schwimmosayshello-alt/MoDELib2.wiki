---
title: examples/manual.c

---

# examples/manual.c



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Object](Classes/struct_object.md)**  |
| struct | **[Vehicle](Classes/struct_vehicle.md)**  |
| struct | **[Car](Classes/struct_car.md)**  |
| struct | **[Truck](Classes/struct_truck.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| typedef struct [Object](Classes/struct_object.md) | **[Object](Files/manual_8c.md#typedef-object)** <br>[Object](Classes/struct_object.md) type.  |
| typedef struct [Vehicle](Classes/struct_vehicle.md) | **[Vehicle](Files/manual_8c.md#typedef-vehicle)** <br>[Vehicle](Classes/struct_vehicle.md) type.  |
| typedef struct [Car](Classes/struct_car.md) | **[Car](Files/manual_8c.md#typedef-car)** <br>[Car](Classes/struct_car.md) type.  |
| typedef struct [Truck](Classes/struct_truck.md) | **[Truck](Files/manual_8c.md#typedef-truck)** <br>[Truck](Classes/struct_truck.md) type.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](Files/manual_8c.md#function-main)**(void ) |

## Types Documentation

### typedef Object

```cpp
typedef struct Object Object;
```

[Object](Classes/struct_object.md) type. 

### typedef Vehicle

```cpp
typedef struct Vehicle Vehicle;
```

[Vehicle](Classes/struct_vehicle.md) type. 

### typedef Car

```cpp
typedef struct Car Car;
```

[Car](Classes/struct_car.md) type. 

### typedef Truck

```cpp
typedef struct Truck Truck;
```

[Truck](Classes/struct_truck.md) type. 


## Functions Documentation

### function main

```cpp
int main(
    void 
)
```


Main function.

Ref [vehicleStart()](Classes/struct_vehicle.md#function-vehiclestart), [objRef()](Classes/struct_object.md#function-objref), [objUnref()](Classes/struct_object.md#function-objunref). 




## Source code

```cpp

typedef struct Object Object;   
typedef struct Vehicle Vehicle; 
typedef struct Car Car;         
typedef struct Truck Truck;     

struct Object
{
  int ref;    
};


static Object * objRef(Object *obj);


static Object * objUnref(Object *obj);


struct Vehicle
{
  Object base;    
};


void vehicleStart(Vehicle *obj);


void vehicleStop(Vehicle *obj);


struct Car
{
  Vehicle base;    
};


struct Truck
{
  Vehicle base;    
};


int main(void)
{
  Car c;
  vehicleStart((Vehicle*) &c);
}
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
