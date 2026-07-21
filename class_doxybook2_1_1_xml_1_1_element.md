---
title: Doxybook2::Xml::Element

---

# Doxybook2::Xml::Element






`#include <Xml.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Element](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-element)**() =default |
| | **[Element](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-element)**(tinyxml2::XMLElement * ptr) |
| | **[~Element](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-~element)**() =default |
| void | **[allChildElements](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-allchildelements)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name, const [ElementCallback](Classes/class_doxybook2_1_1_xml.md#typedef-elementcallback) & callback) const |
| [Node](Classes/class_doxybook2_1_1_xml_1_1_node.md) | **[asNode](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-asnode)**() const |
| [Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) | **[nextSiblingElement](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-nextsiblingelement)**() const |
| [Node](Classes/class_doxybook2_1_1_xml_1_1_node.md) | **[nextSibling](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-nextsibling)**() const |
| [Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) | **[nextSiblingElement](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-nextsiblingelement)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name) const |
| [Node](Classes/class_doxybook2_1_1_xml_1_1_node.md) | **[firstChild](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-firstchild)**() const |
| [Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) | **[firstChildElement](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-firstchildelement)**() const |
| [Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) | **[firstChildElement](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-firstchildelement)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name) const |
| int | **[getLine](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-getline)**() const |
| const [Xml](Classes/class_doxybook2_1_1_xml.md) & | **[getDocument](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-getdocument)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getAttr](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-getattr)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name) const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getAttr](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-getattr)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name, const [std::string](Files/triangle_8cpp.md#variable-string) & defaultValue) const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getName](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-getname)**() const |
| bool | **[hasText](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-hastext)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getText](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-gettext)**() const |
| | **[operator bool](Classes/class_doxybook2_1_1_xml_1_1_element.md#function-operator-bool)**() const |

## Public Functions Documentation

### function Element

```cpp
Element() =default
```


### function Element

```cpp
explicit Element(
    tinyxml2::XMLElement * ptr
)
```


### function ~Element

```cpp
~Element() =default
```


### function allChildElements

```cpp
void allChildElements(
    const std::string & name,
    const ElementCallback & callback
) const
```


### function asNode

```cpp
Node asNode() const
```


### function nextSiblingElement

```cpp
Element nextSiblingElement() const
```


### function nextSibling

```cpp
Node nextSibling() const
```


### function nextSiblingElement

```cpp
Element nextSiblingElement(
    const std::string & name
) const
```


### function firstChild

```cpp
Node firstChild() const
```


### function firstChildElement

```cpp
Element firstChildElement() const
```


### function firstChildElement

```cpp
Element firstChildElement(
    const std::string & name
) const
```


### function getLine

```cpp
int getLine() const
```


### function getDocument

```cpp
const Xml & getDocument() const
```


### function getAttr

```cpp
std::string getAttr(
    const std::string & name
) const
```


### function getAttr

```cpp
std::string getAttr(
    const std::string & name,
    const std::string & defaultValue
) const
```


### function getName

```cpp
std::string getName() const
```


### function hasText

```cpp
bool hasText() const
```


### function getText

```cpp
std::string getText() const
```


### function operator bool

```cpp
inline operator bool() const
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000