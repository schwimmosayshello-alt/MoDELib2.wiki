---

![Diagram](images/structmesh__coll__graph.jpg)
title: mesh

---

# mesh





## Public Attributes

|                | Name           |
| -------------- | -------------- |
| struct [memorypool](structmemorypool) | **[triangles](structmesh#variable-triangles)**  |
| struct [memorypool](structmemorypool) | **[subsegs](structmesh#variable-subsegs)**  |
| struct [memorypool](structmemorypool) | **[vertices](structmesh#variable-vertices)**  |
| struct [memorypool](structmemorypool) | **[viri](structmesh#variable-viri)**  |
| struct [memorypool](structmemorypool) | **[badsubsegs](structmesh#variable-badsubsegs)**  |
| struct [memorypool](structmemorypool) | **[badtriangles](structmesh#variable-badtriangles)**  |
| struct [memorypool](structmemorypool) | **[flipstackers](structmesh#variable-flipstackers)**  |
| struct [memorypool](structmemorypool) | **[splaynodes](structmesh#variable-splaynodes)**  |
| struct [badtriang](structbadtriang) *[4096] | **[queuefront](structmesh#variable-queuefront)**  |
| struct [badtriang](structbadtriang) *[4096] | **[queuetail](structmesh#variable-queuetail)**  |
| int[4096] | **[nextnonemptyq](structmesh#variable-nextnonemptyq)**  |
| int | **[firstnonemptyq](structmesh#variable-firstnonemptyq)**  |
| struct [flipstacker](structflipstacker) * | **[lastflip](structmesh#variable-lastflip)**  |
| REAL | **[xmin](structmesh#variable-xmin)**  |
| REAL | **[xmax](structmesh#variable-xmax)**  |
| REAL | **[ymin](structmesh#variable-ymin)**  |
| REAL | **[ymax](structmesh#variable-ymax)**  |
| REAL | **[xminextreme](structmesh#variable-xminextreme)**  |
| int | **[invertices](structmesh#variable-invertices)**  |
| int | **[inelements](structmesh#variable-inelements)**  |
| int | **[insegments](structmesh#variable-insegments)**  |
| int | **[holes](structmesh#variable-holes)**  |
| int | **[regions](structmesh#variable-regions)**  |
| int | **[undeads](structmesh#variable-undeads)**  |
| long | **[edges](structmesh#variable-edges)**  |
| int | **[mesh_dim](structmesh#variable-mesh-dim)**  |
| int | **[nextras](structmesh#variable-nextras)**  |
| int | **[eextras](structmesh#variable-eextras)**  |
| long | **[hullsize](structmesh#variable-hullsize)**  |
| int | **[steinerleft](structmesh#variable-steinerleft)**  |
| int | **[vertexmarkindex](structmesh#variable-vertexmarkindex)**  |
| int | **[vertex2triindex](structmesh#variable-vertex2triindex)**  |
| int | **[highorderindex](structmesh#variable-highorderindex)**  |
| int | **[elemattribindex](structmesh#variable-elemattribindex)**  |
| int | **[areaboundindex](structmesh#variable-areaboundindex)**  |
| int | **[checksegments](structmesh#variable-checksegments)**  |
| int | **[checkquality](structmesh#variable-checkquality)**  |
| int | **[readnodefile](structmesh#variable-readnodefile)**  |
| long | **[samples](structmesh#variable-samples)**  |
| long | **[incirclecount](structmesh#variable-incirclecount)**  |
| long | **[counterclockcount](structmesh#variable-counterclockcount)**  |
| long | **[orient3dcount](structmesh#variable-orient3dcount)**  |
| long | **[hyperbolacount](structmesh#variable-hyperbolacount)**  |
| long | **[circumcentercount](structmesh#variable-circumcentercount)**  |
| long | **[circletopcount](structmesh#variable-circletopcount)**  |
| [vertex](triangle_8cpp#typedef-vertex) | **[infvertex1](structmesh#variable-infvertex1)**  |
| [vertex](triangle_8cpp#typedef-vertex) | **[infvertex2](structmesh#variable-infvertex2)**  |
| [vertex](triangle_8cpp#typedef-vertex) | **[infvertex3](structmesh#variable-infvertex3)**  |
| [triangle](triangle_8cpp#typedef-triangle) * | **[dummytri](structmesh#variable-dummytri)**  |
| [triangle](triangle_8cpp#typedef-triangle) * | **[dummytribase](structmesh#variable-dummytribase)**  |
| [subseg](triangle_8cpp#typedef-subseg) * | **[dummysub](structmesh#variable-dummysub)**  |
| [subseg](triangle_8cpp#typedef-subseg) * | **[dummysubbase](structmesh#variable-dummysubbase)**  |
| struct [otri](structotri) | **[recenttri](structmesh#variable-recenttri)**  |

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

Updated on 2026-08-12 at 15:50:55 +0000
