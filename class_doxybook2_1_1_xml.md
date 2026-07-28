---
title: Doxybook2::Xml

---

# Doxybook2::Xml






`#include <Xml.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Element](Classes/class_doxybook2_1_1_xml_1_1_element.md)**  |
| class | **[Node](Classes/class_doxybook2_1_1_xml_1_1_node.md)**  |

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::function< void([Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) &)> | **[ElementCallback](Classes/class_doxybook2_1_1_xml.md#typedef-elementcallback)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Xml](Classes/class_doxybook2_1_1_xml.md#function-xml)**(const [std::string](Files/triangle_8cpp.md#variable-string) & path) |
| | **[~Xml](Classes/class_doxybook2_1_1_xml.md#function-~xml)**() |
| [Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) | **[firstChildElement](Classes/class_doxybook2_1_1_xml.md#function-firstchildelement)**(const [std::string](Files/triangle_8cpp.md#variable-string) & name) const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getPath](Classes/class_doxybook2_1_1_xml.md#function-getpath)**() const |

## Public Types Documentation

### typedef ElementCallback

```cpp
typedef std::function<void(Element&)> Doxybook2::Xml::ElementCallback;
```


## Public Functions Documentation

### function Xml

```cpp
explicit Xml(
    const std::string & path
)
```


### function ~Xml

```cpp
~Xml()
```


### function firstChildElement

```cpp
Element firstChildElement(
    const std::string & name
) const
```


### function getPath

```cpp
inline const std::string & getPath() const
```


-------------------------------

Updated on 2026-07-28 at 14:36:36 +0000