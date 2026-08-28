---
title: plotLoops

---

# plotLoops



## Attributes

|                | Name           |
| -------------- | -------------- |
| | **[fig](namespaceplot_loops#variable-fig)**  |
| | **[axs](namespaceplot_loops#variable-axs)**  |
| | **[simulationDir](namespaceplot_loops#variable-simulationdir)**  |
| | **[materialFile](namespaceplot_loops#variable-materialfile)**  |
| | **[F](namespaceplot_loops#variable-f)**  |
| | **[Flabels](namespaceplot_loops#variable-flabels)**  |
| | **[ddBase](namespaceplot_loops#variable-ddbase)**  |
| | **[b_SI](namespaceplot_loops#variable-b-si)**  |
| | **[cs_SI](namespaceplot_loops#variable-cs-si)**  |
| | **[configIO](namespaceplot_loops#variable-configio)**  |
| | **[defectiveCrystal](namespaceplot_loops#variable-defectivecrystal)**  |
| | **[dislocationNetwork](namespaceplot_loops#variable-dislocationnetwork)**  |
| | **[runIDs](namespaceplot_loops#variable-runids)**  |
| | **[times](namespaceplot_loops#variable-times)**  |
| list | **[loopRaii](namespaceplot_loops#variable-loopraii)**  |
| list | **[loopTimes](namespaceplot_loops#variable-looptimes)**  |
| | **[runID](namespaceplot_loops#variable-runid)**  |
| | **[time](namespaceplot_loops#variable-time)**  |
| | **[loop](namespaceplot_loops#variable-loop)**  |
| | **[color](namespaceplot_loops#variable-color)**  |
| | **[bbox_inches](namespaceplot_loops#variable-bbox-inches)**  |
| | **[format](namespaceplot_loops#variable-format)**  |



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
materialFile = getStringInFile('inputpolycrystal.txt','materialFile');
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

Updated on 2026-08-28 at 15:28:55 +0000