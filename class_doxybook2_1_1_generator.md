---
title: Doxybook2::Generator

---

# Doxybook2::Generator






`#include <Generator.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[SummarySection](Classes/struct_doxybook2_1_1_generator_1_1_summary_section.md)**  |

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::unordered_set< [Kind](Namespaces/namespace_doxybook2.md#enum-kind) > | **[Filter](Classes/class_doxybook2_1_1_generator.md#typedef-filter)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Generator](Classes/class_doxybook2_1_1_generator.md#function-generator)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, const [Doxygen](Classes/class_doxybook2_1_1_doxygen.md) & doxygen, const [JsonConverter](Classes/class_doxybook2_1_1_json_converter.md) & jsonConverter, const std::optional< [std::string](Files/triangle_8cpp.md#variable-string) > & templatesPath) |
| void | **[print](Classes/class_doxybook2_1_1_generator.md#function-print)**(const [Filter](Classes/class_doxybook2_1_1_generator.md#typedef-filter) & filter, const [Filter](Classes/class_doxybook2_1_1_generator.md#typedef-filter) & skip) |
| void | **[json](Classes/class_doxybook2_1_1_generator.md#function-json)**(const [Filter](Classes/class_doxybook2_1_1_generator.md#typedef-filter) & filter, const [Filter](Classes/class_doxybook2_1_1_generator.md#typedef-filter) & skip) |
| void | **[manifest](Classes/class_doxybook2_1_1_generator.md#function-manifest)**() |
| void | **[printIndex](Classes/class_doxybook2_1_1_generator.md#function-printindex)**([FolderCategory](Namespaces/namespace_doxybook2.md#enum-foldercategory) type, const [Filter](Classes/class_doxybook2_1_1_generator.md#typedef-filter) & filter, const [Filter](Classes/class_doxybook2_1_1_generator.md#typedef-filter) & skip) |
| void | **[summary](Classes/class_doxybook2_1_1_generator.md#function-summary)**(const [std::string](Files/triangle_8cpp.md#variable-string) & inputFile, const [std::string](Files/triangle_8cpp.md#variable-string) & outputFile, const [std::vector](Files/infinite_displacement_8m.md#function-vector)< [SummarySection](Classes/struct_doxybook2_1_1_generator_1_1_summary_section.md) > & sections) |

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

Updated on 2026-07-21 at 18:38:11 +0000