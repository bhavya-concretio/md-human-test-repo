# H1 Heading - Basic Markdown Rendering Test

## H2 Heading

### H3 Heading

#### H4 Heading

##### H5 Heading

###### H6 Heading

---

## Text Formatting

This is **bold text** and this is also __bold text__.

This is *italic text* and this is also _italic text_.

This is ***bold and italic*** text.

This is ~~strikethrough text~~.

---

## Inline Code

Here is some `inline code` in a sentence. You can also have `multiple code snippets` in the same paragraph.

---

## Code Blocks

### JavaScript

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}

const message = greet("World");
console.log(message);
```

### Python

```python
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

for i in range(10):
    print(f"F({i}) = {fibonacci(i)}")
```

### Plain Text

```
This is a plain code block
with multiple lines
and no syntax highlighting
```

---

## Lists

### Unordered Lists

- First item
- Second item
- Third item
  - Nested item 1
  - Nested item 2
    - Deeply nested item
- Fourth item

### Ordered Lists

1. First numbered item
2. Second numbered item
3. Third numbered item
   1. Nested numbered item
   2. Another nested item
      1. Deeply nested numbered item
4. Fourth numbered item

### Mixed Lists

1. First ordered item
   - Unordered sub-item
   - Another unordered sub-item
2. Second ordered item
   - Nested unordered list
     - Deep nesting

---

## Blockquotes

> This is a simple blockquote.
> It can span multiple lines.

> This is a blockquote
> 
> With a paragraph break inside it.

> ### Blockquote with heading
> 
> This blockquote contains:
> - A heading
> - A list
> - **Bold text** and `code`

> Nested blockquotes:
> > This is a nested blockquote
> > > Even deeper nesting

---

## Horizontal Rules

Above this line

---

Below this line

***

Another horizontal rule

___

Yet another style

---

## Task Lists / Checks

- [x] Completed task
- [ ] Incomplete task
- [x] Another completed task
- [ ] Another incomplete task
  - [x] Nested completed task
  - [ ] Nested incomplete task

---

## Spacing and Alignment Tests

This paragraph has normal spacing.

This paragraph should have proper spacing after the previous one.

**Bold text** followed by *italic text* followed by `code`.

Multiple     spaces    should    collapse    to    single    spaces.

Line breaks  
should be  
handled correctly.

---

## Formatting Accuracy Checks

- **Bold** should render correctly
- *Italic* should render correctly
- `Code` should render correctly
- ~~Strikethrough~~ should render correctly
- [Link](https://example.com) should render correctly
- ![Image](image.png) should render correctly

---

## Edge Cases

Empty line above:

Empty line below:

**Bold at start** of paragraph.

Paragraph ending with **bold**.

*Italic* in the middle of a sentence with `code` and **bold** all together.

