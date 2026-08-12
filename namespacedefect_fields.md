---
title: defectFields

---

# defectFields



## Attributes

|                | Name           |
| -------------- | -------------- |
| | **[simulationDir](namespacedefect_fields#variable-simulationdir)**  |
| | **[ddBase](namespacedefect_fields#variable-ddbase)**  |
| | **[microstructureGenerator](namespacedefect_fields#variable-microstructuregenerator)**  |
| | **[spec](namespacedefect_fields#variable-spec)**  |
| | **[slipSystemIDs](namespacedefect_fields#variable-slipsystemids)**  |
| | **[loopRadii](namespacedefect_fields#variable-loopradii)**  |
| | **[loopCenters](namespacedefect_fields#variable-loopcenters)**  |
| | **[loopSides](namespacedefect_fields#variable-loopsides)**  |
| | **[defectiveCrystal](namespacedefect_fields#variable-defectivecrystal)**  |
| | **[xMax](namespacedefect_fields#variable-xmax)**  |
| | **[xMin](namespacedefect_fields#variable-xmin)**  |
| int | **[n](namespacedefect_fields#variable-n)**  |
| | **[x](namespacedefect_fields#variable-x)**  |
| | **[y](namespacedefect_fields#variable-y)**  |
| float | **[z](namespacedefect_fields#variable-z)**  |
| | **[points](namespacedefect_fields#variable-points)**  |
| | **[pnt](namespacedefect_fields#variable-pnt)**  |
| | **[u](namespacedefect_fields#variable-u)**  |
| | **[s](namespacedefect_fields#variable-s)**  |
| | **[u1](namespacedefect_fields#variable-u1)**  |
| | **[s11](namespacedefect_fields#variable-s11)**  |
| int | **[k](namespacedefect_fields#variable-k)**  |
| | **[fig](namespacedefect_fields#variable-fig)**  |
| | **[origin](namespacedefect_fields#variable-origin)**  |
| | **[cmap](namespacedefect_fields#variable-cmap)**  |



## Attributes Documentation

### variable simulationDir

```python
simulationDir = os.path.abspath("../tutorials/uniformLoadController");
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
spec = pyMoDELib.ShearLoopIndividualSpecification();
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


### variable defectiveCrystal

```python
defectiveCrystal = pyMoDELib.DefectiveCrystal(ddBase);
```


### variable xMax

```python
xMax = ddBase.mesh.xMax();;
```


### variable xMin

```python
xMin = ddBase.mesh.xMin();;
```


### variable n

```python
int n = 20;
```


### variable x

```python
x = np.linspace(xMin[0], xMax[0], num=n);
```


### variable y

```python
y = np.linspace(xMin[1], xMax[1], num=n);
```


### variable z

```python
float z = 0.5*(xMin[2]+xMax[2]);
```


### variable points

```python
points =  np.zeros((0, 3));
```


### variable pnt

```python
pnt = np.array([x[i],y[j],z]);
```


### variable u

```python
u = defectiveCrystal.displacement(points);
```


### variable s

```python
s = defectiveCrystal.stress(points);
```


### variable u1

```python
u1 = np.empty([n, n]);
```


### variable s11

```python
s11 = np.empty([n, n]);
```


### variable k

```python
int k = 0;
```


### variable fig

```python
fig = plt.figure();
```


### variable origin

```python
origin;
```


### variable cmap

```python
cmap;
```





-------------------------------

Updated on 2026-08-12 at 15:50:56 +0000