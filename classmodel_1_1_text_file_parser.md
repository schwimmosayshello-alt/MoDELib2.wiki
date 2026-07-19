---
title: model::TextFileParser

---

# model::TextFileParser






`#include <TextFileParser.h>`

Inherits from std::ifstream

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TextFileParser](Classes/classmodel_1_1_text_file_parser.md#function-textfileparser)**(const [std::string](Files/triangle_8cpp.md#variable-string) & _fileName) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[readString](Classes/classmodel_1_1_text_file_parser.md#function-readstring)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const bool & verbose =false) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< std::pair< [std::string](Files/triangle_8cpp.md#variable-string), [std::string](Files/triangle_8cpp.md#variable-string) > > | **[readStringVector](Classes/classmodel_1_1_text_file_parser.md#function-readstringvector)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key) |
| std::set< [std::string](Files/triangle_8cpp.md#variable-string) > | **[readStringSet](Classes/classmodel_1_1_text_file_parser.md#function-readstringset)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>Scalar | **[readScalar](Classes/classmodel_1_1_text_file_parser.md#function-readscalar)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>std::set< Scalar > | **[readSet](Classes/classmodel_1_1_text_file_parser.md#function-readset)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const bool & verbose =false) |
| template <typename KeyType ,typename Scalar \> <br>std::tuple< bool, bool, KeyType, [std::vector](Files/infinite_displacement_8m.md#function-vector)< Scalar >, [std::string](Files/triangle_8cpp.md#variable-string) > | **[splitMapLine](Classes/classmodel_1_1_text_file_parser.md#function-splitmapline)**(const [std::string](Files/triangle_8cpp.md#variable-string) & line) const |
| template <typename KeyType ,typename Scalar \> <br>std::map< KeyType, [std::vector](Files/infinite_displacement_8m.md#function-vector)< Scalar > > | **[readArrayMap](Classes/classmodel_1_1_text_file_parser.md#function-readarraymap)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>[std::vector](Files/infinite_displacement_8m.md#function-vector)< Scalar > | **[readArray](Classes/classmodel_1_1_text_file_parser.md#function-readarray)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > | **[readMatrix](Classes/classmodel_1_1_text_file_parser.md#function-readmatrix)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const size_t & rows, const size_t & cols, const bool & verbose =false) |
| template <typename Scalar ,int rows,int cols\> <br>Eigen::Matrix< Scalar, rows, cols > | **[readMatrix](Classes/classmodel_1_1_text_file_parser.md#function-readmatrix)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const bool & verbose =false) |
| template <typename Scalar \> <br>Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > | **[readMatrixCols](Classes/classmodel_1_1_text_file_parser.md#function-readmatrixcols)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const size_t & cols, const bool & verbose =false) |
| template <typename Scalar \> <br>Eigen::Matrix< Scalar, Eigen::Dynamic, Eigen::Dynamic > | **[readMatrixRows](Classes/classmodel_1_1_text_file_parser.md#function-readmatrixrows)**(const [std::string](Files/triangle_8cpp.md#variable-string) & key, const size_t & rows, const bool & verbose =false) |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| const [std::string](Files/triangle_8cpp.md#variable-string) | **[fileName](Classes/classmodel_1_1_text_file_parser.md#variable-filename)**  |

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

Updated on 2026-07-19 at 19:11:57 +0000