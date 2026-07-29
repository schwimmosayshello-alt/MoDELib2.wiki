---

![Diagram](images/struct_doxybook2_1_1_xml_text_parser_1_1_node__coll__graph.jpg)
title: Doxybook2::XmlTextParser::Node

---

# Doxybook2::XmlTextParser::Node






`#include <XmlTextParser.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[Type](struct_doxybook2_1_1_xml_text_parser_1_1_node#enum-type)** { UNKNOWN = -1, TEXT = 0, PARA, PARAS, BOLD, EMPHASIS, STRIKE, HRULER, IMAGE, ULINK, REF, COMPUTEROUTPUT, LISTITEM, SIMPLESEC, ITEMIZEDLIST, VARIABLELIST, ORDEREDLIST, PARAMETERLIST, PARAMETERNAME, PARAMETERITEM, PARAMETERDESCRIPTION, PARAMETERNAMELIST, XREFSECT, XREFTITLE, XREFDESCRIPTION, PROGRAMLISTING, CODELINE, TERM, VARLISTENTRY, ANCHOR, SP, HIGHTLIGHT, SECT1, SECT2, SECT3, SECT4, SECT5, SECT6, TITLE, SUPERSCRIPT, NONBREAKSPACE, TABLE, TABLE_ROW, TABLE_CELL, VERBATIM, SQUO, NDASH, MDASH, LINEBREAK, ONLYFOR, FORMULA, BLOCKQUOTE} |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [Type](struct_doxybook2_1_1_xml_text_parser_1_1_node#enum-type) | **[type](struct_doxybook2_1_1_xml_text_parser_1_1_node#variable-type)**  |
| [std::vector](infinite_displacement_8m#function-vector)< [Node](struct_doxybook2_1_1_xml_text_parser_1_1_node) > | **[children](struct_doxybook2_1_1_xml_text_parser_1_1_node#variable-children)**  |
| [std::string](triangle_8cpp#variable-string) | **[data](struct_doxybook2_1_1_xml_text_parser_1_1_node#variable-data)**  |
| [std::string](triangle_8cpp#variable-string) | **[extra](struct_doxybook2_1_1_xml_text_parser_1_1_node#variable-extra)**  |

## Public Types Documentation

### enum Type

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| UNKNOWN | -1|   |
| TEXT | 0|   |
| PARA | |   |
| PARAS | |   |
| BOLD | |   |
| EMPHASIS | |   |
| STRIKE | |   |
| HRULER | |   |
| IMAGE | |   |
| ULINK | |   |
| REF | |   |
| COMPUTEROUTPUT | |   |
| LISTITEM | |   |
| SIMPLESEC | |   |
| ITEMIZEDLIST | |   |
| VARIABLELIST | |   |
| ORDEREDLIST | |   |
| PARAMETERLIST | |   |
| PARAMETERNAME | |   |
| PARAMETERITEM | |   |
| PARAMETERDESCRIPTION | |   |
| PARAMETERNAMELIST | |   |
| XREFSECT | |   |
| XREFTITLE | |   |
| XREFDESCRIPTION | |   |
| PROGRAMLISTING | |   |
| CODELINE | |   |
| TERM | |   |
| VARLISTENTRY | |   |
| ANCHOR | |   |
| SP | |   |
| HIGHTLIGHT | |   |
| SECT1 | |   |
| SECT2 | |   |
| SECT3 | |   |
| SECT4 | |   |
| SECT5 | |   |
| SECT6 | |   |
| TITLE | |   |
| SUPERSCRIPT | |   |
| NONBREAKSPACE | |   |
| TABLE | |   |
| TABLE_ROW | |   |
| TABLE_CELL | |   |
| VERBATIM | |   |
| SQUO | |   |
| NDASH | |   |
| MDASH | |   |
| LINEBREAK | |   |
| ONLYFOR | |   |
| FORMULA | |   |
| BLOCKQUOTE | |   |




## Public Attributes Documentation

### variable type

```cpp
Type type {Type::UNKNOWN};
```


### variable children

```cpp
std::vector< Node > children;
```


### variable data

```cpp
std::string data;
```


### variable extra

```cpp
std::string extra;
```


-------------------------------

Updated on 2026-07-29 at 15:38:56 +0000
