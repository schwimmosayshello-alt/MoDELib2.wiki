---
title: mesh

---

# mesh





## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct [memorypool](Classes/structmemorypool.md) | **[triangles](Classes/structmesh.md#variable-triangles)**  |
| struct [memorypool](Classes/structmemorypool.md) | **[subsegs](Classes/structmesh.md#variable-subsegs)**  |
| struct [memorypool](Classes/structmemorypool.md) | **[vertices](Classes/structmesh.md#variable-vertices)**  |
| struct [memorypool](Classes/structmemorypool.md) | **[viri](Classes/structmesh.md#variable-viri)**  |
| struct [memorypool](Classes/structmemorypool.md) | **[badsubsegs](Classes/structmesh.md#variable-badsubsegs)**  |
| struct [memorypool](Classes/structmemorypool.md) | **[badtriangles](Classes/structmesh.md#variable-badtriangles)**  |
| struct [memorypool](Classes/structmemorypool.md) | **[flipstackers](Classes/structmesh.md#variable-flipstackers)**  |
| struct [memorypool](Classes/structmemorypool.md) | **[splaynodes](Classes/structmesh.md#variable-splaynodes)**  |
| struct [badtriang](Classes/structbadtriang.md) *[4096] | **[queuefront](Classes/structmesh.md#variable-queuefront)**  |
| struct [badtriang](Classes/structbadtriang.md) *[4096] | **[queuetail](Classes/structmesh.md#variable-queuetail)**  |
| int[4096] | **[nextnonemptyq](Classes/structmesh.md#variable-nextnonemptyq)**  |
| int | **[firstnonemptyq](Classes/structmesh.md#variable-firstnonemptyq)**  |
| struct [flipstacker](Classes/structflipstacker.md) * | **[lastflip](Classes/structmesh.md#variable-lastflip)**  |
| REAL | **[xmin](Classes/structmesh.md#variable-xmin)**  |
| REAL | **[xmax](Classes/structmesh.md#variable-xmax)**  |
| REAL | **[ymin](Classes/structmesh.md#variable-ymin)**  |
| REAL | **[ymax](Classes/structmesh.md#variable-ymax)**  |
| REAL | **[xminextreme](Classes/structmesh.md#variable-xminextreme)**  |
| int | **[invertices](Classes/structmesh.md#variable-invertices)**  |
| int | **[inelements](Classes/structmesh.md#variable-inelements)**  |
| int | **[insegments](Classes/structmesh.md#variable-insegments)**  |
| int | **[holes](Classes/structmesh.md#variable-holes)**  |
| int | **[regions](Classes/structmesh.md#variable-regions)**  |
| int | **[undeads](Classes/structmesh.md#variable-undeads)**  |
| long | **[edges](Classes/structmesh.md#variable-edges)**  |
| int | **[mesh_dim](Classes/structmesh.md#variable-mesh-dim)**  |
| int | **[nextras](Classes/structmesh.md#variable-nextras)**  |
| int | **[eextras](Classes/structmesh.md#variable-eextras)**  |
| long | **[hullsize](Classes/structmesh.md#variable-hullsize)**  |
| int | **[steinerleft](Classes/structmesh.md#variable-steinerleft)**  |
| int | **[vertexmarkindex](Classes/structmesh.md#variable-vertexmarkindex)**  |
| int | **[vertex2triindex](Classes/structmesh.md#variable-vertex2triindex)**  |
| int | **[highorderindex](Classes/structmesh.md#variable-highorderindex)**  |
| int | **[elemattribindex](Classes/structmesh.md#variable-elemattribindex)**  |
| int | **[areaboundindex](Classes/structmesh.md#variable-areaboundindex)**  |
| int | **[checksegments](Classes/structmesh.md#variable-checksegments)**  |
| int | **[checkquality](Classes/structmesh.md#variable-checkquality)**  |
| int | **[readnodefile](Classes/structmesh.md#variable-readnodefile)**  |
| long | **[samples](Classes/structmesh.md#variable-samples)**  |
| long | **[incirclecount](Classes/structmesh.md#variable-incirclecount)**  |
| long | **[counterclockcount](Classes/structmesh.md#variable-counterclockcount)**  |
| long | **[orient3dcount](Classes/structmesh.md#variable-orient3dcount)**  |
| long | **[hyperbolacount](Classes/structmesh.md#variable-hyperbolacount)**  |
| long | **[circumcentercount](Classes/structmesh.md#variable-circumcentercount)**  |
| long | **[circletopcount](Classes/structmesh.md#variable-circletopcount)**  |
| [vertex](Files/triangle_8cpp.md#typedef-vertex) | **[infvertex1](Classes/structmesh.md#variable-infvertex1)**  |
| [vertex](Files/triangle_8cpp.md#typedef-vertex) | **[infvertex2](Classes/structmesh.md#variable-infvertex2)**  |
| [vertex](Files/triangle_8cpp.md#typedef-vertex) | **[infvertex3](Classes/structmesh.md#variable-infvertex3)**  |
| [triangle](Files/triangle_8cpp.md#typedef-triangle) * | **[dummytri](Classes/structmesh.md#variable-dummytri)**  |
| [triangle](Files/triangle_8cpp.md#typedef-triangle) * | **[dummytribase](Classes/structmesh.md#variable-dummytribase)**  |
| [subseg](Files/triangle_8cpp.md#typedef-subseg) * | **[dummysub](Classes/structmesh.md#variable-dummysub)**  |
| [subseg](Files/triangle_8cpp.md#typedef-subseg) * | **[dummysubbase](Classes/structmesh.md#variable-dummysubbase)**  |
| struct [otri](Classes/structotri.md) | **[recenttri](Classes/structmesh.md#variable-recenttri)**  |

## Public Attributes Documentation

### variable triangles

```cpp
struct memorypool triangles;
```


### variable subsegs

```cpp
struct memorypool subsegs;
```


### variable vertices

```cpp
struct memorypool vertices;
```


### variable viri

```cpp
struct memorypool viri;
```


### variable badsubsegs

```cpp
struct memorypool badsubsegs;
```


### variable badtriangles

```cpp
struct memorypool badtriangles;
```


### variable flipstackers

```cpp
struct memorypool flipstackers;
```


### variable splaynodes

```cpp
struct memorypool splaynodes;
```


### variable queuefront

```cpp
struct badtriang *[4096] queuefront;
```


### variable queuetail

```cpp
struct badtriang *[4096] queuetail;
```


### variable nextnonemptyq

```cpp
int[4096] nextnonemptyq;
```


### variable firstnonemptyq

```cpp
int firstnonemptyq;
```


### variable lastflip

```cpp
struct flipstacker * lastflip;
```


### variable xmin

```cpp
REAL xmin;
```


### variable xmax

```cpp
REAL xmax;
```


### variable ymin

```cpp
REAL ymin;
```


### variable ymax

```cpp
REAL ymax;
```


### variable xminextreme

```cpp
REAL xminextreme;
```


### variable invertices

```cpp
int invertices;
```


### variable inelements

```cpp
int inelements;
```


### variable insegments

```cpp
int insegments;
```


### variable holes

```cpp
int holes;
```


### variable regions

```cpp
int regions;
```


### variable undeads

```cpp
int undeads;
```


### variable edges

```cpp
long edges;
```


### variable mesh_dim

```cpp
int mesh_dim;
```


### variable nextras

```cpp
int nextras;
```


### variable eextras

```cpp
int eextras;
```


### variable hullsize

```cpp
long hullsize;
```


### variable steinerleft

```cpp
int steinerleft;
```


### variable vertexmarkindex

```cpp
int vertexmarkindex;
```


### variable vertex2triindex

```cpp
int vertex2triindex;
```


### variable highorderindex

```cpp
int highorderindex;
```


### variable elemattribindex

```cpp
int elemattribindex;
```


### variable areaboundindex

```cpp
int areaboundindex;
```


### variable checksegments

```cpp
int checksegments;
```


### variable checkquality

```cpp
int checkquality;
```


### variable readnodefile

```cpp
int readnodefile;
```


### variable samples

```cpp
long samples;
```


### variable incirclecount

```cpp
long incirclecount;
```


### variable counterclockcount

```cpp
long counterclockcount;
```


### variable orient3dcount

```cpp
long orient3dcount;
```


### variable hyperbolacount

```cpp
long hyperbolacount;
```


### variable circumcentercount

```cpp
long circumcentercount;
```


### variable circletopcount

```cpp
long circletopcount;
```


### variable infvertex1

```cpp
vertex infvertex1;
```


### variable infvertex2

```cpp
vertex infvertex2;
```


### variable infvertex3

```cpp
vertex infvertex3;
```


### variable dummytri

```cpp
triangle * dummytri;
```


### variable dummytribase

```cpp
triangle * dummytribase;
```


### variable dummysub

```cpp
subseg * dummysub;
```


### variable dummysubbase

```cpp
subseg * dummysubbase;
```


### variable recenttri

```cpp
struct otri recenttri;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000