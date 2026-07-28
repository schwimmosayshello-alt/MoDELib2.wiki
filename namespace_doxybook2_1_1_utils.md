---
title: Doxybook2::Utils

---

# Doxybook2::Utils



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2::Utils::Detail](Namespaces/namespace_doxybook2_1_1_utils_1_1_detail.md)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[std::string](Files/triangle_8cpp.md#variable-string) | **[join](Namespaces/namespace_doxybook2_1_1_utils.md#function-join)**(const Args &... args) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[filename](Namespaces/namespace_doxybook2_1_1_utils.md#function-filename)**(const [std::string](Files/triangle_8cpp.md#variable-string) & path) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[escape](Namespaces/namespace_doxybook2_1_1_utils.md#function-escape)**([std::string](Files/triangle_8cpp.md#variable-string) str) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[title](Namespaces/namespace_doxybook2_1_1_utils.md#function-title)**([std::string](Files/triangle_8cpp.md#variable-string) str) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[toLower](Namespaces/namespace_doxybook2_1_1_utils.md#function-tolower)**([std::string](Files/triangle_8cpp.md#variable-string) str) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[safeAnchorId](Namespaces/namespace_doxybook2_1_1_utils.md#function-safeanchorid)**([std::string](Files/triangle_8cpp.md#variable-string) str, bool replaceUnderscores) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[namespaceToPackage](Namespaces/namespace_doxybook2_1_1_utils.md#function-namespacetopackage)**([std::string](Files/triangle_8cpp.md#variable-string) str) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[date](Namespaces/namespace_doxybook2_1_1_utils.md#function-date)**(const [std::string](Files/triangle_8cpp.md#variable-string) & format) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[stripNamespace](Namespaces/namespace_doxybook2_1_1_utils.md#function-stripnamespace)**(const [std::string](Files/triangle_8cpp.md#variable-string) & format) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[stripAnchor](Namespaces/namespace_doxybook2_1_1_utils.md#function-stripanchor)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[extractQualifiedNameFromFunctionDefinition](Namespaces/namespace_doxybook2_1_1_utils.md#function-extractqualifiednamefromfunctiondefinition)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str) |
| [std::vector](Files/infinite_displacement_8m.md#function-vector)< [std::string](Files/triangle_8cpp.md#variable-string) > | **[split](Namespaces/namespace_doxybook2_1_1_utils.md#function-split)**(const [std::string](Files/triangle_8cpp.md#variable-string) & str, const [std::string](Files/triangle_8cpp.md#variable-string) & delim) |
| void | **[createDirectory](Namespaces/namespace_doxybook2_1_1_utils.md#function-createdirectory)**(const [std::string](Files/triangle_8cpp.md#variable-string) & path) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[normalizeLanguage](Namespaces/namespace_doxybook2_1_1_utils.md#function-normalizelanguage)**(const [std::string](Files/triangle_8cpp.md#variable-string) & language) |
| [std::string](Files/triangle_8cpp.md#variable-string) | **[replaceNewline](Namespaces/namespace_doxybook2_1_1_utils.md#function-replacenewline)**([std::string](Files/triangle_8cpp.md#variable-string) str) |


## Functions Documentation

### function join

```cpp
template <typename... Args>
inline std::string join(
    const Args &... args
)
```


### function filename

```cpp
inline std::string filename(
    const std::string & path
)
```


### function escape

```cpp
std::string escape(
    std::string str
)
```


### function title

```cpp
std::string title(
    std::string str
)
```


### function toLower

```cpp
std::string toLower(
    std::string str
)
```


### function safeAnchorId

```cpp
std::string safeAnchorId(
    std::string str,
    bool replaceUnderscores
)
```


### function namespaceToPackage

```cpp
std::string namespaceToPackage(
    std::string str
)
```


### function date

```cpp
std::string date(
    const std::string & format
)
```


### function stripNamespace

```cpp
std::string stripNamespace(
    const std::string & format
)
```


### function stripAnchor

```cpp
std::string stripAnchor(
    const std::string & str
)
```


### function extractQualifiedNameFromFunctionDefinition

```cpp
std::string extractQualifiedNameFromFunctionDefinition(
    const std::string & str
)
```


### function split

```cpp
std::vector< std::string > split(
    const std::string & str,
    const std::string & delim
)
```


### function createDirectory

```cpp
void createDirectory(
    const std::string & path
)
```


### function normalizeLanguage

```cpp
std::string normalizeLanguage(
    const std::string & language
)
```


### function replaceNewline

```cpp
std::string replaceNewline(
    std::string str
)
```






-------------------------------

Updated on 2026-07-28 at 14:46:04 +0000