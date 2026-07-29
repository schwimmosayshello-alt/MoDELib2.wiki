---

![Diagram](images/classmodel_1_1_binary_file_reader__inherit__graph.jpg)
title: model::BinaryFileReader
summary: A class template that reads generic binary files containing arrays of DataType elements. 

---

# model::BinaryFileReader



[A](class_a) class template that reads generic binary files containing arrays of DataType elements.  [More...](#detailed-description)


`#include <BinaryFileReader.h>`

Inherits from std::vector< DataType >

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BinaryFileReader](classmodel_1_1_binary_file_reader#function-binaryfilereader)**(const [std::string](triangle_8cpp#variable-string) & filename) |
| size_t | **[bytes](classmodel_1_1_binary_file_reader#function-bytes)**() const |
| const bool & | **[success](classmodel_1_1_binary_file_reader#function-success)**() const |

## Detailed Description

```cpp
template <typename DataType >
class model::BinaryFileReader;
```

[A](class_a) class template that reads generic binary files containing arrays of DataType elements. 

remember that there are 8 bytes in a double so, for example, if double fnum[4] = {9.5, -3.4, 1.0, 2.1}; then sizeof(fnum) is 32 

## Public Functions Documentation

### function BinaryFileReader

```cpp
inline BinaryFileReader(
    const std::string & filename
)
```


filenameThe name of the file to be read The constructor reads the file filename and stores DataType elements in its internal array.


### function bytes

```cpp
inline size_t bytes() const
```


The number of bytes in the file read


### function success

```cpp
inline const bool & success() const
```


The number of bytes in the file read


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
