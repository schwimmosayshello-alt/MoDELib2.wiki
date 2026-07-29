---

![Diagram](images/class_doxybook2_1_1_xml__coll__graph.jpg)
title: Doxybook2::Xml

---

# Doxybook2::Xml






`#include <Xml.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Element](class_doxybook2_1_1_xml_1_1_element)**  |
| class | **[Node](class_doxybook2_1_1_xml_1_1_node)**  |

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::function< void([Element](class_doxybook2_1_1_xml_1_1_element) &)> | **[ElementCallback](class_doxybook2_1_1_xml#typedef-elementcallback)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Xml](class_doxybook2_1_1_xml#function-xml)**(const [std::string](triangle_8cpp#variable-string) & path) |
| | **[~Xml](class_doxybook2_1_1_xml#function-~xml)**() |
| [Element](class_doxybook2_1_1_xml_1_1_element) | **[firstChildElement](class_doxybook2_1_1_xml#function-firstchildelement)**(const [std::string](triangle_8cpp#variable-string) & name) const |
| const [std::string](triangle_8cpp#variable-string) & | **[getPath](class_doxybook2_1_1_xml#function-getpath)**() const |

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

Updated on 2026-07-29 at 15:47:13 +0000
