---

![Diagram](images/classmodel_1_1_v_t_ksegments__inherit__graph.jpg)
title: model::VTKsegments

---

# model::VTKsegments






`#include <VTKsegments.h>`

Inherits from std::deque< Eigen::Matrix< double, 3, 1 > >, std::map< std::pair< int, int >, StressStraight< 3 > >, std::vector< DislocationQuadraturePoint< 3, 0 > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[VTKsegments](classmodel_1_1_v_t_ksegments#function-vtksegments)**(const [std::string](triangle_8cpp#variable-string) & folderName) |
| double | **[latticeParameter](classmodel_1_1_v_t_ksegments#function-latticeparameter)**() const |
| void | **[ExternalController](classmodel_1_1_v_t_ksegments#function-externalcontroller)**() |
| void | **[writeVTK](classmodel_1_1_v_t_ksegments#function-writevtk)**(const [std::string](triangle_8cpp#variable-string) & vtkFilePrefix, std::map< std::pair< int, int >, std::pair< size_t, std::set< int >>> & segIDmap) const |
| void | **[readVTK](classmodel_1_1_v_t_ksegments#function-readvtk)**(const [std::string](triangle_8cpp#variable-string) & vtkFilePrefix) |
| const std::deque< VectorDim > & | **[nodes](classmodel_1_1_v_t_ksegments#function-nodes)**() const |
| std::deque< VectorDim > & | **[nodes](classmodel_1_1_v_t_ksegments#function-nodes)**() |
| const std::map< std::pair< int, int >, [StressStraight](classmodel_1_1_stress_straight)< 3 > > & | **[segments](classmodel_1_1_v_t_ksegments#function-segments)**() const |
| std::map< std::pair< int, int >, [StressStraight](classmodel_1_1_stress_straight)< 3 > > & | **[segments](classmodel_1_1_v_t_ksegments#function-segments)**() |
| const [std::vector](infinite_displacement_8m#function-vector)< [DislocationQuadraturePoint](structmodel_1_1_dislocation_quadrature_point)< 3, 0 > > & | **[quadraturePoints](classmodel_1_1_v_t_ksegments#function-quadraturepoints)**() const |
| [std::vector](infinite_displacement_8m#function-vector)< [DislocationQuadraturePoint](structmodel_1_1_dislocation_quadrature_point)< 3, 0 > > & | **[quadraturePoints](classmodel_1_1_v_t_ksegments#function-quadraturepoints)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [TextFileParser](classmodel_1_1_text_file_parser) | **[perser](classmodel_1_1_v_t_ksegments#variable-perser)**  |
| const [PolycrystallineMaterialBase](structmodel_1_1_polycrystalline_material_base) | **[material](classmodel_1_1_v_t_ksegments#variable-material)**  |
| const double | **[quadPerLength](classmodel_1_1_v_t_ksegments#variable-quadperlength)**  |
| const MatrixDim | **[C2G](classmodel_1_1_v_t_ksegments#variable-c2g)**  |
| MatrixDim | **[externalStress](classmodel_1_1_v_t_ksegments#variable-externalstress)**  |
| std::shared_ptr< [StochasticForceGenerator](structmodel_1_1_stochastic_force_generator) > | **[stochasticForceGenerator](classmodel_1_1_v_t_ksegments#variable-stochasticforcegenerator)**  |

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

Updated on 2026-07-29 at 15:47:12 +0000
