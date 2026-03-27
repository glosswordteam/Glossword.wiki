# Dictionary XML Specification

## Abstract

This document presents a specification for an XML-file format to be used in Glossword dictionaries. The purpose of this format is to provide a simple method to describe dictionary data that is being exchanged among software tools.

## Status of this document

This is a working draft document and may be updated, replaced, or obsoleted by other documents at any time. Comments may be sent to <team@glossword.biz>.

# Details

## Elements

### Structural Elements

**`<glossword>`**

Glossword dictionary — The `<glossword>` element encloses all the other elements of the document.

- **Required attributes:** None  
- **Optional attributes:** None  
- **Contents:** One or more `<line>`

---

**`<line>`**

One dictionary entry.

- **Required attributes:** None  
- **Optional attributes:** None  
- **Contents:** One `<term>`, one or more `<defn>`.

### Inline Elements

**`<term>`**

Dictionary term.

- **Required attributes:** None  
- **Optional attributes:** None  
- **Contents:** Text.

---

**`<defn>`**

Dictionary definition.

- **Required attributes:** None  
- **Optional attributes:** None  
- **Contents:** Text and zero or more of the following elements: `<abbr>`, `<trns>`, `<see>`, `<syn>`, `<src>`, `<xref>`.

---

**`<abbr>`**

Abbreviation. CSS-driven area, which always shows before a definition.

- **Required attributes:** None  
- **Optional attributes:** `lang`  
- **Contents:** Plain text.

---

**`<trns>`**

Translation variant. CSS-driven area, which always shows before a definition and after `<abbr>`.

- **Required attributes:** None  
- **Optional attributes:** `lang`  
- **Contents:** Plain text.

---