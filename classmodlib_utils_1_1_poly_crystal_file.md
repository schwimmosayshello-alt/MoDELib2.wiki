---

![Diagram](images/classmodlib_utils_1_1_poly_crystal_file__inherit__graph.jpg)
title: modlibUtils::PolyCrystalFile

---

# modlibUtils::PolyCrystalFile





Inherits from dict

## Public Functions

|                | Name           |
| -------------- | -------------- |
| def | **[__init__](classmodlib_utils_1_1_poly_crystal_file#function---init--)**(self self, [materialFile](classmodlib_utils_1_1_poly_crystal_file#variable-materialfile) materialFile) |
| def | **[compute](classmodlib_utils_1_1_poly_crystal_file#function-compute)**(self self) |
| def | **[write](classmodlib_utils_1_1_poly_crystal_file#function-write)**(self self, folderName folderName) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [string](triangle_8cpp#variable-string) | **[materialFile](classmodlib_utils_1_1_poly_crystal_file#variable-materialfile)**  |
| [string](triangle_8cpp#variable-string) | **[crystalStructure](classmodlib_utils_1_1_poly_crystal_file#variable-crystalstructure)**  |
| float | **[absoluteTemperature](classmodlib_utils_1_1_poly_crystal_file#variable-absolutetemperature)**  |
| [string](triangle_8cpp#variable-string) | **[dislocationMobilityType](classmodlib_utils_1_1_poly_crystal_file#variable-dislocationmobilitytype)**  |
| [string](triangle_8cpp#variable-string) | **[meshFile](classmodlib_utils_1_1_poly_crystal_file#variable-meshfile)**  |
| | **[grain1globalX1](classmodlib_utils_1_1_poly_crystal_file#variable-grain1globalx1)**  |
| | **[grain1globalX3](classmodlib_utils_1_1_poly_crystal_file#variable-grain1globalx3)**  |
| | **[A](classmodlib_utils_1_1_poly_crystal_file#variable-a)**  |
| | **[invA](classmodlib_utils_1_1_poly_crystal_file#variable-inva)**  |
| int | **[alignToSlipSystem0](classmodlib_utils_1_1_poly_crystal_file#variable-aligntoslipsystem0)**  |
| | **[boxEdges](classmodlib_utils_1_1_poly_crystal_file#variable-boxedges)**  |
| | **[boxEdgesLatticeDirections](classmodlib_utils_1_1_poly_crystal_file#variable-boxedgeslatticedirections)**  |
| | **[boxEdgesLatticeLengths](classmodlib_utils_1_1_poly_crystal_file#variable-boxedgeslatticelengths)**  |
| | **[boxScaling](classmodlib_utils_1_1_poly_crystal_file#variable-boxscaling)**  |
| | **[C2G](classmodlib_utils_1_1_poly_crystal_file#variable-c2g)**  |
| | **[F](classmodlib_utils_1_1_poly_crystal_file#variable-f)**  |
| | **[X0](classmodlib_utils_1_1_poly_crystal_file#variable-x0)**  |
| | **[periodicFaceIDs](classmodlib_utils_1_1_poly_crystal_file#variable-periodicfaceids)**  |
| | **[materialFile](classmodlib_utils_1_1_poly_crystal_file#variable-materialfile)**  |
| | **[crystalStructure](classmodlib_utils_1_1_poly_crystal_file#variable-crystalstructure)**  |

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

Updated on 2026-08-12 at 16:16:26 +0000
