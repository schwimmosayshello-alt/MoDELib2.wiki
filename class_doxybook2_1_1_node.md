---

![Diagram](images/class_doxybook2_1_1_node__coll__graph.jpg)
title: Doxybook2::Node

---

# Doxybook2::Node






`#include <Node.hpp>`

## Public Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[ClassReference](struct_doxybook2_1_1_node_1_1_class_reference)**  |
| struct | **[Data](struct_doxybook2_1_1_node_1_1_data)**  |
| struct | **[Location](struct_doxybook2_1_1_node_1_1_location)**  |
| struct | **[Param](struct_doxybook2_1_1_node_1_1_param)**  |
| struct | **[ParameterListItem](struct_doxybook2_1_1_node_1_1_parameter_list_item)**  |

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef std::list< [NodePtr](namespace_doxybook2#typedef-nodeptr) > | **[Children](class_doxybook2_1_1_node#typedef-children)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [ParameterListItem](struct_doxybook2_1_1_node_1_1_parameter_list_item) > | **[ParameterList](class_doxybook2_1_1_node#typedef-parameterlist)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [ClassReference](struct_doxybook2_1_1_node_1_1_class_reference) > | **[ClassReferences](class_doxybook2_1_1_node#typedef-classreferences)**  |
| typedef [std::vector](infinite_displacement_8m#function-vector)< [Param](struct_doxybook2_1_1_node_1_1_param) > | **[Params](class_doxybook2_1_1_node#typedef-params)**  |
| typedef std::unordered_map< [std::string](triangle_8cpp#variable-string), [Data](struct_doxybook2_1_1_node_1_1_data) > | **[ChildrenData](class_doxybook2_1_1_node#typedef-childrendata)**  |
| typedef std::tuple< [Data](struct_doxybook2_1_1_node_1_1_data), [ChildrenData](class_doxybook2_1_1_node#typedef-childrendata) > | **[LoadDataResult](class_doxybook2_1_1_node#typedef-loaddataresult)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [NodePtr](namespace_doxybook2#typedef-nodeptr) | **[parse](class_doxybook2_1_1_node#function-parse)**([NodeCacheMap](namespace_doxybook2#typedef-nodecachemap) & cache, const [std::string](triangle_8cpp#variable-string) & inputDir, const [std::string](triangle_8cpp#variable-string) & refid, bool isGroupOrFile) |
| [NodePtr](namespace_doxybook2#typedef-nodeptr) | **[parse](class_doxybook2_1_1_node#function-parse)**([NodeCacheMap](namespace_doxybook2#typedef-nodecachemap) & cache, const [std::string](triangle_8cpp#variable-string) & inputDir, const [NodePtr](namespace_doxybook2#typedef-nodeptr) & ptr, bool isGroupOrFile) |
| [NodePtr](namespace_doxybook2#typedef-nodeptr) | **[parse](class_doxybook2_1_1_node#function-parse)**([Xml::Element](class_doxybook2_1_1_xml_1_1_element) & memberdef, const [std::string](triangle_8cpp#variable-string) & refid) |
| | **[Node](class_doxybook2_1_1_node#function-node)**(const [std::string](triangle_8cpp#variable-string) & refid) |
| | **[~Node](class_doxybook2_1_1_node#function-~node)**() |
| [NodePtr](namespace_doxybook2#typedef-nodeptr) | **[find](class_doxybook2_1_1_node#function-find)**(const [std::string](triangle_8cpp#variable-string) & refid) const |
| [NodePtr](namespace_doxybook2#typedef-nodeptr) | **[findChild](class_doxybook2_1_1_node#function-findchild)**(const [std::string](triangle_8cpp#variable-string) & refid) const |
| bool | **[isStructured](class_doxybook2_1_1_node#function-isstructured)**() const |
| bool | **[isLanguage](class_doxybook2_1_1_node#function-islanguage)**() const |
| bool | **[isFileOrDir](class_doxybook2_1_1_node#function-isfileordir)**() const |
| [Kind](namespace_doxybook2#enum-kind) | **[getKind](class_doxybook2_1_1_node#function-getkind)**() const |
| [std::string](triangle_8cpp#variable-string) | **[getLanguage](class_doxybook2_1_1_node#function-getlanguage)**() const |
| [Type](namespace_doxybook2#enum-type) | **[getType](class_doxybook2_1_1_node#function-gettype)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getRefid](class_doxybook2_1_1_node#function-getrefid)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getQualifiedName](class_doxybook2_1_1_node#function-getqualifiedname)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getName](class_doxybook2_1_1_node#function-getname)**() const |
| const [Node](class_doxybook2_1_1_node) * | **[getParent](class_doxybook2_1_1_node#function-getparent)**() const |
| const [Node](class_doxybook2_1_1_node) * | **[getGroup](class_doxybook2_1_1_node#function-getgroup)**() const |
| bool | **[isEmpty](class_doxybook2_1_1_node#function-isempty)**() const |
| const [Children](class_doxybook2_1_1_node#typedef-children) & | **[getChildren](class_doxybook2_1_1_node#function-getchildren)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getXmlPath](class_doxybook2_1_1_node#function-getxmlpath)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getBrief](class_doxybook2_1_1_node#function-getbrief)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getSummary](class_doxybook2_1_1_node#function-getsummary)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getTitle](class_doxybook2_1_1_node#function-gettitle)**() const |
| [Visibility](namespace_doxybook2#enum-visibility) | **[getVisibility](class_doxybook2_1_1_node#function-getvisibility)**() const |
| [Virtual](namespace_doxybook2#enum-virtual) | **[getVirtual](class_doxybook2_1_1_node#function-getvirtual)**() const |
| const [ClassReferences](class_doxybook2_1_1_node#typedef-classreferences) & | **[getBaseClasses](class_doxybook2_1_1_node#function-getbaseclasses)**() const |
| const [ClassReferences](class_doxybook2_1_1_node#typedef-classreferences) & | **[getDerivedClasses](class_doxybook2_1_1_node#function-getderivedclasses)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getUrl](class_doxybook2_1_1_node#function-geturl)**() const |
| const [std::string](triangle_8cpp#variable-string) & | **[getAnchor](class_doxybook2_1_1_node#function-getanchor)**() const |
| void | **[finalize](class_doxybook2_1_1_node#function-finalize)**(const [Config](struct_doxybook2_1_1_config) & config, const [TextPrinter](class_doxybook2_1_1_text_printer) & plainPrinter, const [TextPrinter](class_doxybook2_1_1_text_printer) & markdownPrinter, const [NodeCacheMap](namespace_doxybook2#typedef-nodecachemap) & cache) |
| [LoadDataResult](class_doxybook2_1_1_node#typedef-loaddataresult) | **[loadData](class_doxybook2_1_1_node#function-loaddata)**(const [Config](struct_doxybook2_1_1_config) & config, const [TextPrinter](class_doxybook2_1_1_text_printer) & plainPrinter, const [TextPrinter](class_doxybook2_1_1_text_printer) & markdownPrinter, const [NodeCacheMap](namespace_doxybook2#typedef-nodecachemap) & cache) const |

## Friends

|                | Name           |
| -------------- | -------------- |
| class | **[Doxygen](class_doxybook2_1_1_node#friend-doxygen)**  |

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

Updated on 2026-07-29 at 15:38:56 +0000
