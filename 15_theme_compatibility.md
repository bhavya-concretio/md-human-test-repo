# Theme Compatibility Test

This document tests how markdown content renders in both dark and light themes.

## Tables

### Simple Table

| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Data 1   | Data 2   | Data 3   |
| Data 4   | Data 5   | Data 6   |

### Table with Code

| Function | Code | Description |
|----------|------|-------------|
| Sort | `array.sort()` | Sorts array |
| Filter | `array.filter()` | Filters array |
| Map | `array.map()` | Transforms array |

### Table with Links

| Resource | Link | Type |
|----------|------|------|
| Docs | [MDN](https://developer.mozilla.org) | External |
| Tutorial | [JavaScript.info](https://javascript.info) | External |

---

## Diagrams

### Flowchart

```mermaid
flowchart TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action]
    B -->|No| D[Alternative]
    C --> E[End]
    D --> E
```

### Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server
    A->>B: Request
    B-->>A: Response
```

### Class Diagram

```mermaid
classDiagram
    class Animal {
        +String name
        +eat()
    }
    class Dog {
        +bark()
    }
    Animal <|-- Dog
```

---

## Charts

### Pie Chart

```mermaid
pie title Sales by Region
    "North America" : 42.5
    "Europe" : 28.3
    "Asia Pacific" : 18.7
    "Other" : 10.5
```

### Gantt Chart

```mermaid
gantt
    title Project Timeline
    dateFormat  YYYY-MM-DD
    section Phase 1
    Task 1 :done, task1, 2024-01-01, 2024-01-10
    Task 2 :active, task2, 2024-01-11, 2024-01-20
    section Phase 2
    Task 3 :task3, 2024-01-21, 2024-01-30
```

---

## Code Blocks

### JavaScript

```javascript
function example() {
    const message = "Hello, World!";
    console.log(message);
    return message;
}
```

### Python

```python
def example():
    message = "Hello, World!"
    print(message)
    return message
```

### CSS

```css
.example {
    color: #333;
    background: #fff;
    padding: 10px;
}
```

---

## Text Formatting

**Bold text** should be clearly visible.

*Italic text* should be readable.

`Inline code` should stand out.

~~Strikethrough text~~ should be visible.

---

## Links and Images

[External Link](https://example.com)

[Internal Link](./01_basic_markdown.md)

![Placeholder Image](https://via.placeholder.com/300x200)

---

## Blockquotes

> This is a blockquote.
> It should have sufficient contrast.
> 
> Multiple paragraphs in blockquote.

---

## Lists

- Unordered list item 1
- Unordered list item 2
  - Nested item
  - Another nested item

1. Ordered list item 1
2. Ordered list item 2
   1. Nested numbered item
   2. Another nested item

- [x] Checked task
- [ ] Unchecked task

---

## Dark Theme Checks

- [ ] Text has sufficient contrast
- [ ] Code blocks are readable
- [ ] Tables have visible borders
- [ ] Table headers are distinguishable
- [ ] Diagrams are visible
- [ ] Chart colors are distinguishable
- [ ] Links are visible and distinguishable
- [ ] Blockquotes have visible borders/background
- [ ] Icons are visible
- [ ] No white text on white background
- [ ] No black text on black background

---

## Light Theme Checks

- [ ] Text has sufficient contrast
- [ ] Code blocks are readable
- [ ] Tables have visible borders
- [ ] Table headers are distinguishable
- [ ] Diagrams are visible
- [ ] Chart colors are distinguishable
- [ ] Links are visible and distinguishable
- [ ] Blockquotes have visible borders/background
- [ ] Icons are visible
- [ ] No light text on light background
- [ ] No dark text on dark background

---

## Theme Switching Tests

1. **Switch from Light to Dark**
   - Open document in light theme
   - Switch to dark theme
   - Verify all content is readable
   - Verify no rendering issues

2. **Switch from Dark to Light**
   - Open document in dark theme
   - Switch to light theme
   - Verify all content is readable
   - Verify no rendering issues

3. **Multiple Switches**
   - Switch themes multiple times
   - Verify consistent rendering
   - Verify no performance issues

---

## Contrast Validation

### Text Contrast

Regular text should have WCAG AA contrast ratio (4.5:1 for normal text, 3:1 for large text).

### Code Contrast

Code blocks should have sufficient contrast for readability.

### Table Contrast

Table borders and cell backgrounds should provide clear separation.

---

## Icon Visibility

Toolbar icons, diagram icons, and other UI elements should be visible in both themes.

- [ ] Toolbar icons visible in dark theme
- [ ] Toolbar icons visible in light theme
- [ ] Diagram icons visible in both themes
- [ ] Status icons visible in both themes

