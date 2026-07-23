---
title: Doxybook2::XmlTextParser::Node

---

# Doxybook2::XmlTextParser::Node






`#include <XmlTextParser.hpp>`

## Public Types

|                | Name           |
| -------------- | -------------- |
| enum class| **[Type](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md#enum-type)** { UNKNOWN = -1, TEXT = 0, PARA, PARAS, BOLD, EMPHASIS, STRIKE, HRULER, IMAGE, ULINK, REF, COMPUTEROUTPUT, LISTITEM, SIMPLESEC, ITEMIZEDLIST, VARIABLELIST, ORDEREDLIST, PARAMETERLIST, PARAMETERNAME, PARAMETERITEM, PARAMETERDESCRIPTION, PARAMETERNAMELIST, XREFSECT, XREFTITLE, XREFDESCRIPTION, PROGRAMLISTING, CODELINE, TERM, VARLISTENTRY, ANCHOR, SP, HIGHTLIGHT, SECT1, SECT2, SECT3, SECT4, SECT5, SECT6, TITLE, SUPERSCRIPT, NONBREAKSPACE, TABLE, TABLE_ROW, TABLE_CELL, VERBATIM, SQUO, NDASH, MDASH, LINEBREAK, ONLYFOR, FORMULA, BLOCKQUOTE} |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [Type](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md#enum-type) | **[type](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md#variable-type)**  |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [Node](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md) > | **[children](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md#variable-children)**  |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[data](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md#variable-data)**  |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[extra](Classes/struct_doxybook2_1_1_xml_text_parser_1_1_node.md#variable-extra)**  |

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

Updated on 2026-07-23 at 17:34:07 +0000