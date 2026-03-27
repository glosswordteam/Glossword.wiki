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