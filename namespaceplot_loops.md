---
title: plotLoops

---

# plotLoops



## Attributes

|                | Name           |
| -------------- | -------------- |
| | **[fig](Namespaces/namespaceplot_loops.md#variable-fig)**  |
| | **[axs](Namespaces/namespaceplot_loops.md#variable-axs)**  |
| | **[simulationDir](Namespaces/namespaceplot_loops.md#variable-simulationdir)**  |
| | **[materialFile](Namespaces/namespaceplot_loops.md#variable-materialfile)**  |
| | **[F](Namespaces/namespaceplot_loops.md#variable-f)**  |
| | **[Flabels](Namespaces/namespaceplot_loops.md#variable-flabels)**  |
| | **[ddBase](Namespaces/namespaceplot_loops.md#variable-ddbase)**  |
| | **[b_SI](Namespaces/namespaceplot_loops.md#variable-b-si)**  |
| | **[cs_SI](Namespaces/namespaceplot_loops.md#variable-cs-si)**  |
| | **[configIO](Namespaces/namespaceplot_loops.md#variable-configio)**  |
| | **[defectiveCrystal](Namespaces/namespaceplot_loops.md#variable-defectivecrystal)**  |
| | **[dislocationNetwork](Namespaces/namespaceplot_loops.md#variable-dislocationnetwork)**  |
| | **[runIDs](Namespaces/namespaceplot_loops.md#variable-runids)**  |
| | **[times](Namespaces/namespaceplot_loops.md#variable-times)**  |
| list | **[loopRaii](Namespaces/namespaceplot_loops.md#variable-loopraii)**  |
| list | **[loopTimes](Namespaces/namespaceplot_loops.md#variable-looptimes)**  |
| | **[runID](Namespaces/namespaceplot_loops.md#variable-runid)**  |
| | **[time](Namespaces/namespaceplot_loops.md#variable-time)**  |
| | **[loop](Namespaces/namespaceplot_loops.md#variable-loop)**  |
| | **[color](Namespaces/namespaceplot_loops.md#variable-color)**  |
| | **[bbox_inches](Namespaces/namespaceplot_loops.md#variable-bbox-inches)**  |
| | **[format](Namespaces/namespaceplot_loops.md#variable-format)**  |



## Attributes Documentation

### variable fig

```python
fig;
```


### variable axs

```python
axs;
```


### variable simulationDir

```python
simulationDir = os.path.abspath(".");
```


### variable materialFile

```python
materialFile = getStringInFile('inputFiles/polycrystal.txt','materialFile');
```


### variable F

```python
F;
```


### variable Flabels

```python
Flabels;
```


### variable ddBase

```python
ddBase = pyMoDELib.DislocationDynamicsBase(simulationDir);
```


### variable b_SI

```python
b_SI = ddBase.poly.b_SI;
```


### variable cs_SI

```python
cs_SI = ddBase.poly.cs_SI;
```


### variable configIO

```python
configIO = pyMoDELib.DDconfigIO(simulationDir+'/evl');
```


### variable defectiveCrystal

```python
defectiveCrystal = pyMoDELib.DefectiveCrystal(ddBase);
```


### variable dislocationNetwork

```python
dislocationNetwork = defectiveCrystal.dislocationNetwork();
```


### variable runIDs

```python
runIDs = getFarray(F,Flabels,'runID');
```


### variable times

```python
times = getFarray(F,Flabels,'time [b/cs]');
```


### variable loopRaii

```python
list loopRaii = [];
```


### variable loopTimes

```python
list loopTimes = [];
```


### variable runID

```python
runID = int(runIDs[k]);
```


### variable time

```python
time = times[k];
```


### variable loop

```python
loop = dislocationNetwork.loops().getRef(loopID);
```


### variable color

```python
color;
```


### variable bbox_inches

```python
bbox_inches;
```


### variable format

```python
format;
```





-------------------------------

Updated on 2026-07-28 at 15:02:37 +0000