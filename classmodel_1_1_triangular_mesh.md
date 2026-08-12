---

![Diagram](images/classmodel_1_1_triangular_mesh__inherit__graph.jpg)
title: model::TriangularMesh

---

# model::TriangularMesh






`#include <TriangularMesh.h>`

Inherits from std::deque< Eigen::Vector2d >, std::deque< Eigen::Vector3i >

Inherited by [model::DDPlaneField](structmodel_1_1_d_d_plane_field)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| const Eigen::Vector2d & | **[vertex](classmodel_1_1_triangular_mesh#function-vertex)**(const size_t & vID) |
| std::deque< Eigen::Vector2d > & | **[vertices](classmodel_1_1_triangular_mesh#function-vertices)**() |
| const std::deque< Eigen::Vector2d > & | **[vertices](classmodel_1_1_triangular_mesh#function-vertices)**() const |
| std::deque< Eigen::Vector3i > & | **[triangles](classmodel_1_1_triangular_mesh#function-triangles)**() |
| const std::deque< Eigen::Vector3i > & | **[triangles](classmodel_1_1_triangular_mesh#function-triangles)**() const |
| void | **[reMesh](classmodel_1_1_triangular_mesh#function-remesh)**(const std::deque< Eigen::Matrix< double, 2, 1 >> & boundaryPts, const std::deque< Eigen::Matrix< double, 2, 1 >> & internalPts, const double & meshSize, const [std::string](triangle_8cpp#variable-string) & flags) |
| void | **[reMesh](classmodel_1_1_triangular_mesh#function-remesh)**(const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< double, 2, 1 >> & points, const [std::vector](infinite_displacement_8m#function-vector)< Eigen::Matrix< int, 2, 1 >> & segments, const double & meshSize, const [std::string](triangle_8cpp#variable-string) & flags) |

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

Updated on 2026-08-12 at 16:27:00 +0000
