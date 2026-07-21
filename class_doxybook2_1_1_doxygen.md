---
title: Doxybook2::Doxygen

---

# Doxybook2::Doxygen






`#include <Doxygen.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Doxygen](Classes/class_doxybook2_1_1_doxygen.md#function-doxygen)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config) |
| virtual | **[~Doxygen](Classes/class_doxybook2_1_1_doxygen.md#function-~doxygen)**() =default |
| void | **[load](Classes/class_doxybook2_1_1_doxygen.md#function-load)**(const [std::string](Files/triangle_8cpp.md#variable-string) & inputDir) |
| void | **[finalize](Classes/class_doxybook2_1_1_doxygen.md#function-finalize)**(const [TextPrinter](Classes/class_doxybook2_1_1_text_printer.md) & plainPrinter, const [TextPrinter](Classes/class_doxybook2_1_1_text_printer.md) & markdownPrinter) |
| const [Node](Classes/class_doxybook2_1_1_node.md) & | **[getIndex](Classes/class_doxybook2_1_1_doxygen.md#function-getindex)**() const |
| [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) | **[find](Classes/class_doxybook2_1_1_doxygen.md#function-find)**(const [std::string](Files/triangle_8cpp.md#variable-string) & refid) const |
| const [NodeCacheMap](Namespaces/namespace_doxybook2.md#typedef-nodecachemap) & | **[getCache](Classes/class_doxybook2_1_1_doxygen.md#function-getcache)**() const |

## Public Functions Documentation

### function Doxygen

```cpp
explicit Doxygen(
    const Config & config
)
```


### function ~Doxygen

```cpp
virtual ~Doxygen() =default
```


### function load

```cpp
void load(
    const std::string & inputDir
)
```


### function finalize

```cpp
void finalize(
    const TextPrinter & plainPrinter,
    const TextPrinter & markdownPrinter
)
```


### function getIndex

```cpp
inline const Node & getIndex() const
```


### function find

```cpp
NodePtr find(
    const std::string & refid
) const
```


### function getCache

```cpp
inline const NodeCacheMap & getCache() const
```


-------------------------------

Updated on 2026-07-21 at 19:11:21 +0000