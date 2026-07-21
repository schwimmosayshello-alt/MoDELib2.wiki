---
title: modlibUtils::PolyCrystalFile

---

# modlibUtils::PolyCrystalFile





Inherits from dict

## Public Functions

|                | Name           |
| -------------- | -------------- |
| def | **[__init__](Classes/classmodlib_utils_1_1_poly_crystal_file.md#function---init--)**(self self, [materialFile](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-materialfile) materialFile) |
| def | **[compute](Classes/classmodlib_utils_1_1_poly_crystal_file.md#function-compute)**(self self) |
| def | **[write](Classes/classmodlib_utils_1_1_poly_crystal_file.md#function-write)**(self self, folderName folderName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [string](Files/triangle_8cpp.md#variable-string) | **[materialFile](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-materialfile)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[crystalStructure](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-crystalstructure)**  |
| float | **[absoluteTemperature](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-absolutetemperature)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[dislocationMobilityType](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-dislocationmobilitytype)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[meshFile](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-meshfile)**  |
| | **[grain1globalX1](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-grain1globalx1)**  |
| | **[grain1globalX3](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-grain1globalx3)**  |
| | **[A](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-a)**  |
| | **[invA](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-inva)**  |
| int | **[alignToSlipSystem0](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-aligntoslipsystem0)**  |
| | **[boxEdges](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-boxedges)**  |
| | **[boxEdgesLatticeDirections](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-boxedgeslatticedirections)**  |
| | **[boxEdgesLatticeLengths](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-boxedgeslatticelengths)**  |
| | **[boxScaling](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-boxscaling)**  |
| | **[C2G](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-c2g)**  |
| | **[F](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-f)**  |
| | **[X0](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-x0)**  |
| | **[periodicFaceIDs](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-periodicfaceids)**  |
| | **[materialFile](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-materialfile)**  |
| | **[crystalStructure](Classes/classmodlib_utils_1_1_poly_crystal_file.md#variable-crystalstructure)**  |

## Public Functions Documentation

### function __init__

```python
def __init__(
    self self,
    materialFile materialFile
)
```


### function compute

```python
def compute(
    self self
)
```


### function write

```python
def write(
    self self,
    folderName folderName
)
```


## Public Attributes Documentation

### variable materialFile

```python
static string materialFile = '';
```


### variable crystalStructure

```python
static string crystalStructure = '';
```


### variable absoluteTemperature

```python
static float absoluteTemperature = 300.0;
```


### variable dislocationMobilityType

```python
static string dislocationMobilityType = 'default';
```


### variable meshFile

```python
static string meshFile = '../../Library/Meshes/unitCube.msh';
```


### variable grain1globalX1

```python
static grain1globalX1 = np.array([1,0,0]);
```


### variable grain1globalX3

```python
static grain1globalX3 = np.array([0,0,1]);
```


### variable A

```python
static A = np.zeros((3,3));
```


### variable invA

```python
static invA = np.zeros((3,3));
```


### variable alignToSlipSystem0

```python
static int alignToSlipSystem0 = 0;
```


### variable boxEdges

```python
static boxEdges = np.array([[1,0,0],[0,1,0],[0,0,1]]);
```


### variable boxEdgesLatticeDirections

```python
static boxEdgesLatticeDirections = np.zeros((3,3));
```


### variable boxEdgesLatticeLengths

```python
static boxEdgesLatticeLengths = np.array([1.,1.,1.]);
```


### variable boxScaling

```python
static boxScaling = np.array([1000,1000,1000]);
```


### variable C2G

```python
static C2G = np.zeros((3,3));
```


### variable F

```python
static F = np.zeros((3,3));
```


### variable X0

```python
static X0 = np.array([0,0,0]);
```


### variable periodicFaceIDs

```python
static periodicFaceIDs = np.array([0,1,2,3,4,5]);
```


### variable materialFile

```python
materialFile;
```


### variable crystalStructure

```python
crystalStructure;
```


-------------------------------

Updated on 2026-07-21 at 19:11:20 +0000