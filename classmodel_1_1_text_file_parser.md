---

![Diagram](images/classmodel_1_1_text_file_parser__inherit__graph.jpg)
title: model::TextFileParser

---

# model::TextFileParser






`#include <TextFileParser.h>`

Inherits from std::ifstream

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TextFileParser](classmodel_1_1_text_file_parser#function-textfileparser)**(const [std::string](triangle_8cpp#variable-string) & _fileName) |
| [std::string](triangle_8cpp#variable-string) | **[readString](classmodel_1_1_text_file_parser#function-readstring)**(const [std::string](triangle_8cpp#variable-string) & key, const bool & verbose =false) |
| [std::vector](infinite_displacement_8m#function-vector)< std::pair< [std::string](triangle_8cpp#variable-string), [std::string](triangle_8cpp#variable-string) > > | **[readStringVector](classmodel_1_1_text_file_parser#function-readstringvector)**(const [std::string](triangle_8cpp#variable-string) & key) |
| std::set< [std::string](triangle_8cpp#variable-string) > | **[readStringSet](classmodel_1_1_text_file_parser#function-readstringset)**(const [std::string](triangle_8cpp#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>Scalar | **[readScalar](classmodel_1_1_text_file_parser#function-readscalar)**(const [std::string](triangle_8cpp#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>std::set< Scalar > | **[readSet](classmodel_1_1_text_file_parser#function-readset)**(const [std::string](triangle_8cpp#variable-string) & key, const bool & verbose =false) |
| template <typename KeyType ,typename Scalar \> <br>std::tuple< bool, bool, KeyType, [std::vector](infinite_displacement_8m#function-vector)< Scalar >, [std::string](triangle_8cpp#variable-string) > | **[splitMapLine](classmodel_1_1_text_file_parser#function-splitmapline)**(const [std::string](triangle_8cpp#variable-string) & line) const |
| template <typename KeyType ,typename Scalar \> <br>std::map< KeyType, [std::vector](infinite_displacement_8m#function-vector)< Scalar > > | **[readArrayMap](classmodel_1_1_text_file_parser#function-readarraymap)**(const [std::string](triangle_8cpp#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>[std::vector](infinite_displacement_8m#function-vector)< Scalar > | **[readArray](classmodel_1_1_text_file_parser#function-readarray)**(const [std::string](triangle_8cpp#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > | **[readMatrix](classmodel_1_1_text_file_parser#function-readmatrix)**(const [std::string](triangle_8cpp#variable-string) & key, const size_t & rows, const size_t & cols, const bool & verbose =false) |
| template <typename Scalar ,int rows,int cols\> <br>Eigen::Matrix< Scalar, rows, cols > | **[readMatrix](classmodel_1_1_text_file_parser#function-readmatrix)**(const [std::string](triangle_8cpp#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > | **[readMatrixCols](classmodel_1_1_text_file_parser#function-readmatrixcols)**(const [std::string](triangle_8cpp#variable-string) & key, const size_t & cols, const bool & verbose =false) |
| template <typename Scalar \> <br>Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > | **[readMatrixRows](classmodel_1_1_text_file_parser#function-readmatrixrows)**(const [std::string](triangle_8cpp#variable-string) & key, const size_t & rows, const bool & verbose =false) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](triangle_8cpp#variable-string) | **[fileName](classmodel_1_1_text_file_parser#variable-filename)**  |

## Public Functions Documentation

### function TextFileParser

```cpp
inline TextFileParser(
    const std::string & _fileName
)
```


### function readString

```cpp
inline std::string readString(
    const std::string & key,
    const bool & verbose =false
)
```


### function readStringVector

```cpp
inline std::vector< std::pair< std::string, std::string > > readStringVector(
    const std::string & key
)
```


### function readStringSet

```cpp
inline std::set< std::string > readStringSet(
    const std::string & key,
    const bool & verbose =false
)
```


### function readScalar

```cpp
template <typename Scalar >
inline Scalar readScalar(
    const std::string & key,
    const bool & verbose =false
)
```


### function readSet

```cpp
template <typename Scalar >
inline std::set< Scalar > readSet(
    const std::string & key,
    const bool & verbose =false
)
```


### function splitMapLine

```cpp
template <typename KeyType ,
typename Scalar >
inline std::tuple< bool, bool, KeyType, std::vector< Scalar >, std::string > splitMapLine(
    const std::string & line
) const
```


### function readArrayMap

```cpp
template <typename KeyType ,
typename Scalar >
inline std::map< KeyType, std::vector< Scalar > > readArrayMap(
    const std::string & key,
    const bool & verbose =false
)
```


### function readArray

```cpp
template <typename Scalar >
inline std::vector< Scalar > readArray(
    const std::string & key,
    const bool & verbose =false
)
```


### function readMatrix

```cpp
template <typename Scalar >
inline Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > readMatrix(
    const std::string & key,
    const size_t & rows,
    const size_t & cols,
    const bool & verbose =false
)
```


### function readMatrix

```cpp
template <typename Scalar ,
int rows,
int cols>
inline Eigen::Matrix< Scalar, rows, cols > readMatrix(
    const std::string & key,
    const bool & verbose =false
)
```


### function readMatrixCols

```cpp
template <typename Scalar >
inline Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > readMatrixCols(
    const std::string & key,
    const size_t & cols,
    const bool & verbose =false
)
```


### function readMatrixRows

```cpp
template <typename Scalar >
inline Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > readMatrixRows(
    const std::string & key,
    const size_t & rows,
    const bool & verbose =false
)
```


## Public Attributes Documentation

### variable fileName

```cpp
const std::string fileName;
```


-------------------------------

Updated on 2026-08-28 at 17:54:00 +0000
