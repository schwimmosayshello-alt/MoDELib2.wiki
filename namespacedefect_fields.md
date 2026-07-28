---
title: defectFields

---

# defectFields



## Attributes

|                | Name           |
| -------------- | -------------- |
| | **[simulationDir](Namespaces/namespacedefect_fields.md#variable-simulationdir)**  |
| | **[ddBase](Namespaces/namespacedefect_fields.md#variable-ddbase)**  |
| | **[microstructureGenerator](Namespaces/namespacedefect_fields.md#variable-microstructuregenerator)**  |
| | **[spec](Namespaces/namespacedefect_fields.md#variable-spec)**  |
| | **[slipSystemIDs](Namespaces/namespacedefect_fields.md#variable-slipsystemids)**  |
| | **[loopRadii](Namespaces/namespacedefect_fields.md#variable-loopradii)**  |
| | **[loopCenters](Namespaces/namespacedefect_fields.md#variable-loopcenters)**  |
| | **[loopSides](Namespaces/namespacedefect_fields.md#variable-loopsides)**  |
| | **[defectiveCrystal](Namespaces/namespacedefect_fields.md#variable-defectivecrystal)**  |
| | **[xMax](Namespaces/namespacedefect_fields.md#variable-xmax)**  |
| | **[xMin](Namespaces/namespacedefect_fields.md#variable-xmin)**  |
| int | **[n](Namespaces/namespacedefect_fields.md#variable-n)**  |
| | **[x](Namespaces/namespacedefect_fields.md#variable-x)**  |
| | **[y](Namespaces/namespacedefect_fields.md#variable-y)**  |
| float | **[z](Namespaces/namespacedefect_fields.md#variable-z)**  |
| | **[points](Namespaces/namespacedefect_fields.md#variable-points)**  |
| | **[pnt](Namespaces/namespacedefect_fields.md#variable-pnt)**  |
| | **[u](Namespaces/namespacedefect_fields.md#variable-u)**  |
| | **[s](Namespaces/namespacedefect_fields.md#variable-s)**  |
| | **[u1](Namespaces/namespacedefect_fields.md#variable-u1)**  |
| | **[s11](Namespaces/namespacedefect_fields.md#variable-s11)**  |
| int | **[k](Namespaces/namespacedefect_fields.md#variable-k)**  |
| | **[fig](Namespaces/namespacedefect_fields.md#variable-fig)**  |
| | **[origin](Namespaces/namespacedefect_fields.md#variable-origin)**  |
| | **[cmap](Namespaces/namespacedefect_fields.md#variable-cmap)**  |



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

Updated on 2026-07-28 at 15:02:38 +0000