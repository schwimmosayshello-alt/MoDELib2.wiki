---

![Diagram](images/class_doxybook2_1_1_xml_text_parser__coll__graph.jpg)
title: Doxybook2::XmlTextParser

---

# Doxybook2::XmlTextParser






`#include <XmlTextParser.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[Node](struct_doxybook2_1_1_xml_text_parser_1_1_node)**  |

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::unique_ptr< [Tag](class_tag) > | **[TagPtr](class_doxybook2_1_1_xml_text_parser#typedef-tagptr)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [TagPtr](class_doxybook2_1_1_xml_text_parser#typedef-tagptr) > | **[Children](class_doxybook2_1_1_xml_text_parser#typedef-children)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [Node](struct_doxybook2_1_1_xml_text_parser_1_1_node) | **[parseParas](class_doxybook2_1_1_xml_text_parser#function-parseparas)**(const [Xml::Element](class_doxybook2_1_1_xml_1_1_element) & element) |
| [Node](struct_doxybook2_1_1_xml_text_parser_1_1_node) | **[parsePara](class_doxybook2_1_1_xml_text_parser#function-parsepara)**(const [Xml::Element](class_doxybook2_1_1_xml_1_1_element) & element) |
| [Node::Type](struct_doxybook2_1_1_xml_text_parser_1_1_node#enum-type) | **[strToType](class_doxybook2_1_1_xml_text_parser#function-strtotype)**(const [std::string](triangle_8cpp#variable-string) & str) |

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

Updated on 2026-07-29 at 15:47:13 +0000
