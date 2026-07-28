---
title: examples/restypedef.cpp

---

# examples/restypedef.cpp

 [More...](#detailed-description)

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[CoordStruct](Classes/struct_coord_struct.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| typedef [CoordStruct](Classes/struct_coord_struct.md) | **[Coord](Files/restypedef_8cpp.md#typedef-coord)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| [Coord](Files/restypedef_8cpp.md#typedef-coord) | **[add](Files/restypedef_8cpp.md#function-add)**([Coord](Files/restypedef_8cpp.md#typedef-coord) c1, [Coord](Files/restypedef_8cpp.md#typedef-coord) c2) |

## Detailed Description


An example of resolving typedefs. 

## Types Documentation

### typedef Coord

```cpp
typedef CoordStruct Coord;
```


Creates a type name for [CoordStruct](Classes/struct_coord_struct.md)



## Functions Documentation

### function add

```cpp
Coord add(
    Coord c1,
    Coord c2
)
```


This function returns the addition of _c1_ and _c2_, i.e: (c1.x+c2.x,c1.y+c2.y) 




## Source code

```cpp

struct CoordStruct
{
  float x;
  float y;
};

typedef CoordStruct Coord;

Coord add(Coord c1,Coord c2)
{
}
```


-------------------------------

Updated on 2026-07-28 at 15:02:39 +0000
