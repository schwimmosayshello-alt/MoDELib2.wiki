---
title: examples/restypedef.cpp

---

# examples/restypedef.cpp

 [More...](#detailed-description)

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[CoordStruct](struct_coord_struct)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| typedef [CoordStruct](struct_coord_struct) | **[Coord](restypedef_8cpp#typedef-coord)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| [Coord](restypedef_8cpp#typedef-coord) | **[add](restypedef_8cpp#function-add)**([Coord](restypedef_8cpp#typedef-coord) c1, [Coord](restypedef_8cpp#typedef-coord) c2) |

## Detailed Description


An example of resolving typedefs. 

## Types Documentation

### typedef Coord

```cpp
typedef CoordStruct Coord;
```


Creates a type name for [CoordStruct](struct_coord_struct)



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

Updated on 2026-07-29 at 15:48:50 +0000
