---
title: model::IDreader
summary: A class template. 

---

# model::IDreader



[A](Classes/class_a.md) class template.  [More...](#detailed-description)


`#include <IDreader.h>`

Inherits from std::map< IDreaderKeySelector< keySize >::KeyType, std::array< T, valueSize > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IDreader](Classes/classmodel_1_1_i_dreader.md#function-idreader)**(const [std::string](Files/triangle_8cpp.md#variable-string) & fileNamePrefix_in) |
| void | **[readLabelsFile](Classes/classmodel_1_1_i_dreader.md#function-readlabelsfile)**(const [std::string](Files/triangle_8cpp.md#variable-string) & labelsFileName) |
| const T & | **[operator()](Classes/classmodel_1_1_i_dreader.md#function-operator())**(const KeyType & key, const [std::string](Files/triangle_8cpp.md#variable-string) & label) |
| const T & | **[first](Classes/classmodel_1_1_i_dreader.md#function-first)**(const [std::string](Files/triangle_8cpp.md#variable-string) & label) |
| const T & | **[last](Classes/classmodel_1_1_i_dreader.md#function-last)**(const [std::string](Files/triangle_8cpp.md#variable-string) & label) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getFilename](Classes/classmodel_1_1_i_dreader.md#function-getfilename)**(const long long int & frameN, const bool & useTXT) const |
| bool | **[isGood](Classes/classmodel_1_1_i_dreader.md#function-isgood)**(const long long int & frameN, const bool & useTXT) const |
| bool | **[read](Classes/classmodel_1_1_i_dreader.md#function-read)**(const long long int & frameN, const bool & useTXT) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[fileNamePrefix](Classes/classmodel_1_1_i_dreader.md#variable-filenameprefix)**  |

## Detailed Description

```cpp
template <int keySize,
int valueSize,
typename T >
class model::IDreader;
```

[A](Classes/class_a.md) class template. 
## Public Functions Documentation

### function IDreader

```cpp
inline IDreader(
    const std::string & fileNamePrefix_in
)
```


Constructor initializes currentFrame to -1 so that the statement frameN!=currentFrame will initially return false


### function readLabelsFile

```cpp
inline void readLabelsFile(
    const std::string & labelsFileName
)
```


### function operator()

```cpp
inline const T & operator()(
    const KeyType & key,
    const std::string & label
)
```


### function first

```cpp
inline const T & first(
    const std::string & label
)
```


### function last

```cpp
inline const T & last(
    const std::string & label
)
```


### function getFilename

```cpp
inline std::string getFilename(
    const long long int & frameN,
    const bool & useTXT
) const
```


### function isGood

```cpp
inline bool isGood(
    const long long int & frameN,
    const bool & useTXT
) const
```


Checks whether the file named "E/E_ \param[frameN] .txt" is good for reading.


### function read

```cpp
inline bool read(
    const long long int & frameN,
    const bool & useTXT
)
```


frameNthe frame number to be read 

useTXTif true text files (.txt) are read, otherwise binary files (.bin) are read 

true if the file has been read correctly


## Public Attributes Documentation

### variable fileNamePrefix

```cpp
const std::string fileNamePrefix;
```


-------------------------------

Updated on 2026-07-19 at 19:11:57 +0000