---
title: model::TriangularMesh

---

# model::TriangularMesh






`#include <TriangularMesh.h>`

Inherits from std::deque< Eigen::Vector2d >, std::deque< Eigen::Vector3i >

Inherited by [model::DDPlaneField](Classes/structmodel_1_1_d_d_plane_field.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const Eigen::Vector2d & | **[vertex](Classes/classmodel_1_1_triangular_mesh.md#function-vertex)**(const size_t & vID) |
| std::deque< Eigen::Vector2d > & | **[vertices](Classes/classmodel_1_1_triangular_mesh.md#function-vertices)**() |
| const std::deque< Eigen::Vector2d > & | **[vertices](Classes/classmodel_1_1_triangular_mesh.md#function-vertices)**() const |
| std::deque< Eigen::Vector3i > & | **[triangles](Classes/classmodel_1_1_triangular_mesh.md#function-triangles)**() |
| const std::deque< Eigen::Vector3i > & | **[triangles](Classes/classmodel_1_1_triangular_mesh.md#function-triangles)**() const |
| void | **[reMesh](Classes/classmodel_1_1_triangular_mesh.md#function-remesh)**(const std::deque< Eigen::Matrix< double, 2, 1 >> & boundaryPts, const std::deque< Eigen::Matrix< double, 2, 1 >> & internalPts, const double & meshSize, const [std::string](Files/triangle_8cpp.md#variable-string) & flags) |
| void | **[reMesh](Classes/classmodel_1_1_triangular_mesh.md#function-remesh)**(const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< double, 2, 1 >> & points, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< Eigen::Matrix< int, 2, 1 >> & segments, const double & meshSize, const [std::string](Files/triangle_8cpp.md#variable-string) & flags) |

## Public Functions Documentation

### function vertex

```cpp
const Eigen::Vector2d & vertex(
    const size_t & vID
)
```


### function vertices

```cpp
std::deque< Eigen::Vector2d > & vertices()
```


### function vertices

```cpp
const std::deque< Eigen::Vector2d > & vertices() const
```


### function triangles

```cpp
std::deque< Eigen::Vector3i > & triangles()
```


### function triangles

```cpp
const std::deque< Eigen::Vector3i > & triangles() const
```


### function reMesh

```cpp
void reMesh(
    const std::deque< Eigen::Matrix< double, 2, 1 >> & boundaryPts,
    const std::deque< Eigen::Matrix< double, 2, 1 >> & internalPts,
    const double & meshSize,
    const std::string & flags
)
```


### function reMesh

```cpp
void reMesh(
    const std::vector< Eigen::Matrix< double, 2, 1 >> & points,
    const std::vector< Eigen::Matrix< int, 2, 1 >> & segments,
    const double & meshSize,
    const std::string & flags
)
```


-------------------------------

Updated on 2026-07-23 at 17:57:58 +0000