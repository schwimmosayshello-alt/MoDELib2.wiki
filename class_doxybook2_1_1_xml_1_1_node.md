---

![Diagram](images/class_doxybook2_1_1_xml_1_1_node__coll__graph.jpg)
title: Doxybook2::Xml::Node

---

# Doxybook2::Xml::Node






`#include <Xml.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Node](class_doxybook2_1_1_xml_1_1_node#function-node)**() =default |
| | **[Node](class_doxybook2_1_1_xml_1_1_node#function-node)**(tinyxml2::XMLNode * ptr) |
| | **[~Node](class_doxybook2_1_1_xml_1_1_node#function-~node)**() =default |
| [Node](class_doxybook2_1_1_xml_1_1_node) | **[nextSibling](class_doxybook2_1_1_xml_1_1_node#function-nextsibling)**() const |
| [Node](class_doxybook2_1_1_xml_1_1_node) | **[firstChild](class_doxybook2_1_1_xml_1_1_node#function-firstchild)**() const |
| bool | **[hasText](class_doxybook2_1_1_xml_1_1_node#function-hastext)**() const |
| [std::string](triangle_8cpp#variable-string) | **[getText](class_doxybook2_1_1_xml_1_1_node#function-gettext)**() const |
| bool | **[isElement](class_doxybook2_1_1_xml_1_1_node#function-iselement)**() const |
| [Element](class_doxybook2_1_1_xml_1_1_element) | **[asElement](class_doxybook2_1_1_xml_1_1_node#function-aselement)**() const |
| | **[operator bool](class_doxybook2_1_1_xml_1_1_node#function-operator-bool)**() const |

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

Updated on 2026-07-29 at 15:47:13 +0000
