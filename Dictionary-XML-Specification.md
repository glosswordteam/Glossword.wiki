# Dictionary XML Specification

## Abstract

This document presents a specification for an XML file format to be used in Glossword dictionaries. The purpose of this format is to provide a simple method to describe dictionary data that is being exchanged among software tools.

## Status of this document

This is a working draft document and may be updated, replaced, or obsoleted by other documents at any time. Comments may be sent to <team@glossword.biz>.

# Details

## General rules

- The file is encoded in UTF-8 and starts with the declaration `<?xml version="1.0" encoding="UTF-8"?>`.
- Text content is enclosed in `<![CDATA[...]]>` sections, so HTML code can be used where the contents allow it.
- On import, the `<glossword>` root element may be omitted: a fragment that consists of `<line>` elements only is accepted.

## Elements

### Structural Elements

**`<glossword>`**

Glossword dictionary — The `<glossword>` element encloses all the other elements of the document.

- **Required attributes:** None
- **Optional attributes:** `version`
- **Contents:** One or more `<line>`.

---

**`<line>`**

One dictionary entry.

- **Required attributes:** None
- **Optional attributes:** None
- **Contents:** One `<term>`, one or more `<defn>`.

---

**`<term>`**

Dictionary term.

- **Required attributes:** None
- **Optional attributes:** `id`, `t1`, `t2`, `t3`, `uri`, `is_active`, `is_complete`, `date_created`, `date_modified`
- **Contents:** Text and zero or more `<stress>`.

---

**`<defn>`**

Dictionary definition.

- **Required attributes:** None
- **Optional attributes:** None
- **Contents:** Text and zero or more of the following elements: `<trsp>`, `<abbr>`, `<trns>`, `<usg>`, `<syn>`, `<antonym>`, `<see>`, `<src>`, `<address>`, `<phone>`, `<xref>`, `<stress>`.

An element is displayed only when the matching field is enabled in the dictionary settings. Regardless of the order in the file, the parts of a definition are displayed in the following order: `<trsp>`, `<abbr>`, `<trns>`, definition text, `<usg>`, `<address>`, `<phone>`, `<syn>`, `<antonym>`, `<see>`, `<src>`.

### Definition Elements

**`<trsp>`**

Phonetic transcription, the rule to pronounce. CSS-driven area with extended Unicode font support (such as Arial Unicode MS, Lucida Sans Unicode). Appears before `<abbr>` and `<trns>`. Zero or more.

- **Required attributes:** None
- **Optional attributes:** None
- **Contents:** Plain text.

**Example:**

```xml
<line>
	<term><![CDATA[Assembler Language]]></term>
	<defn>
		<trsp><![CDATA[ə'sɛmblə 'læŋgwɪʤ]]></trsp>
		<![CDATA[<p>The lowest-level programming language, in which a programmer writes instructions for the processor in a human-readable format.</p>]]>
		<see link="Assembler"><![CDATA[Assembler]]></see>
	</defn>
</line>
```

---

**`<abbr>`**

Abbreviation. CSS-driven area, which always shows before a definition and after `<trsp>`.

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

**`<usg>`**

Example phrase for a term usage. Zero, one or more.

- **Required attributes:** None
- **Optional attributes:** None
- **Contents:** Plain text.

**Example:**

```xml
<line>
	<term><![CDATA[block]]></term>
	<defn>
		<abbr lang="v.tr."><![CDATA[block on]]></abbr>
		<![CDATA[<p>To block, waiting for (something).</p>]]>
		<usg><![CDATA[Lunch is blocked on Phil's arrival.]]></usg>
	</defn>
</line>
```

---

**`<syn>`**

One synonym term for the current term.

- **Required attributes:** None
- **Optional attributes:** `link`, `text`
- **Contents:** Plain text.

---

**`<antonym>`**

One antonym term for the current term.

- **Required attributes:** None
- **Optional attributes:** `link`, `text`
- **Contents:** Plain text.

---

**`<see>`**

One term that is related to the current term.

- **Required attributes:** None
- **Optional attributes:** `link`, `text`
- **Contents:** Plain text.

---

**`<src>`**

The source of information for the definition. Can be a name, HTML code, e-mail address, etc.

- **Required attributes:** None
- **Optional attributes:** None
- **Contents:** Text.

---

**`<address>`**

Postal address.

- **Required attributes:** None
- **Optional attributes:** None
- **Contents:** Plain text.

---

**`<phone>`**

Phone number.

- **Required attributes:** None
- **Optional attributes:** None
- **Contents:** Plain text.

### Inline Elements

**`<xref>`**

Link to another term, works within the current dictionary. Used inside the definition text.

- **Required attributes:** `link`
- **Optional attributes:** None
- **Contents:** Plain text, without nested elements.

---

**`<stress>`**

Stress mark. Marks a stressed letter of a word. Used in `<term>` and `<defn>`.

- **Required attributes:** None
- **Optional attributes:** None
- **Contents:** Plain text, usually one letter.

**Example:**

```xml
t<stress>e</stress>l<stress>e</stress>fone
```

is converted into:

```html
t<span class="stress">e</span>l<span class="stress">e</span>fone
```

The look of a stressed letter is defined by the `.stress` class of the visual theme. The default themes highlight it with color.

## Attributes

### Optional and required attributes

**`version`**

Glossword version. Optional.

Value description:
 Version of Glossword that created the file. Added on export, not used on import.

Used in:
 `<glossword>`

---

**`lang`**

Label for a text: a language name, a part of speech, or anything else. Optional.

Value description:
 Either an abbreviation code or any text.

- A three-digit code of an entry from the Abbreviations list, for example `001`. It is displayed as the short form of the abbreviation, with the long form as a tooltip. The **Display long abbreviation form** dictionary setting swaps the two forms.
- Any other value is displayed as is.

Examples:

```xml
<abbr lang="v.tr."><![CDATA[to beat]]></abbr>
<abbr lang="playing time"><![CDATA[00:32:01]]></abbr>
<trns lang="Sw."><![CDATA[fabriker]]></trns>
```

renders as:

***v.tr.*** to beat

***playing time*** 00:32:01

***Sw.*** fabriker

where:

- v.tr. — transitive verb
- Sw. — Swedish

Used in:
 `<abbr>`, `<trns>`

---

**`link`**

Hyperlink to a term. Optional for `<see>`, `<syn>` and `<antonym>`, required for `<xref>`.

Value description:
 - In `<see>`, `<syn>` and `<antonym>`, a non-empty value turns the element into a link. The link target is the element text, not the attribute value. On export, the value is the element text without HTML tags. Text that contains an address such as `http://` is never turned into a link.
 - In `<xref>`, the value is the term to link to. The element text is the link text.

```xml
<line>
	<term><![CDATA[NTSC Format]]></term>
	<defn>
		<![CDATA[A color television format having 525 scan lines (rows) of resolution at thirty frames per second (30 Hz). Found in American and Japanese DVD, VHS video, television and video games. 29.97 fps.]]>
		<see link="NTSC"><![CDATA[NTSC]]></see>
		<see link="PAL format"><![CDATA[PAL format]]></see>
		<see><![CDATA[<a href="http://">external link</a>]]></see>
	</defn>
</line>
```

```xml
<defn>
...which produces extensions like
<xref link="tar.gz">.tar.gz</xref>,
<xref link="tar.Z">.tar.Z</xref>, and
<xref link="tgz">.tgz</xref>.
</defn>
```

Used in:
 `<see>`, `<syn>`, `<antonym>`, `<xref>`

---

**`text`**

Additional text. Optional.

Value description:
 Text displayed after the term name, outside of the link.

```xml
<see link="NTSC" text="(television)"><![CDATA[NTSC]]></see>
```

Used in:
 `<see>`, `<syn>`, `<antonym>`

---

**`t1`**, **`t2`**, **`t3`**

Alphabetic order. Optional.

Value description:
 The first, the second and the third letter of the term, used to construct the alphabetic navigation. Each value is one letter. A missing value is taken from the term converted to uppercase.

```xml
<term t1="E" t2="X" t3="A"><![CDATA[Example]]></term>
```

Constructs navigation as follows:

E ==> EX ==> EXA ==> Example

Used in:
 `<term>`

---

**`uri`**

Uniform Resource Identifier (URI). Optional.

Value description:
 Used to construct links to the term when the **Alphanumeric** (`&id=term-123`) link mode is enabled. Characters other than `A`–`Z`, `a`–`z`, `0`–`9`, `_` and `-` are replaced with `-`. A missing value is built from the Term ID and the transliterated term, for example `123-example`.

Used in:
 `<term>`

---

**`id`**

Term ID. Optional.

Value description:
 A positive integer, primarily used for import. Characters other than digits are removed. A missing value is replaced with the next available ID. A term with the same Term ID is overwritten, except when the import checks for existing terms without the overwrite option: then the imported term is skipped.

Used in:
 `<term>`

---

**`is_active`**

Term status. Optional.

Value description:
 `1` — the term is published, `0` — the term is hidden. Default is `1`. When the **Publish imported terms** import option is off, every term is imported as hidden.

Used in:
 `<term>`

---

**`is_complete`**

Term completeness. Optional.

Value description:
 `1` — the term is complete, `0` — the term is incomplete. Default is `1`.

Used in:
 `<term>`

---

**`date_created`**, **`date_modified`**

Term creation and modification dates. Optional.

Value description:
 Unix timestamp in seconds, GMT. Default is the import time.

Used in:
 `<term>`

---

# Sample documents

## Inuit-English dictionary

```xml
<?xml version="1.0" encoding="UTF-8"?>
<glossword>
<line>
	<term><![CDATA[pingasuyortok]]></term>
	<defn><![CDATA[]]>
		<abbr lang="Okk."><![CDATA[]]></abbr>
		<trns><![CDATA[six]]></trns>
	</defn>
</line>
</glossword>
```
