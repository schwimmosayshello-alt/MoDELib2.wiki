---
title: Doxybook2::Utils

---

# Doxybook2::Utils



## Namespaces

| Name           |
| -------------- |
| **[Doxybook2::Utils::Detail](namespace_doxybook2_1_1_utils_1_1_detail)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| template <typename... Args\> <br>[std::string](triangle_8cpp#variable-string) | **[join](namespace_doxybook2_1_1_utils#function-join)**(const Args &... args) |
| [std::string](triangle_8cpp#variable-string) | **[filename](namespace_doxybook2_1_1_utils#function-filename)**(const [std::string](triangle_8cpp#variable-string) & path) |
| [std::string](triangle_8cpp#variable-string) | **[escape](namespace_doxybook2_1_1_utils#function-escape)**([std::string](triangle_8cpp#variable-string) str) |
| [std::string](triangle_8cpp#variable-string) | **[title](namespace_doxybook2_1_1_utils#function-title)**([std::string](triangle_8cpp#variable-string) str) |
| [std::string](triangle_8cpp#variable-string) | **[toLower](namespace_doxybook2_1_1_utils#function-tolower)**([std::string](triangle_8cpp#variable-string) str) |
| [std::string](triangle_8cpp#variable-string) | **[safeAnchorId](namespace_doxybook2_1_1_utils#function-safeanchorid)**([std::string](triangle_8cpp#variable-string) str, bool replaceUnderscores) |
| [std::string](triangle_8cpp#variable-string) | **[namespaceToPackage](namespace_doxybook2_1_1_utils#function-namespacetopackage)**([std::string](triangle_8cpp#variable-string) str) |
| [std::string](triangle_8cpp#variable-string) | **[date](namespace_doxybook2_1_1_utils#function-date)**(const [std::string](triangle_8cpp#variable-string) & format) |
| [std::string](triangle_8cpp#variable-string) | **[stripNamespace](namespace_doxybook2_1_1_utils#function-stripnamespace)**(const [std::string](triangle_8cpp#variable-string) & format) |
| [std::string](triangle_8cpp#variable-string) | **[stripAnchor](namespace_doxybook2_1_1_utils#function-stripanchor)**(const [std::string](triangle_8cpp#variable-string) & str) |
| [std::string](triangle_8cpp#variable-string) | **[extractQualifiedNameFromFunctionDefinition](namespace_doxybook2_1_1_utils#function-extractqualifiednamefromfunctiondefinition)**(const [std::string](triangle_8cpp#variable-string) & str) |
| [std::vector](infinite_displacement_8m#function-vector)< [std::string](triangle_8cpp#variable-string) > | **[split](namespace_doxybook2_1_1_utils#function-split)**(const [std::string](triangle_8cpp#variable-string) & str, const [std::string](triangle_8cpp#variable-string) & delim) |
| void | **[createDirectory](namespace_doxybook2_1_1_utils#function-createdirectory)**(const [std::string](triangle_8cpp#variable-string) & path) |
| [std::string](triangle_8cpp#variable-string) | **[normalizeLanguage](namespace_doxybook2_1_1_utils#function-normalizelanguage)**(const [std::string](triangle_8cpp#variable-string) & language) |
| [std::string](triangle_8cpp#variable-string) | **[replaceNewline](namespace_doxybook2_1_1_utils#function-replacenewline)**([std::string](triangle_8cpp#variable-string) str) |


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

Updated on 2026-07-29 at 15:48:49 +0000