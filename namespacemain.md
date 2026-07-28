---
title: main

---

# main



## Functions

|                | Name           |
| -------------- | -------------- |
| None | **[processInitialConfigurations](Namespaces/namespacemain.md#function-processinitialconfigurations)**() |
| def | **[constructDotGrid](Namespaces/namespacemain.md#function-constructdotgrid)**(NX NX, NY NY, unitVec1 unitVec1, unitVec2 unitVec2) |
| def | **[initUnitVectors](Namespaces/namespacemain.md#function-initunitvectors)**(str originalCorrVTK) |
| def | **[plotComparisonHistogram](Namespaces/namespacemain.md#function-plotcomparisonhistogram)**(list realizationNumbers) |
| np.ndarray | **[circularShift](Namespaces/namespacemain.md#function-circularshift)**(np.ndarray corrArray, np.ndarray gridSize) |
| int | **[main](Namespaces/namespacemain.md#function-main)**() |
| def | **[readVTKnoise](Namespaces/namespacemain.md#function-readvtknoise)**(str fname) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| dictionary | **[file_templates](Namespaces/namespacemain.md#variable-file-templates)**  |
| dictionary | **[AnalyticalSolidSolution_parameters](Namespaces/namespacemain.md#variable-analyticalsolidsolution-parameters)**  |
| dictionary | **[Material_parameters](Namespaces/namespacemain.md#variable-material-parameters)**  |
| dictionary | **[Polycrystal_parameters](Namespaces/namespacemain.md#variable-polycrystal-parameters)**  |
| dictionary | **[MDSolidSolution_parameters](Namespaces/namespacemain.md#variable-mdsolidsolution-parameters)**  |
| dictionary | **[MDStackingFault_parameters](Namespaces/namespacemain.md#variable-mdstackingfault-parameters)**  |


## Functions Documentation

### function processInitialConfigurations

```python
None processInitialConfigurations()
```


### function constructDotGrid

```python
def constructDotGrid(
    NX NX,
    NY NY,
    unitVec1 unitVec1,
    unitVec2 unitVec2
)
```


### function initUnitVectors

```python
def initUnitVectors(
    str originalCorrVTK
)
```


### function plotComparisonHistogram

```python
def plotComparisonHistogram(
    list realizationNumbers
)
```


### function circularShift

```python
np.ndarray circularShift(
    np.ndarray corrArray,
    np.ndarray gridSize
)
```


### function main

```python
int main()
```


### function readVTKnoise

```python
def readVTKnoise(
    str fname
)
```



## Attributes Documentation

### variable file_templates

```python
dictionary file_templates =  {
    "dd_file": Path("../../Library/DislocationDynamics/DD.txt"),
    "noise_file": Path("../../Library/GlidePlaneNoise/AnalyticalSolidSolutionNoise.txt"),
    "material_file": Path("../../Library/Materials/AlMg5.txt"),
    "elastic_deformation_file": Path(
        "../../Library/ElasticDeformation/ElasticDeformation.txt"
    ),
    "mesh": Path("../../Library/Meshes/unitCube24.msh"),
    "microstructure": Path(
        "../../Library/Microstructures/periodicDipoleIndividual.txt"
    ),
};
```


### variable AnalyticalSolidSolution_parameters

```python
dictionary AnalyticalSolidSolution_parameters =  {
    "variables": {
        # Scalar parameters (use setInputVariable)
        "type": "AnalyticalSolidSolutionNoise",
        "tag": 1,
        "seed": 2,
        "outputNoise": 1,
        "a_cai_SI": 1,
    },
    "vectors": {
        # Vector parameters with comments (use setInputVector)
        "gridSize": {
            "value": np.array([100, 100, 1]),
            "comment": "number of grid points in each direction",
        },
        "gridSpacing_SI": {
            "value": np.array([1.0e-10, 1.0e-10, 1e-10]),
            "comment": "grid spacing in each direction",
        },
    },
    "copy_to": "inputFiles/AnalyticalSolidSolutionNoise.txt",
};
```


### variable Material_parameters

```python
dictionary Material_parameters =  {
    "variables": {
        "enabledSlipSystems": "Shockley",
        #'glidePlaneNoise': ['MDSolidSolution.txt', 'MDStackingFault.txt'],
        "glidePlaneNoise": "AnalyticalSolidSolutionNoise.txt",
        "atomsPerUnitCell": "1",
        "dislocationMobilityType": "default",
    },
    "copy_to": "inputFiles/AlMg5.txt",
};
```


### variable Polycrystal_parameters

```python
dictionary Polycrystal_parameters =  {
    "parameters": {
        "absoluteTemperature": 1,
        "grain1globalX1": np.array([0, 1, 1]),
        "grain1globalX3": np.array([-1, 1, -1]),
        "boxEdges": np.array([[0, 1, 1], [-2, -1, 1], [-1, 1, -1]]),
        "boxScaling": np.array([200, 200, 200]),
        #'X0': np.array([0.5, 0.5, 0.5]),
        "X0": np.array([0.0, 0.0, 0.0]),
        "periodicFaceIDs": np.array([0, 1, 2, 3, 4, 5]),
        "gridSpacing_SI": np.array([1.0e-10, 1.0e-10]),
    }
};
```


### variable MDSolidSolution_parameters

```python
dictionary MDSolidSolution_parameters =  {
    "variables": {
        # Scalar parameters (use setInputVariable)
        "type": "MDSolidSolutionNoise",
        "tag": 1,
        "seed": 2,
        "outputNoise": 1,
        "a_cai_SI": 1e-16,
        # File paths (convert to absolute paths)
        "correlationFile_xz": Path(
            "../../Library/GlidePlaneNoise/MoDELCompatible_FeCr8_xz.vtk"
        ).resolve(),
        "correlationFile_yz": Path(
            "../../Library/GlidePlaneNoise/MoDELCompatible_FeCr8_yz.vtk"
        ).resolve(),
    },
    "vectors": {
        # Vector parameters with comments (use setInputVector)
        "gridSize": {
            "value": np.array([100, 100, 1]),
            "comment": "number of grid points in each direction",
        },
        "gridSpacing_SI": {
            "value": np.array([1.0e-10, 1.0e-10, 1e-10]),
            "comment": "grid spacing in each direction",
        },
    },
    "copy_to": "inputFiles/MDSolidSolution.txt",
};
```


### variable MDStackingFault_parameters

```python
dictionary MDStackingFault_parameters =  {
    "variables": {
        # Scalar parameters (use setInputVariable)
        "type": "MDStackingFaultNoise",
        "tag": 1,
        "seed": 2,
        "outputNoise": 1,
        "noiseFile": "AlMg5_ISF.vtk",
        # File paths (convert to absolute paths)
        "correlationFile": Path(
            "../../Library/GlidePlaneNoise/AlMg5_Cx_R100_ISF.vtk"
        ).resolve(),
    },
    "vectors": {
        # Vector parameters with comments (use setInputVector)
        "gridSize": {
            "value": np.array([60, 60, 1]),
            "comment": "number of grid points in each direction",
        },
        "gridSpacing_SI": {
            "value": np.array([1.0e-10, 1.0e-10, 1e-10]),
            "comment": "grid spacing in each direction",
        },
    },
    "copy_to": "inputFiles/MDStackingFault.txt",
};
```





-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000