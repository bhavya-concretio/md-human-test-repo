# Toolbar Interaction Test

This document is designed for testing toolbar interactions in the markdown editor.

## Editable Content Section

The content below should be editable using the toolbar buttons.

---

### Text Formatting Tests

**Bold Text** - Use bold button to make text bold.

*Italic Text* - Use italic button to make text italic.

***Bold and Italic*** - Combine formatting.

`Inline Code` - Use code button for inline code.

~~Strikethrough~~ - Use strikethrough button.

---

### Headings Test

# H1 Heading - Use heading button to create headings

## H2 Heading

### H3 Heading

#### H4 Heading

---

### Lists Test

- Unordered list item 1
- Unordered list item 2
- Unordered list item 3

1. Ordered list item 1
2. Ordered list item 2
3. Ordered list item 3

- [ ] Unchecked task
- [x] Checked task

---

### Links and Images Test

[Link Text](https://example.com)

![Image Alt Text](https://via.placeholder.com/150)

---

### Tables Test

| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Data 1   | Data 2   | Data 3   |
| Data 4   | Data 5   | Data 6   |

---

### Blockquotes Test

> This is a blockquote.
> It can span multiple lines.

---

### Code Blocks Test

```javascript
function example() {
    return "Hello, World!";
}
```

---

## Manual Toolbar Actions to Test

### Formatting Buttons

1. **Bold Button**
   - Select text and click bold button
   - Verify text becomes bold
   - Click again to remove bold

2. **Italic Button**
   - Select text and click italic button
   - Verify text becomes italic
   - Click again to remove italic

3. **Code Button**
   - Select text and click code button
   - Verify text becomes inline code
   - Click again to remove code formatting

4. **Heading Buttons**
   - Place cursor in a line
   - Click H1, H2, H3 buttons
   - Verify heading levels change correctly

5. **List Buttons**
   - Select multiple lines
   - Click unordered list button
   - Verify bullets are added
   - Click ordered list button
   - Verify numbers are added

6. **Link Button**
   - Select text
   - Click link button
   - Enter URL
   - Verify link is created

7. **Image Button**
   - Click image button
   - Enter image URL and alt text
   - Verify image is inserted

### Insert Actions

1. **Insert Table**
   - Click insert table button
   - Select table size (e.g., 3x3)
   - Verify table is inserted
   - Verify markdown syntax is correct

2. **Insert Diagram**
   - Click insert diagram button
   - Select diagram type (flowchart, sequence, etc.)
   - Verify diagram code block is inserted
   - Verify diagram renders correctly

3. **Insert Code Block**
   - Click insert code block button
   - Select language
   - Verify code block is inserted
   - Verify syntax highlighting works

### Undo/Redo

1. **Undo Action**
   - Perform a formatting action
   - Click undo button (or Ctrl+Z)
   - Verify action is reversed

2. **Redo Action**
   - After undoing, click redo button (or Ctrl+Y)
   - Verify action is reapplied

3. **Multiple Undo/Redo**
   - Perform 5-10 actions
   - Undo multiple times
   - Verify each undo reverses one action
   - Redo multiple times
   - Verify each redo reapplies one action

---

## Validation Checklist

- [ ] Bold button works correctly
- [ ] Italic button works correctly
- [ ] Code button works correctly
- [ ] Heading buttons work correctly
- [ ] List buttons work correctly
- [ ] Link button works correctly
- [ ] Image button works correctly
- [ ] Insert table button works correctly
- [ ] Insert diagram button works correctly
- [ ] Insert code block button works correctly
- [ ] Undo button works correctly
- [ ] Redo button works correctly
- [ ] Toolbar buttons are visible and accessible
- [ ] Toolbar buttons have proper tooltips
- [ ] Keyboard shortcuts work (if applicable)
- [ ] Toolbar state reflects current selection
- [ ] No errors in console during toolbar operations

---

## Edge Cases

### Empty Selection

- Click formatting button with no text selected
- Verify behavior (should insert formatting markers or do nothing)

### Multiple Selections

- Select multiple non-contiguous text blocks
- Apply formatting
- Verify all selections are formatted

### Nested Formatting

- Apply bold to text
- Apply italic to part of bold text
- Verify nested formatting works correctly

### Table Editing

- Click inside a table cell
- Use toolbar to format cell content
- Verify formatting is applied correctly
- Verify table structure is maintained

