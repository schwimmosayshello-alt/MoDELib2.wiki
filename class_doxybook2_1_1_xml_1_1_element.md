---

![Diagram](images/class_doxybook2_1_1_xml_1_1_element__coll__graph.jpg)
title: Doxybook2::Xml::Element

---

# Doxybook2::Xml::Element






`#include <Xml.hpp>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Element](class_doxybook2_1_1_xml_1_1_element#function-element)**() =default |
| | **[Element](class_doxybook2_1_1_xml_1_1_element#function-element)**(tinyxml2::XMLElement * ptr) |
| | **[~Element](class_doxybook2_1_1_xml_1_1_element#function-~element)**() =default |
| void | **[allChildElements](class_doxybook2_1_1_xml_1_1_element#function-allchildelements)**(const [std::string](triangle_8cpp#variable-string) & name, const [ElementCallback](class_doxybook2_1_1_xml#typedef-elementcallback) & callback) const |
| [Node](class_doxybook2_1_1_xml_1_1_node) | **[asNode](class_doxybook2_1_1_xml_1_1_element#function-asnode)**() const |
| [Element](class_doxybook2_1_1_xml_1_1_element) | **[nextSiblingElement](class_doxybook2_1_1_xml_1_1_element#function-nextsiblingelement)**() const |
| [Node](class_doxybook2_1_1_xml_1_1_node) | **[nextSibling](class_doxybook2_1_1_xml_1_1_element#function-nextsibling)**() const |
| [Element](class_doxybook2_1_1_xml_1_1_element) | **[nextSiblingElement](class_doxybook2_1_1_xml_1_1_element#function-nextsiblingelement)**(const [std::string](triangle_8cpp#variable-string) & name) const |
| [Node](class_doxybook2_1_1_xml_1_1_node) | **[firstChild](class_doxybook2_1_1_xml_1_1_element#function-firstchild)**() const |
| [Element](class_doxybook2_1_1_xml_1_1_element) | **[firstChildElement](class_doxybook2_1_1_xml_1_1_element#function-firstchildelement)**() const |
| [Element](class_doxybook2_1_1_xml_1_1_element) | **[firstChildElement](class_doxybook2_1_1_xml_1_1_element#function-firstchildelement)**(const [std::string](triangle_8cpp#variable-string) & name) const |
| int | **[getLine](class_doxybook2_1_1_xml_1_1_element#function-getline)**() const |
| const [Xml](class_doxybook2_1_1_xml) & | **[getDocument](class_doxybook2_1_1_xml_1_1_element#function-getdocument)**() const |
| [std::string](triangle_8cpp#variable-string) | **[getAttr](class_doxybook2_1_1_xml_1_1_element#function-getattr)**(const [std::string](triangle_8cpp#variable-string) & name) const |
| [std::string](triangle_8cpp#variable-string) | **[getAttr](class_doxybook2_1_1_xml_1_1_element#function-getattr)**(const [std::string](triangle_8cpp#variable-string) & name, const [std::string](triangle_8cpp#variable-string) & defaultValue) const |
| [std::string](triangle_8cpp#variable-string) | **[getName](class_doxybook2_1_1_xml_1_1_element#function-getname)**() const |
| bool | **[hasText](class_doxybook2_1_1_xml_1_1_element#function-hastext)**() const |
| [std::string](triangle_8cpp#variable-string) | **[getText](class_doxybook2_1_1_xml_1_1_element#function-gettext)**() const |
| | **[operator bool](class_doxybook2_1_1_xml_1_1_element#function-operator-bool)**() const |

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

Updated on 2026-07-29 at 15:48:49 +0000
