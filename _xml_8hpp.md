---
title: Doxybook/Xml.hpp

---

# Doxybook/Xml.hpp



## Namespaces

| Name           |
| -------------- |
| **[tinyxml2](Namespaces/namespacetinyxml2.md)**  |
| **[Doxybook2](Namespaces/namespace_doxybook2.md)**  |

## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Doxybook2::Xml](Classes/class_doxybook2_1_1_xml.md)**  |
| class | **[Doxybook2::Xml::Node](Classes/class_doxybook2_1_1_xml_1_1_node.md)**  |
| class | **[Doxybook2::Xml::Element](Classes/class_doxybook2_1_1_xml_1_1_element.md)**  |




## Source code

```cpp
#pragma once
#include <string>
#include <functional>
#include <memory>

namespace tinyxml2 {
    class XMLNode;
    class XMLElement;
    class XMLDocument;
}

namespace Doxybook2 {
    class Xml {
    public:
        class Element;

        typedef std::function<void(Element&)> ElementCallback;

        class Node {
        public:
            Node() = default;
            explicit Node(tinyxml2::XMLNode* ptr);
            ~Node() = default;

            Node nextSibling() const;
            Node firstChild() const;

            bool hasText() const;
            std::string getText() const;

            bool isElement() const;
            Element asElement() const;

            operator bool() const {
                return ptr != nullptr;
            }

        private:
            tinyxml2::XMLNode* ptr{nullptr};
        };

        class Element {
        public:
            Element() = default;
            explicit Element(tinyxml2::XMLElement* ptr);
            ~Element() = default;

            void allChildElements(const std::string& name, const ElementCallback& callback) const;
            Node asNode() const;
            Element nextSiblingElement() const;
            Node nextSibling() const;
            Element nextSiblingElement(const std::string& name) const;
            Node firstChild() const;
            Element firstChildElement() const;
            Element firstChildElement(const std::string& name) const;
            int getLine() const;
            const Xml& getDocument() const;

            std::string getAttr(const std::string& name) const;
            std::string getAttr(const std::string& name, const std::string& defaultValue) const;
            std::string getName() const;

            bool hasText() const;
            std::string getText() const;

            operator bool() const {
                return ptr != nullptr;
            }

        private:
            tinyxml2::XMLElement* ptr{nullptr};
        };

        explicit Xml(const std::string& path);
        ~Xml();

        Element firstChildElement(const std::string& name) const;

        const std::string& getPath() const {
            return path;
        }

    private:
        std::unique_ptr<tinyxml2::XMLDocument> doc;
        std::string path;
    };
}
```


-------------------------------

Updated on 2026-07-28 at 14:36:37 +0000
