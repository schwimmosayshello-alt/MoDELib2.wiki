---
title: model::VTKsegments

---

# model::VTKsegments






`#include <VTKsegments.h>`

Inherits from std::deque< Eigen::Matrix< double, 3, 1 > >, std::map< std::pair< int, int >, StressStraight< 3 > >, std::vector< DislocationQuadraturePoint< 3, 0 > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[VTKsegments](Classes/classmodel_1_1_v_t_ksegments.md#function-vtksegments)**(const [std::string](Files/triangle_8cpp.md#variable-string) & folderName) |
| double | **[latticeParameter](Classes/classmodel_1_1_v_t_ksegments.md#function-latticeparameter)**() const |
| void | **[ExternalController](Classes/classmodel_1_1_v_t_ksegments.md#function-externalcontroller)**() |
| void | **[writeVTK](Classes/classmodel_1_1_v_t_ksegments.md#function-writevtk)**(const [std::string](Files/triangle_8cpp.md#variable-string) & vtkFilePrefix, std::map< std::pair< int, int >, std::pair< size_t, std::set< int >>> & segIDmap) const |
| void | **[readVTK](Classes/classmodel_1_1_v_t_ksegments.md#function-readvtk)**(const [std::string](Files/triangle_8cpp.md#variable-string) & vtkFilePrefix) |
| const std::deque< VectorDim > & | **[nodes](Classes/classmodel_1_1_v_t_ksegments.md#function-nodes)**() const |
| std::deque< VectorDim > & | **[nodes](Classes/classmodel_1_1_v_t_ksegments.md#function-nodes)**() |
| const std::map< std::pair< int, int >, [StressStraight](Classes/classmodel_1_1_stress_straight.md)< 3 > > & | **[segments](Classes/classmodel_1_1_v_t_ksegments.md#function-segments)**() const |
| std::map< std::pair< int, int >, [StressStraight](Classes/classmodel_1_1_stress_straight.md)< 3 > > & | **[segments](Classes/classmodel_1_1_v_t_ksegments.md#function-segments)**() |
| const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationQuadraturePoint](Classes/structmodel_1_1_dislocation_quadrature_point.md)< 3, 0 > > & | **[quadraturePoints](Classes/classmodel_1_1_v_t_ksegments.md#function-quadraturepoints)**() const |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [DislocationQuadraturePoint](Classes/structmodel_1_1_dislocation_quadrature_point.md)< 3, 0 > > & | **[quadraturePoints](Classes/classmodel_1_1_v_t_ksegments.md#function-quadraturepoints)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [TextFileParser](Classes/classmodel_1_1_text_file_parser.md) | **[perser](Classes/classmodel_1_1_v_t_ksegments.md#variable-perser)**  |
| const [PolycrystallineMaterialBase](Classes/structmodel_1_1_polycrystalline_material_base.md) | **[material](Classes/classmodel_1_1_v_t_ksegments.md#variable-material)**  |
| const double | **[quadPerLength](Classes/classmodel_1_1_v_t_ksegments.md#variable-quadperlength)**  |
| const MatrixDim | **[C2G](Classes/classmodel_1_1_v_t_ksegments.md#variable-c2g)**  |
| MatrixDim | **[externalStress](Classes/classmodel_1_1_v_t_ksegments.md#variable-externalstress)**  |
| std::shared_ptr< [StochasticForceGenerator](Classes/structmodel_1_1_stochastic_force_generator.md) > | **[stochasticForceGenerator](Classes/classmodel_1_1_v_t_ksegments.md#variable-stochasticforcegenerator)**  |

## Public Functions Documentation

### function VTKsegments

```cpp
VTKsegments(
    const std::string & folderName
)
```


### function latticeParameter

```cpp
double latticeParameter() const
```


### function ExternalController

```cpp
void ExternalController()
```


### function writeVTK

```cpp
void writeVTK(
    const std::string & vtkFilePrefix,
    std::map< std::pair< int, int >, std::pair< size_t, std::set< int >>> & segIDmap
) const
```


### function readVTK

```cpp
void readVTK(
    const std::string & vtkFilePrefix
)
```


### function nodes

```cpp
const std::deque< VectorDim > & nodes() const
```


### function nodes

```cpp
std::deque< VectorDim > & nodes()
```


### function segments

```cpp
const std::map< std::pair< int, int >, StressStraight< 3 > > & segments() const
```


### function segments

```cpp
std::map< std::pair< int, int >, StressStraight< 3 > > & segments()
```


### function quadraturePoints

```cpp
const std::vector< DislocationQuadraturePoint< 3, 0 > > & quadraturePoints() const
```


### function quadraturePoints

```cpp
std::vector< DislocationQuadraturePoint< 3, 0 > > & quadraturePoints()
```


## Public Attributes Documentation

### variable perser

```cpp
TextFileParser perser;
```


### variable material

```cpp
const PolycrystallineMaterialBase material;
```


### variable quadPerLength

```cpp
const double quadPerLength;
```


### variable C2G

```cpp
const MatrixDim C2G;
```


### variable externalStress

```cpp
MatrixDim externalStress;
```


### variable stochasticForceGenerator

```cpp
std::shared_ptr< StochasticForceGenerator > stochasticForceGenerator;
```


-------------------------------

Updated on 2026-07-28 at 14:46:03 +0000