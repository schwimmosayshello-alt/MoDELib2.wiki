---
title: Doxybook2::Node

---

# Doxybook2::Node






`#include <Node.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[ClassReference](Classes/struct_doxybook2_1_1_node_1_1_class_reference.md)**  |
| struct | **[Data](Classes/struct_doxybook2_1_1_node_1_1_data.md)**  |
| struct | **[Location](Classes/struct_doxybook2_1_1_node_1_1_location.md)**  |
| struct | **[Param](Classes/struct_doxybook2_1_1_node_1_1_param.md)**  |
| struct | **[ParameterListItem](Classes/struct_doxybook2_1_1_node_1_1_parameter_list_item.md)**  |

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::list< [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) > | **[Children](Classes/class_doxybook2_1_1_node.md#typedef-children)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [ParameterListItem](Classes/struct_doxybook2_1_1_node_1_1_parameter_list_item.md) > | **[ParameterList](Classes/class_doxybook2_1_1_node.md#typedef-parameterlist)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [ClassReference](Classes/struct_doxybook2_1_1_node_1_1_class_reference.md) > | **[ClassReferences](Classes/class_doxybook2_1_1_node.md#typedef-classreferences)**  |
| typedef [std::vector](Files/infinite_displacement_8m.md#function-vector)< [Param](Classes/struct_doxybook2_1_1_node_1_1_param.md) > | **[Params](Classes/class_doxybook2_1_1_node.md#typedef-params)**  |
| typedef std::unordered_map< [std::string](Files/triangle_8cpp.md#variable-string), [Data](Classes/struct_doxybook2_1_1_node_1_1_data.md) > | **[ChildrenData](Classes/class_doxybook2_1_1_node.md#typedef-childrendata)**  |
| typedef std::tuple< [Data](Classes/struct_doxybook2_1_1_node_1_1_data.md), [ChildrenData](Classes/class_doxybook2_1_1_node.md#typedef-childrendata) > | **[LoadDataResult](Classes/class_doxybook2_1_1_node.md#typedef-loaddataresult)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) | **[parse](Classes/class_doxybook2_1_1_node.md#function-parse)**([NodeCacheMap](Namespaces/namespace_doxybook2.md#typedef-nodecachemap) & cache, const [std::string](Files/triangle_8cpp.md#variable-string) & inputDir, const [std::string](Files/triangle_8cpp.md#variable-string) & refid, bool isGroupOrFile) |
| [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) | **[parse](Classes/class_doxybook2_1_1_node.md#function-parse)**([NodeCacheMap](Namespaces/namespace_doxybook2.md#typedef-nodecachemap) & cache, const [std::string](Files/triangle_8cpp.md#variable-string) & inputDir, const [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) & ptr, bool isGroupOrFile) |
| [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) | **[parse](Classes/class_doxybook2_1_1_node.md#function-parse)**([Xml::Element](Classes/class_doxybook2_1_1_xml_1_1_element.md) & memberdef, const [std::string](Files/triangle_8cpp.md#variable-string) & refid) |
| | **[Node](Classes/class_doxybook2_1_1_node.md#function-node)**(const [std::string](Files/triangle_8cpp.md#variable-string) & refid) |
| | **[~Node](Classes/class_doxybook2_1_1_node.md#function-~node)**() |
| [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) | **[find](Classes/class_doxybook2_1_1_node.md#function-find)**(const [std::string](Files/triangle_8cpp.md#variable-string) & refid) const |
| [NodePtr](Namespaces/namespace_doxybook2.md#typedef-nodeptr) | **[findChild](Classes/class_doxybook2_1_1_node.md#function-findchild)**(const [std::string](Files/triangle_8cpp.md#variable-string) & refid) const |
| bool | **[isStructured](Classes/class_doxybook2_1_1_node.md#function-isstructured)**() const |
| bool | **[isLanguage](Classes/class_doxybook2_1_1_node.md#function-islanguage)**() const |
| bool | **[isFileOrDir](Classes/class_doxybook2_1_1_node.md#function-isfileordir)**() const |
| [Kind](Namespaces/namespace_doxybook2.md#enum-kind) | **[getKind](Classes/class_doxybook2_1_1_node.md#function-getkind)**() const |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[getLanguage](Classes/class_doxybook2_1_1_node.md#function-getlanguage)**() const |
| [Type](Namespaces/namespace_doxybook2.md#enum-type) | **[getType](Classes/class_doxybook2_1_1_node.md#function-gettype)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getRefid](Classes/class_doxybook2_1_1_node.md#function-getrefid)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getQualifiedName](Classes/class_doxybook2_1_1_node.md#function-getqualifiedname)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getName](Classes/class_doxybook2_1_1_node.md#function-getname)**() const |
| const [Node](Classes/class_doxybook2_1_1_node.md) * | **[getParent](Classes/class_doxybook2_1_1_node.md#function-getparent)**() const |
| const [Node](Classes/class_doxybook2_1_1_node.md) * | **[getGroup](Classes/class_doxybook2_1_1_node.md#function-getgroup)**() const |
| bool | **[isEmpty](Classes/class_doxybook2_1_1_node.md#function-isempty)**() const |
| const [Children](Classes/class_doxybook2_1_1_node.md#typedef-children) & | **[getChildren](Classes/class_doxybook2_1_1_node.md#function-getchildren)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getXmlPath](Classes/class_doxybook2_1_1_node.md#function-getxmlpath)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getBrief](Classes/class_doxybook2_1_1_node.md#function-getbrief)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getSummary](Classes/class_doxybook2_1_1_node.md#function-getsummary)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getTitle](Classes/class_doxybook2_1_1_node.md#function-gettitle)**() const |
| [Visibility](Namespaces/namespace_doxybook2.md#enum-visibility) | **[getVisibility](Classes/class_doxybook2_1_1_node.md#function-getvisibility)**() const |
| [Virtual](Namespaces/namespace_doxybook2.md#enum-virtual) | **[getVirtual](Classes/class_doxybook2_1_1_node.md#function-getvirtual)**() const |
| const [ClassReferences](Classes/class_doxybook2_1_1_node.md#typedef-classreferences) & | **[getBaseClasses](Classes/class_doxybook2_1_1_node.md#function-getbaseclasses)**() const |
| const [ClassReferences](Classes/class_doxybook2_1_1_node.md#typedef-classreferences) & | **[getDerivedClasses](Classes/class_doxybook2_1_1_node.md#function-getderivedclasses)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getUrl](Classes/class_doxybook2_1_1_node.md#function-geturl)**() const |
| const [std::string](Files/triangle_8cpp.md#variable-string) & | **[getAnchor](Classes/class_doxybook2_1_1_node.md#function-getanchor)**() const |
| void | **[finalize](Classes/class_doxybook2_1_1_node.md#function-finalize)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, const [TextPrinter](Classes/class_doxybook2_1_1_text_printer.md) & plainPrinter, const [TextPrinter](Classes/class_doxybook2_1_1_text_printer.md) & markdownPrinter, const [NodeCacheMap](Namespaces/namespace_doxybook2.md#typedef-nodecachemap) & cache) |
| [LoadDataResult](Classes/class_doxybook2_1_1_node.md#typedef-loaddataresult) | **[loadData](Classes/class_doxybook2_1_1_node.md#function-loaddata)**(const [Config](Classes/struct_doxybook2_1_1_config.md) & config, const [TextPrinter](Classes/class_doxybook2_1_1_text_printer.md) & plainPrinter, const [TextPrinter](Classes/class_doxybook2_1_1_text_printer.md) & markdownPrinter, const [NodeCacheMap](Namespaces/namespace_doxybook2.md#typedef-nodecachemap) & cache) const |

## Friends

|                | Name           |
| -------------- | -------------- |
| class | **[Doxygen](Classes/class_doxybook2_1_1_node.md#friend-doxygen)**  |

## Public Types Documentation

### typedef Children

```cpp
typedef std::list<NodePtr> Doxybook2::Node::Children;
```


### typedef ParameterList

```cpp
typedef std::vector<ParameterListItem> Doxybook2::Node::ParameterList;
```


### typedef ClassReferences

```cpp
typedef std::vector<ClassReference> Doxybook2::Node::ClassReferences;
```


### typedef Params

```cpp
typedef std::vector<Param> Doxybook2::Node::Params;
```


### typedef ChildrenData

```cpp
typedef std::unordered_map<std::string, Data> Doxybook2::Node::ChildrenData;
```


### typedef LoadDataResult

```cpp
typedef std::tuple<Data, ChildrenData> Doxybook2::Node::LoadDataResult;
```


## Public Functions Documentation

### function parse

```cpp
static NodePtr parse(
    NodeCacheMap & cache,
    const std::string & inputDir,
    const std::string & refid,
    bool isGroupOrFile
)
```


### function parse

```cpp
static NodePtr parse(
    NodeCacheMap & cache,
    const std::string & inputDir,
    const NodePtr & ptr,
    bool isGroupOrFile
)
```


### function parse

```cpp
static NodePtr parse(
    Xml::Element & memberdef,
    const std::string & refid
)
```


### function Node

```cpp
explicit Node(
    const std::string & refid
)
```


### function ~Node

```cpp
~Node()
```


### function find

```cpp
NodePtr find(
    const std::string & refid
) const
```


### function findChild

```cpp
NodePtr findChild(
    const std::string & refid
) const
```


### function isStructured

```cpp
inline bool isStructured() const
```


### function isLanguage

```cpp
inline bool isLanguage() const
```


### function isFileOrDir

```cpp
inline bool isFileOrDir() const
```


### function getKind

```cpp
inline Kind getKind() const
```


### function getLanguage

```cpp
inline std::string getLanguage() const
```


### function getType

```cpp
inline Type getType() const
```


### function getRefid

```cpp
inline const std::string & getRefid() const
```


### function getQualifiedName

```cpp
inline const std::string & getQualifiedName() const
```


### function getName

```cpp
inline const std::string & getName() const
```


### function getParent

```cpp
inline const Node * getParent() const
```


### function getGroup

```cpp
inline const Node * getGroup() const
```


### function isEmpty

```cpp
inline bool isEmpty() const
```


### function getChildren

```cpp
inline const Children & getChildren() const
```


### function getXmlPath

```cpp
inline const std::string & getXmlPath() const
```


### function getBrief

```cpp
inline const std::string & getBrief() const
```


### function getSummary

```cpp
inline const std::string & getSummary() const
```


### function getTitle

```cpp
inline const std::string & getTitle() const
```


### function getVisibility

```cpp
inline Visibility getVisibility() const
```


### function getVirtual

```cpp
inline Virtual getVirtual() const
```


### function getBaseClasses

```cpp
inline const ClassReferences & getBaseClasses() const
```


### function getDerivedClasses

```cpp
inline const ClassReferences & getDerivedClasses() const
```


### function getUrl

```cpp
inline const std::string & getUrl() const
```


### function getAnchor

```cpp
inline const std::string & getAnchor() const
```


### function finalize

```cpp
void finalize(
    const Config & config,
    const TextPrinter & plainPrinter,
    const TextPrinter & markdownPrinter,
    const NodeCacheMap & cache
)
```


### function loadData

```cpp
LoadDataResult loadData(
    const Config & config,
    const TextPrinter & plainPrinter,
    const TextPrinter & markdownPrinter,
    const NodeCacheMap & cache
) const
```


## Friends

### friend Doxygen

```cpp
friend class Doxygen(
    Doxygen 
);
```


-------------------------------

Updated on 2026-07-21 at 18:38:11 +0000