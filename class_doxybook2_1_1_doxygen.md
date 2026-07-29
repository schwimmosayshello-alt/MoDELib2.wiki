---

![Diagram](images/class_doxybook2_1_1_doxygen__coll__graph.jpg)
title: Doxybook2::Doxygen

---

# Doxybook2::Doxygen






`#include <Doxygen.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Doxygen](class_doxybook2_1_1_doxygen#function-doxygen)**(const [Config](struct_doxybook2_1_1_config) & config) |
| virtual | **[~Doxygen](class_doxybook2_1_1_doxygen#function-~doxygen)**() =default |
| void | **[load](class_doxybook2_1_1_doxygen#function-load)**(const [std::string](triangle_8cpp#variable-string) & inputDir) |
| void | **[finalize](class_doxybook2_1_1_doxygen#function-finalize)**(const [TextPrinter](class_doxybook2_1_1_text_printer) & plainPrinter, const [TextPrinter](class_doxybook2_1_1_text_printer) & markdownPrinter) |
| const [Node](class_doxybook2_1_1_node) & | **[getIndex](class_doxybook2_1_1_doxygen#function-getindex)**() const |
| [NodePtr](namespace_doxybook2#typedef-nodeptr) | **[find](class_doxybook2_1_1_doxygen#function-find)**(const [std::string](triangle_8cpp#variable-string) & refid) const |
| const [NodeCacheMap](namespace_doxybook2#typedef-nodecachemap) & | **[getCache](class_doxybook2_1_1_doxygen#function-getcache)**() const |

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

Updated on 2026-07-29 at 15:47:13 +0000
