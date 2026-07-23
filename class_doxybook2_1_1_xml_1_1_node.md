---
title: Doxybook2::Xml::Node

---

# Doxybook2::Xml::Node






`#include <Xml.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Node](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-node)**() =default |
| | **[Node](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-node)**(tinyxml2::XMLNode * ptr) |
| | **[~Node](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-~node)**() =default |
| [Node](Classes/class_doxybook2_1_1_xml_1_1_node.md) | **[nextSibling](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-nextsibling)**() const |
| [Node](Classes/class_doxybook2_1_1_xml_1_1_node.md) | **[firstChild](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-firstchild)**() const |
| bool | **[hasText](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-hastext)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getText](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-gettext)**() const |
| bool | **[isElement](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-iselement)**() const |
| [Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) | **[asElement](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-aselement)**() const |
| | **[operator bool](Classes/class_doxybook2_1_1_xml_1_1_node.md#function-operator-bool)**() const |

## Public Functions Documentation

### function Node

```cpp
Node() =default
```


### function Node

```cpp
explicit Node(
    tinyxml2::XMLNode * ptr
)
```


### function ~Node

```cpp
~Node() =default
```


### function nextSibling

```cpp
Node nextSibling() const
```


### function firstChild

```cpp
Node firstChild() const
```


### function hasText

```cpp
bool hasText() const
```


### function getText

```cpp
std::string getText() const
```


### function isElement

```cpp
bool isElement() const
```


### function asElement

```cpp
Element asElement() const
```


### function operator bool

```cpp
inline operator bool() const
```


-------------------------------

Updated on 2026-07-23 at 17:38:51 +0000