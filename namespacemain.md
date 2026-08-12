---
title: main

---

# main



## Functions

|                | Name           |
| -------------- | -------------- |
| None | **[processInitialConfigurations](namespacemain#function-processinitialconfigurations)**() |
| def | **[constructDotGrid](namespacemain#function-constructdotgrid)**(NX NX, NY NY, unitVec1 unitVec1, unitVec2 unitVec2) |
| def | **[initUnitVectors](namespacemain#function-initunitvectors)**(str originalCorrVTK) |
| def | **[plotComparisonHistogram](namespacemain#function-plotcomparisonhistogram)**(list realizationNumbers) |
| np.ndarray | **[circularShift](namespacemain#function-circularshift)**(np.ndarray corrArray, np.ndarray gridSize) |
| int | **[main](namespacemain#function-main)**() |
| def | **[readVTKnoise](namespacemain#function-readvtknoise)**(str fname) |

## Attributes

|                | Name           |
| -------------- | -------------- |
| dictionary | **[file_templates](namespacemain#variable-file-templates)**  |
| dictionary | **[AnalyticalSolidSolution_parameters](namespacemain#variable-analyticalsolidsolution-parameters)**  |
| dictionary | **[Material_parameters](namespacemain#variable-material-parameters)**  |
| dictionary | **[Polycrystal_parameters](namespacemain#variable-polycrystal-parameters)**  |
| dictionary | **[MDSolidSolution_parameters](namespacemain#variable-mdsolidsolution-parameters)**  |
| dictionary | **[MDStackingFault_parameters](namespacemain#variable-mdstackingfault-parameters)**  |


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
    "copy_to": "inputAnalyticalSolidSolutionNoise.txt",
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
    "copy_to": "inputAlMg5.txt",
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
    "copy_to": "inputMDSolidSolution.txt",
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
    "copy_to": "inputMDStackingFault.txt",
};
```





-------------------------------

Updated on 2026-08-12 at 15:55:21 +0000