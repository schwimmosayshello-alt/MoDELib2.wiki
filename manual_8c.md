---
title: examples/manual.c

---

# examples/manual.c



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Object](struct_object)**  |
| struct | **[Vehicle](struct_vehicle)**  |
| struct | **[Car](struct_car)**  |
| struct | **[Truck](struct_truck)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| typedef struct [Object](struct_object) | **[Object](manual_8c#typedef-object)** <br>[Object](struct_object) type.  |
| typedef struct [Vehicle](struct_vehicle) | **[Vehicle](manual_8c#typedef-vehicle)** <br>[Vehicle](struct_vehicle) type.  |
| typedef struct [Car](struct_car) | **[Car](manual_8c#typedef-car)** <br>[Car](struct_car) type.  |
| typedef struct [Truck](struct_truck) | **[Truck](manual_8c#typedef-truck)** <br>[Truck](struct_truck) type.  |

## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](manual_8c#function-main)**(void ) |

## Types Documentation

### typedef Object

```cpp
typedef struct Object Object;
```

[Object](struct_object) type. 

### typedef Vehicle

```cpp
typedef struct Vehicle Vehicle;
```

[Vehicle](struct_vehicle) type. 

### typedef Car

```cpp
typedef struct Car Car;
```

[Car](struct_car) type. 

### typedef Truck

```cpp
typedef struct Truck Truck;
```

[Truck](struct_truck) type. 


## Functions Documentation

### function main

```cpp
int main(
    void 
)
```


Main function.

Ref [vehicleStart()](struct_vehicle#function-vehiclestart), [objRef()](struct_object#function-objref), [objUnref()](struct_object#function-objunref). 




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

Updated on 2026-07-29 at 15:47:15 +0000
