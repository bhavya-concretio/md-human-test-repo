# Invalid Markdown Test

This document contains intentionally broken markdown to test error handling and robustness.

## Broken Tables

### Missing Separator Row

| Header 1 | Header 2 |
| Cell 1   | Cell 2   |

### Inconsistent Column Count

| Col 1 | Col 2 | Col 3 |
|-------|------|
| Data  | Data |

### Missing Closing Pipe

| Header 1 | Header 2
|----------|----------
| Cell 1   | Cell 2   |

### Extra Pipes

| Header 1 | Header 2 | |
|----------|----------|-|
| Cell 1   | Cell 2   | |

---

## Unclosed Code Blocks

### Missing Closing Fence

```javascript
function test() {
    return "This code block is never closed

### Wrong Language Tag

```invalidlanguage
This should still render somehow
```

### Mixed Fence Types

```
```python
This has mixed fences
```

---

## Invalid Diagram Syntax

### Broken Flowchart

```mermaid
flowchart TD
    A[Start --> B[End
```

### Missing Arrow

```mermaid
sequenceDiagram
    participant A
    participant B
    A B
```

### Incomplete Sequence Diagram

```mermaid
sequenceDiagram
    participant A
    A->
```

---

## Malformed Lists

### Inconsistent Indentation

- Item 1
  - Nested item
- Item 2
    - Wrong indentation
- Item 3

### Mixed List Types

1. First item
- Second item
2. Third item

### Unclosed List

- Item 1
- Item 2
- Item 3
  - Nested
    - Deep nested

---

## Broken Links

### Missing URL

[Link text]()

### Missing Text

[](https://example.com)

### Unclosed Link

[Link text](https://example.com

### Malformed Image

![Alt text](broken path with spaces.png)

---

## Invalid Headers

### Too Many Hashes

####### Invalid Header

### No Space After Hash

#Invalid Header

### Mixed Hashes

## Header with # in text

---

## Broken Blockquotes

### Unclosed Quote

> This is a blockquote
> That never ends properly

### Nested Issues

> Outer quote
>> Nested quote
> Back to outer
>>> Too deep

---

## Special Character Issues

### Unescaped Pipes in Text

This text has | pipes | that might | break | tables

### Unescaped Backticks

This has `code` and ``double backticks`` and ```triple backticks``` in text

### Unmatched Brackets

[Link with [nested brackets](https://example.com)

---

## Expected Behavior

- [ ] No crash when rendering invalid markdown
- [ ] Helpful error messages displayed
- [ ] Partial rendering where possible
- [ ] Graceful degradation
- [ ] Editor remains functional
- [ ] Can edit and fix invalid syntax
- [ ] Error indicators are visible
- [ ] Performance not significantly impacted

---

## Edge Cases

### Empty Document

### Only Whitespace

    

### Only Special Characters

```
| | | | |
```

### Mixed Valid and Invalid

This is **valid** markdown.

| But this table | is broken |
|----------------|----------|
| Missing row separator

This is also **valid**.

```mermaid
flowchart TD
    A[Valid] --> B[Invalid
```

More **valid** content.

