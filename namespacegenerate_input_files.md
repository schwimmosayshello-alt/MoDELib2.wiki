---
title: generateInputFiles

---

# generateInputFiles



## Attributes

|                | Name           |
| -------------- | -------------- |
| list | **[folders](Namespaces/namespacegenerate_input_files.md#variable-folders)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[DDfile](Namespaces/namespacegenerate_input_files.md#variable-ddfile)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[DDfileTemplate](Namespaces/namespacegenerate_input_files.md#variable-ddfiletemplate)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[materialFile](Namespaces/namespacegenerate_input_files.md#variable-materialfile)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[materialFileTemplate](Namespaces/namespacegenerate_input_files.md#variable-materialfiletemplate)**  |
| | **[b_SI](Namespaces/namespacegenerate_input_files.md#variable-b-si)**  |
| | **[h_SI](Namespaces/namespacegenerate_input_files.md#variable-h-si)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[elasticDeformatinoFile](Namespaces/namespacegenerate_input_files.md#variable-elasticdeformatinofile)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[elasticDeformatinoFileTemplate](Namespaces/namespacegenerate_input_files.md#variable-elasticdeformatinofiletemplate)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[meshFile](Namespaces/namespacegenerate_input_files.md#variable-meshfile)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[meshFileTemplate](Namespaces/namespacegenerate_input_files.md#variable-meshfiletemplate)**  |
| | **[pf](Namespaces/namespacegenerate_input_files.md#variable-pf)**  |
| | **[absoluteTemperature](Namespaces/namespacegenerate_input_files.md#variable-absolutetemperature)**  |
| | **[alignToSlipSystem0](Namespaces/namespacegenerate_input_files.md#variable-aligntoslipsystem0)**  |
| | **[boxScaling](Namespaces/namespacegenerate_input_files.md#variable-boxscaling)**  |
| | **[X0](Namespaces/namespacegenerate_input_files.md#variable-x0)**  |
| | **[periodicFaceIDs](Namespaces/namespacegenerate_input_files.md#variable-periodicfaceids)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[microstructureFile1](Namespaces/namespacegenerate_input_files.md#variable-microstructurefile1)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[microstructureFileTemplate](Namespaces/namespacegenerate_input_files.md#variable-microstructurefiletemplate)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[DCfile](Namespaces/namespacegenerate_input_files.md#variable-dcfile)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[DCfileTemplate](Namespaces/namespacegenerate_input_files.md#variable-dcfiletemplate)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[clusterDynamicsFile](Namespaces/namespacegenerate_input_files.md#variable-clusterdynamicsfile)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[clusterDynamicsFileTemplate](Namespaces/namespacegenerate_input_files.md#variable-clusterdynamicsfiletemplate)**  |
| list | **[microstructureFiles](Namespaces/namespacegenerate_input_files.md#variable-microstructurefiles)**  |
| int | **[microstructureFileID](Namespaces/namespacegenerate_input_files.md#variable-microstructurefileid)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[microstructureName](Namespaces/namespacegenerate_input_files.md#variable-microstructurename)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[microstructureFileLocal](Namespaces/namespacegenerate_input_files.md#variable-microstructurefilelocal)**  |
| int | **[gridSize](Namespaces/namespacegenerate_input_files.md#variable-gridsize)**  |
| int | **[gridSpacing](Namespaces/namespacegenerate_input_files.md#variable-gridspacing)**  |
| int | **[boxSize](Namespaces/namespacegenerate_input_files.md#variable-boxsize)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[noiseFile](Namespaces/namespacegenerate_input_files.md#variable-noisefile)**  |
| [string](Files/triangle_8cpp.md#variable-string) | **[noiseFileTemplate](Namespaces/namespacegenerate_input_files.md#variable-noisefiletemplate)**  |



## Attributes Documentation

### variable folders

```python
list folders = ['evl','F','inputFiles'];
```


### variable DDfile

```python
string DDfile = 'DD.txt';
```


### variable DDfileTemplate

```python
string DDfileTemplate = '../../Library/DislocationDynamics/'+DDfile;
```


### variable materialFile

```python
string materialFile = 'W.txt';;
```


### variable materialFileTemplate

```python
string materialFileTemplate = '../../Library/Materials/'+materialFile;;
```


### variable b_SI

```python
b_SI = getValueInFile('inputFiles/'+materialFile,'b_SI');
```


### variable h_SI

```python
h_SI = b_SI/np.sqrt(2.0/3.0);
```


### variable elasticDeformatinoFile

```python
string elasticDeformatinoFile = 'ElasticDeformation.txt';;
```


### variable elasticDeformatinoFileTemplate

```python
string elasticDeformatinoFileTemplate = '../../Library/ElasticDeformation/'+elasticDeformatinoFile;;
```


### variable meshFile

```python
string meshFile = 'unitCube24.msh';;
```


### variable meshFileTemplate

```python
string meshFileTemplate = '../../Library/Meshes/'+meshFile;;
```


### variable pf

```python
pf = PolyCrystalFile(materialFile);;
```


### variable absoluteTemperature

```python
absoluteTemperature;
```


### variable alignToSlipSystem0

```python
alignToSlipSystem0;
```


### variable boxScaling

```python
boxScaling;
```


### variable X0

```python
X0;
```


### variable periodicFaceIDs

```python
periodicFaceIDs;
```


### variable microstructureFile1

```python
string microstructureFile1 = 'periodicDipoleIndividual.txt';;
```


### variable microstructureFileTemplate

```python
string microstructureFileTemplate = '../../Library/Microstructures/'+microstructureFile1;;
```


### variable DCfile

```python
string DCfile = 'DefectiveCrystal.txt';
```


### variable DCfileTemplate

```python
string DCfileTemplate = '../../Library/DefectiveCrystal/'+DCfile;
```


### variable clusterDynamicsFile

```python
string clusterDynamicsFile = 'ClusterDynamics.txt';;
```


### variable clusterDynamicsFileTemplate

```python
string clusterDynamicsFileTemplate = '../../Library/ClusterDynamics/'+clusterDynamicsFile;;
```


### variable microstructureFiles

```python
list microstructureFiles =  [];
```


### variable microstructureFileID

```python
int microstructureFileID = 1;;
```


### variable microstructureName

```python
string microstructureName = 'frankLoopsDensity.txt';;
```


### variable microstructureFileLocal

```python
string microstructureFileLocal = 'inputFiles/microstructureFile'+str(microstructureFileID)+'.txt';
```


### variable gridSize

```python
int gridSize = 1024;;
```


### variable gridSpacing

```python
int gridSpacing = 1e-10;;
```


### variable boxSize

```python
int boxSize = gridSize*gridSpacing;;
```


### variable noiseFile

```python
string noiseFile = 'AnalyticalSolidSolutionNoise.txt';
```


### variable noiseFileTemplate

```python
string noiseFileTemplate = '../../Library/GlidePlaneNoise/'+noiseFile;;
```





-------------------------------

Updated on 2026-07-28 at 15:02:38 +0000