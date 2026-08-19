---
title: modelibPy11

---

# modelibPy11



## Attributes

|                | Name           |
| -------------- | -------------- |
| | **[simulationDir](namespacemodelib_py11#variable-simulationdir)**  |
| | **[ddBase](namespacemodelib_py11#variable-ddbase)**  |
| | **[microstructureGenerator](namespacemodelib_py11#variable-microstructuregenerator)**  |
| | **[spec](namespacemodelib_py11#variable-spec)**  |
| | **[targetDensity](namespacemodelib_py11#variable-targetdensity)**  |
| | **[radiusDistributionMean](namespacemodelib_py11#variable-radiusdistributionmean)**  |
| | **[radiusDistributionStd](namespacemodelib_py11#variable-radiusdistributionstd)**  |
| | **[numberOfSides](namespacemodelib_py11#variable-numberofsides)**  |
| | **[allowedGrainIDs](namespacemodelib_py11#variable-allowedgrainids)**  |
| | **[allowedSlipSystemIDs](namespacemodelib_py11#variable-allowedslipsystemids)**  |
| | **[slipSystemIDs](namespacemodelib_py11#variable-slipsystemids)**  |
| | **[loopRadii](namespacemodelib_py11#variable-loopradii)**  |
| | **[loopCenters](namespacemodelib_py11#variable-loopcenters)**  |
| | **[loopSides](namespacemodelib_py11#variable-loopsides)**  |
| | **[exitFaceIDs](namespacemodelib_py11#variable-exitfaceids)**  |
| | **[dipoleCenters](namespacemodelib_py11#variable-dipolecenters)**  |
| | **[dipoleHeights](namespacemodelib_py11#variable-dipoleheights)**  |
| | **[nodesPerLine](namespacemodelib_py11#variable-nodesperline)**  |
| | **[glideSteps](namespacemodelib_py11#variable-glidesteps)**  |
| | **[areVacancyLoops](namespacemodelib_py11#variable-arevacancyloops)**  |
| | **[planeIDs](namespacemodelib_py11#variable-planeids)**  |
| | **[isVacancyLoop](namespacemodelib_py11#variable-isvacancyloop)**  |
| | **[sizeDistributionMean](namespacemodelib_py11#variable-sizedistributionmean)**  |
| | **[sizeDistributionStd](namespacemodelib_py11#variable-sizedistributionstd)**  |
| | **[areInverted](namespacemodelib_py11#variable-areinverted)**  |
| | **[sizes](namespacemodelib_py11#variable-sizes)**  |
| | **[basePoints](namespacemodelib_py11#variable-basepoints)**  |
| | **[diameterLognormalDistribution_M](namespacemodelib_py11#variable-diameterlognormaldistribution-m)**  |
| | **[diameterLognormalDistribution_S](namespacemodelib_py11#variable-diameterlognormaldistribution-s)**  |
| | **[diameterLognormalDistribution_A](namespacemodelib_py11#variable-diameterlognormaldistribution-a)**  |
| | **[transformationEigenDistortion](namespacemodelib_py11#variable-transformationeigendistortion)**  |
| | **[patternVector_SI](namespacemodelib_py11#variable-patternvector-si)**  |
| | **[allowOverlap](namespacemodelib_py11#variable-allowoverlap)**  |
| | **[allowOutside](namespacemodelib_py11#variable-allowoutside)**  |
| | **[velocityReductionFactor](namespacemodelib_py11#variable-velocityreductionfactor)**  |
| | **[phaseID](namespacemodelib_py11#variable-phaseid)**  |
| | **[radii_SI](namespacemodelib_py11#variable-radii-si)**  |
| | **[centers](namespacemodelib_py11#variable-centers)**  |
| | **[eigenDistortions](namespacemodelib_py11#variable-eigendistortions)**  |
| | **[velocityReductionFactors](namespacemodelib_py11#variable-velocityreductionfactors)**  |
| | **[phaseIDs](namespacemodelib_py11#variable-phaseids)**  |
| | **[mshFile](namespacemodelib_py11#variable-mshfile)**  |
| | **[X0](namespacemodelib_py11#variable-x0)**  |
| | **[F](namespacemodelib_py11#variable-f)**  |
| | **[eigenDistortion](namespacemodelib_py11#variable-eigendistortion)**  |
| | **[defectiveCrystal](namespacemodelib_py11#variable-defectivecrystal)**  |
| | **[points](namespacemodelib_py11#variable-points)**  |
| | **[disp](namespacemodelib_py11#variable-disp)**  |
| | **[DN](namespacemodelib_py11#variable-dn)**  |
| int | **[meshSize](namespacemodelib_py11#variable-meshsize)**  |
| | **[loop](namespacemodelib_py11#variable-loop)**  |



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

Updated on 2026-08-19 at 15:33:35 +0000