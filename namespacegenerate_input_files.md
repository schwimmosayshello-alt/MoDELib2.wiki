---
title: generateInputFiles

---

# generateInputFiles



## Attributes

|                | Name           |
| -------------- | -------------- |
| list | **[folders](namespacegenerate_input_files#variable-folders)**  |
| [string](triangle_8cpp#variable-string) | **[DDfile](namespacegenerate_input_files#variable-ddfile)**  |
| [string](triangle_8cpp#variable-string) | **[DDfileTemplate](namespacegenerate_input_files#variable-ddfiletemplate)**  |
| [string](triangle_8cpp#variable-string) | **[materialFile](namespacegenerate_input_files#variable-materialfile)**  |
| [string](triangle_8cpp#variable-string) | **[materialFileTemplate](namespacegenerate_input_files#variable-materialfiletemplate)**  |
| | **[b_SI](namespacegenerate_input_files#variable-b-si)**  |
| | **[h_SI](namespacegenerate_input_files#variable-h-si)**  |
| [string](triangle_8cpp#variable-string) | **[elasticDeformatinoFile](namespacegenerate_input_files#variable-elasticdeformatinofile)**  |
| [string](triangle_8cpp#variable-string) | **[elasticDeformatinoFileTemplate](namespacegenerate_input_files#variable-elasticdeformatinofiletemplate)**  |
| [string](triangle_8cpp#variable-string) | **[meshFile](namespacegenerate_input_files#variable-meshfile)**  |
| [string](triangle_8cpp#variable-string) | **[meshFileTemplate](namespacegenerate_input_files#variable-meshfiletemplate)**  |
| | **[pf](namespacegenerate_input_files#variable-pf)**  |
| | **[absoluteTemperature](namespacegenerate_input_files#variable-absolutetemperature)**  |
| | **[alignToSlipSystem0](namespacegenerate_input_files#variable-aligntoslipsystem0)**  |
| | **[boxScaling](namespacegenerate_input_files#variable-boxscaling)**  |
| | **[X0](namespacegenerate_input_files#variable-x0)**  |
| | **[periodicFaceIDs](namespacegenerate_input_files#variable-periodicfaceids)**  |
| [string](triangle_8cpp#variable-string) | **[microstructureFile1](namespacegenerate_input_files#variable-microstructurefile1)**  |
| [string](triangle_8cpp#variable-string) | **[microstructureFileTemplate](namespacegenerate_input_files#variable-microstructurefiletemplate)**  |
| [string](triangle_8cpp#variable-string) | **[DCfile](namespacegenerate_input_files#variable-dcfile)**  |
| [string](triangle_8cpp#variable-string) | **[DCfileTemplate](namespacegenerate_input_files#variable-dcfiletemplate)**  |
| [string](triangle_8cpp#variable-string) | **[clusterDynamicsFile](namespacegenerate_input_files#variable-clusterdynamicsfile)**  |
| [string](triangle_8cpp#variable-string) | **[clusterDynamicsFileTemplate](namespacegenerate_input_files#variable-clusterdynamicsfiletemplate)**  |
| list | **[microstructureFiles](namespacegenerate_input_files#variable-microstructurefiles)**  |
| int | **[microstructureFileID](namespacegenerate_input_files#variable-microstructurefileid)**  |
| [string](triangle_8cpp#variable-string) | **[microstructureName](namespacegenerate_input_files#variable-microstructurename)**  |
| [string](triangle_8cpp#variable-string) | **[microstructureFileLocal](namespacegenerate_input_files#variable-microstructurefilelocal)**  |
| int | **[gridSize](namespacegenerate_input_files#variable-gridsize)**  |
| int | **[gridSpacing](namespacegenerate_input_files#variable-gridspacing)**  |
| int | **[boxSize](namespacegenerate_input_files#variable-boxsize)**  |
| [string](triangle_8cpp#variable-string) | **[noiseFile](namespacegenerate_input_files#variable-noisefile)**  |
| [string](triangle_8cpp#variable-string) | **[noiseFileTemplate](namespacegenerate_input_files#variable-noisefiletemplate)**  |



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
b_SI = getValueInFile('input'+materialFile,'b_SI');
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
string microstructureFileLocal = 'inputmicrostructureFile'+str(microstructureFileID)+'.txt';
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

Updated on 2026-08-12 at 15:59:18 +0000