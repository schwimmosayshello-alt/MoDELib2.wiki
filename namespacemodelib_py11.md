---
title: modelibPy11

---

# modelibPy11



## Attributes

|                | Name           |
| -------------- | -------------- |
| | **[simulationDir](Namespaces/namespacemodelib_py11.md#variable-simulationdir)**  |
| | **[ddBase](Namespaces/namespacemodelib_py11.md#variable-ddbase)**  |
| | **[microstructureGenerator](Namespaces/namespacemodelib_py11.md#variable-microstructuregenerator)**  |
| | **[spec](Namespaces/namespacemodelib_py11.md#variable-spec)**  |
| | **[targetDensity](Namespaces/namespacemodelib_py11.md#variable-targetdensity)**  |
| | **[radiusDistributionMean](Namespaces/namespacemodelib_py11.md#variable-radiusdistributionmean)**  |
| | **[radiusDistributionStd](Namespaces/namespacemodelib_py11.md#variable-radiusdistributionstd)**  |
| | **[numberOfSides](Namespaces/namespacemodelib_py11.md#variable-numberofsides)**  |
| | **[allowedGrainIDs](Namespaces/namespacemodelib_py11.md#variable-allowedgrainids)**  |
| | **[allowedSlipSystemIDs](Namespaces/namespacemodelib_py11.md#variable-allowedslipsystemids)**  |
| | **[slipSystemIDs](Namespaces/namespacemodelib_py11.md#variable-slipsystemids)**  |
| | **[loopRadii](Namespaces/namespacemodelib_py11.md#variable-loopradii)**  |
| | **[loopCenters](Namespaces/namespacemodelib_py11.md#variable-loopcenters)**  |
| | **[loopSides](Namespaces/namespacemodelib_py11.md#variable-loopsides)**  |
| | **[exitFaceIDs](Namespaces/namespacemodelib_py11.md#variable-exitfaceids)**  |
| | **[dipoleCenters](Namespaces/namespacemodelib_py11.md#variable-dipolecenters)**  |
| | **[dipoleHeights](Namespaces/namespacemodelib_py11.md#variable-dipoleheights)**  |
| | **[nodesPerLine](Namespaces/namespacemodelib_py11.md#variable-nodesperline)**  |
| | **[glideSteps](Namespaces/namespacemodelib_py11.md#variable-glidesteps)**  |
| | **[areVacancyLoops](Namespaces/namespacemodelib_py11.md#variable-arevacancyloops)**  |
| | **[planeIDs](Namespaces/namespacemodelib_py11.md#variable-planeids)**  |
| | **[isVacancyLoop](Namespaces/namespacemodelib_py11.md#variable-isvacancyloop)**  |
| | **[sizeDistributionMean](Namespaces/namespacemodelib_py11.md#variable-sizedistributionmean)**  |
| | **[sizeDistributionStd](Namespaces/namespacemodelib_py11.md#variable-sizedistributionstd)**  |
| | **[areInverted](Namespaces/namespacemodelib_py11.md#variable-areinverted)**  |
| | **[sizes](Namespaces/namespacemodelib_py11.md#variable-sizes)**  |
| | **[basePoints](Namespaces/namespacemodelib_py11.md#variable-basepoints)**  |
| | **[diameterLognormalDistribution_M](Namespaces/namespacemodelib_py11.md#variable-diameterlognormaldistribution-m)**  |
| | **[diameterLognormalDistribution_S](Namespaces/namespacemodelib_py11.md#variable-diameterlognormaldistribution-s)**  |
| | **[diameterLognormalDistribution_A](Namespaces/namespacemodelib_py11.md#variable-diameterlognormaldistribution-a)**  |
| | **[transformationEigenDistortion](Namespaces/namespacemodelib_py11.md#variable-transformationeigendistortion)**  |
| | **[patternVector_SI](Namespaces/namespacemodelib_py11.md#variable-patternvector-si)**  |
| | **[allowOverlap](Namespaces/namespacemodelib_py11.md#variable-allowoverlap)**  |
| | **[allowOutside](Namespaces/namespacemodelib_py11.md#variable-allowoutside)**  |
| | **[velocityReductionFactor](Namespaces/namespacemodelib_py11.md#variable-velocityreductionfactor)**  |
| | **[phaseID](Namespaces/namespacemodelib_py11.md#variable-phaseid)**  |
| | **[radii_SI](Namespaces/namespacemodelib_py11.md#variable-radii-si)**  |
| | **[centers](Namespaces/namespacemodelib_py11.md#variable-centers)**  |
| | **[eigenDistortions](Namespaces/namespacemodelib_py11.md#variable-eigendistortions)**  |
| | **[velocityReductionFactors](Namespaces/namespacemodelib_py11.md#variable-velocityreductionfactors)**  |
| | **[phaseIDs](Namespaces/namespacemodelib_py11.md#variable-phaseids)**  |
| | **[mshFile](Namespaces/namespacemodelib_py11.md#variable-mshfile)**  |
| | **[X0](Namespaces/namespacemodelib_py11.md#variable-x0)**  |
| | **[F](Namespaces/namespacemodelib_py11.md#variable-f)**  |
| | **[eigenDistortion](Namespaces/namespacemodelib_py11.md#variable-eigendistortion)**  |
| | **[defectiveCrystal](Namespaces/namespacemodelib_py11.md#variable-defectivecrystal)**  |
| | **[points](Namespaces/namespacemodelib_py11.md#variable-points)**  |
| | **[disp](Namespaces/namespacemodelib_py11.md#variable-disp)**  |
| | **[DN](Namespaces/namespacemodelib_py11.md#variable-dn)**  |
| int | **[meshSize](Namespaces/namespacemodelib_py11.md#variable-meshsize)**  |
| | **[loop](Namespaces/namespacemodelib_py11.md#variable-loop)**  |



## Attributes Documentation

### variable simulationDir

```python
simulationDir = os.path.abspath("../tutorials/crossSlip");
```


### variable ddBase

```python
ddBase = pyMoDELib.DislocationDynamicsBase(simulationDir);
```


### variable microstructureGenerator

```python
microstructureGenerator = pyMoDELib.MicrostructureGenerator(ddBase);
```


### variable spec

```python
spec = pyMoDELib.ShearLoopDensitySpecification();
```


### variable targetDensity

```python
targetDensity;
```


### variable radiusDistributionMean

```python
radiusDistributionMean;
```


### variable radiusDistributionStd

```python
radiusDistributionStd;
```


### variable numberOfSides

```python
numberOfSides;
```


### variable allowedGrainIDs

```python
allowedGrainIDs;
```


### variable allowedSlipSystemIDs

```python
allowedSlipSystemIDs = np.array([-1]);;
```


### variable slipSystemIDs

```python
slipSystemIDs;
```


### variable loopRadii

```python
loopRadii;
```


### variable loopCenters

```python
loopCenters;
```


### variable loopSides

```python
loopSides;
```


### variable exitFaceIDs

```python
exitFaceIDs;
```


### variable dipoleCenters

```python
dipoleCenters;
```


### variable dipoleHeights

```python
dipoleHeights;
```


### variable nodesPerLine

```python
nodesPerLine;
```


### variable glideSteps

```python
glideSteps;
```


### variable areVacancyLoops

```python
areVacancyLoops;
```


### variable planeIDs

```python
planeIDs;
```


### variable isVacancyLoop

```python
isVacancyLoop;
```


### variable sizeDistributionMean

```python
sizeDistributionMean;
```


### variable sizeDistributionStd

```python
sizeDistributionStd;
```


### variable areInverted

```python
areInverted;
```


### variable sizes

```python
sizes;
```


### variable basePoints

```python
basePoints;
```


### variable diameterLognormalDistribution_M

```python
diameterLognormalDistribution_M;
```


### variable diameterLognormalDistribution_S

```python
diameterLognormalDistribution_S;
```


### variable diameterLognormalDistribution_A

```python
diameterLognormalDistribution_A;
```


### variable transformationEigenDistortion

```python
transformationEigenDistortion;
```


### variable patternVector_SI

```python
patternVector_SI;
```


### variable allowOverlap

```python
allowOverlap;
```


### variable allowOutside

```python
allowOutside;
```


### variable velocityReductionFactor

```python
velocityReductionFactor;
```


### variable phaseID

```python
phaseID;
```


### variable radii_SI

```python
radii_SI;
```


### variable centers

```python
centers;
```


### variable eigenDistortions

```python
eigenDistortions;
```


### variable velocityReductionFactors

```python
velocityReductionFactors;
```


### variable phaseIDs

```python
phaseIDs;
```


### variable mshFile

```python
mshFile;
```


### variable X0

```python
X0;
```


### variable F

```python
F;
```


### variable eigenDistortion

```python
eigenDistortion;
```


### variable defectiveCrystal

```python
defectiveCrystal = pyMoDELib.DefectiveCrystal(ddBase);
```


### variable points

```python
points = np.array([[0.0,0.0,0.0],[1.0,0.0,0.0],[2.0,0.0,0.0]]);
```


### variable disp

```python
disp = defectiveCrystal.displacement(points);
```


### variable DN

```python
DN = defectiveCrystal.dislocationNetwork();
```


### variable meshSize

```python
int meshSize = 100;
```


### variable loop

```python
loop = DN.loops().getRef(loopID);
```





-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000