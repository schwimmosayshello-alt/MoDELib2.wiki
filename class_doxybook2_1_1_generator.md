---

![Diagram](images/class_doxybook2_1_1_generator__coll__graph.jpg)
title: Doxybook2::Generator

---

# Doxybook2::Generator






`#include <Generator.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[SummarySection](struct_doxybook2_1_1_generator_1_1_summary_section)**  |

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::unordered_set< [Kind](namespace_doxybook2#enum-kind) > | **[Filter](class_doxybook2_1_1_generator#typedef-filter)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Generator](class_doxybook2_1_1_generator#function-generator)**(const [Config](struct_doxybook2_1_1_config) & config, const [Doxygen](class_doxybook2_1_1_doxygen) & doxygen, const [JsonConverter](class_doxybook2_1_1_json_converter) & jsonConverter, const std::optional< [std::string](triangle_8cpp#variable-string) > & templatesPath) |
| void | **[print](class_doxybook2_1_1_generator#function-print)**(const [Filter](class_doxybook2_1_1_generator#typedef-filter) & filter, const [Filter](class_doxybook2_1_1_generator#typedef-filter) & skip) |
| void | **[json](class_doxybook2_1_1_generator#function-json)**(const [Filter](class_doxybook2_1_1_generator#typedef-filter) & filter, const [Filter](class_doxybook2_1_1_generator#typedef-filter) & skip) |
| void | **[manifest](class_doxybook2_1_1_generator#function-manifest)**() |
| void | **[printIndex](class_doxybook2_1_1_generator#function-printindex)**([FolderCategory](namespace_doxybook2#enum-foldercategory) type, const [Filter](class_doxybook2_1_1_generator#typedef-filter) & filter, const [Filter](class_doxybook2_1_1_generator#typedef-filter) & skip) |
| void | **[summary](class_doxybook2_1_1_generator#function-summary)**(const [std::string](triangle_8cpp#variable-string) & inputFile, const [std::string](triangle_8cpp#variable-string) & outputFile, const [std::vector](infinite_displacement_8m#function-vector)< [SummarySection](struct_doxybook2_1_1_generator_1_1_summary_section) > & sections) |

## Public Types Documentation

### typedef Filter

```cpp
typedef std::unordered_set<Kind> Doxybook2::Generator::Filter;
```


## Public Functions Documentation

### function Generator

```cpp
explicit Generator(
    const Config & config,
    const Doxygen & doxygen,
    const JsonConverter & jsonConverter,
    const std::optional< std::string > & templatesPath
)
```


### function print

```cpp
void print(
    const Filter & filter,
    const Filter & skip
)
```


### function json

```cpp
void json(
    const Filter & filter,
    const Filter & skip
)
```


### function manifest

```cpp
void manifest()
```


### function printIndex

```cpp
void printIndex(
    FolderCategory type,
    const Filter & filter,
    const Filter & skip
)
```


### function summary

```cpp
void summary(
    const std::string & inputFile,
    const std::string & outputFile,
    const std::vector< SummarySection > & sections
)
```


-------------------------------

Updated on 2026-07-29 at 15:47:13 +0000
