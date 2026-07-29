---

![Diagram](images/classmodel_1_1_i_dreader__inherit__graph.jpg)
title: model::IDreader
summary: A class template. 

---

# model::IDreader



[A](class_a) class template.  [More...](#detailed-description)


`#include <IDreader.h>`

Inherits from std::map< IDreaderKeySelector< keySize >::KeyType, std::array< T, valueSize > >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[IDreader](classmodel_1_1_i_dreader#function-idreader)**(const [std::string](triangle_8cpp#variable-string) & fileNamePrefix_in) |
| void | **[readLabelsFile](classmodel_1_1_i_dreader#function-readlabelsfile)**(const [std::string](triangle_8cpp#variable-string) & labelsFileName) |
| const T & | **[operator()](classmodel_1_1_i_dreader#function-operator())**(const KeyType & key, const [std::string](triangle_8cpp#variable-string) & label) |
| const T & | **[first](classmodel_1_1_i_dreader#function-first)**(const [std::string](triangle_8cpp#variable-string) & label) |
| const T & | **[last](classmodel_1_1_i_dreader#function-last)**(const [std::string](triangle_8cpp#variable-string) & label) |
| [std::string](triangle_8cpp#variable-string) | **[getFilename](classmodel_1_1_i_dreader#function-getfilename)**(const long long int & frameN, const bool & useTXT) const |
| bool | **[isGood](classmodel_1_1_i_dreader#function-isgood)**(const long long int & frameN, const bool & useTXT) const |
| bool | **[read](classmodel_1_1_i_dreader#function-read)**(const long long int & frameN, const bool & useTXT) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[fileNamePrefix](classmodel_1_1_i_dreader#variable-filenameprefix)**  |

## Detailed Description

```cpp
template <int keySize,
int valueSize,
typename T >
class model::IDreader;
```

[A](class_a) class template. 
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

Updated on 2026-07-29 at 15:47:13 +0000
