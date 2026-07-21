---
title: Doxybook2::XmlTextParser

---

# Doxybook2::XmlTextParser






`#include <XmlTextParser.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Node](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md)**  |

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::unique_ptr< [Tag](Classes/class_tag.md) > | **[TagPtr](Classes/class_doxybook2_1_1_xml_text_parser.md#typedef-tagptr)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [TagPtr](Classes/class_doxybook2_1_1_xml_text_parser.md#typedef-tagptr) > | **[Children](Classes/class_doxybook2_1_1_xml_text_parser.md#typedef-children)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [Node](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md) | **[parseParas](Classes/class_doxybook2_1_1_xml_text_parser.md#function-parseparas)**(const [Xml::Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) & element) |
| [Node](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md) | **[parsePara](Classes/class_doxybook2_1_1_xml_text_parser.md#function-parsepara)**(const [Xml::Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) & element) |
| [Node::Type](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md#enum-type) | **[strToType](Classes/class_doxybook2_1_1_xml_text_parser.md#function-strtotype)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str) |

## Public Types Documentation

### typedef TagPtr

```cpp
typedef std::unique_ptr<Tag> Doxybook2::XmlTextParser::TagPtr;
```


### typedef Children

```cpp
typedef std::vector<TagPtr> Doxybook2::XmlTextParser::Children;
```


## Public Functions Documentation

### function parseParas

```cpp
static Node parseParas(
    const Xml::Element & element
)
```


### function parsePara

```cpp
static Node parsePara(
    const Xml::Element & element
)
```


### function strToType

```cpp
static Node::Type strToType(
    const std::string & str
)
```


-------------------------------

Updated on 2026-07-21 at 19:07:55 +0000