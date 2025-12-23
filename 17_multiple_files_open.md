# Multiple Files Open Test

This document contains cross-references to other markdown files to test multi-tab behavior.

## Cross-References to Other Files

### Basic Markdown

See [Basic Markdown Test](./01_basic_markdown.md) for standard markdown elements.

### Links and Images

Check out [Links, Images, and Badges](./02_links_images_badges.md) for link and image testing.

### Tables

- [Simple Tables](./03_simple_tables.md) - Basic table examples
- [Complex Tables](./04_complex_tables.md) - Advanced table examples
- [Table CRUD Actions](./05_table_crud_actions.md) - Table editing tests

### Diagrams

- [Flowcharts](./06_flowchart_diagrams.md) - Flowchart examples
- [Sequence Diagrams](./07_sequence_diagrams.md) - Sequence diagram examples
- [Class and State Diagrams](./08_class_state_diagrams.md) - UML diagrams
- [ER Diagrams](./09_er_diagrams.md) - Entity relationship diagrams
- [Charts and Visualizations](./10_charts_visualizations.md) - Chart examples

### Edge Cases

- [Invalid Markdown](./11_invalid_markdown.md) - Broken markdown examples
- [Special Characters](./12_special_characters_unicode.md) - Unicode and emoji tests
- [Large Document](./13_large_document.md) - Performance testing

### Testing Documents

- [Toolbar Interaction](./14_toolbar_interaction.md) - Toolbar testing
- [Theme Compatibility](./15_theme_compatibility.md) - Theme testing
- [Real-World README](./16_real_world_readme.md) - Realistic README example

---

## Internal Links

### Section References

- [Cross-References](#cross-references-to-other-files)
- [Internal Links](#internal-links)
- [Multi-Tab Tests](#multi-tab-tests)

---

## Multi-Tab Tests

### Test Scenario 1: Opening Multiple Files

1. Open this file (17_multiple_files_open.md)
2. Click on a link to [Basic Markdown](./01_basic_markdown.md)
3. Click on another link to [Simple Tables](./03_simple_tables.md)
4. Verify all files open in separate tabs
5. Verify each tab shows correct content

### Test Scenario 2: Switching Between Tabs

1. Open 3-5 files simultaneously
2. Switch between tabs using:
   - Mouse clicks
   - Keyboard shortcuts (Ctrl+Tab, Ctrl+PageUp/PageDown)
   - Tab close buttons
3. Verify content remains correct in each tab
4. Verify no content mixing between tabs

### Test Scenario 3: Editing Multiple Files

1. Open two files
2. Edit content in File 1
3. Switch to File 2
4. Edit content in File 2
5. Switch back to File 1
6. Verify edits are preserved in both files
7. Verify no cross-contamination

### Test Scenario 4: Closing Tabs

1. Open multiple files
2. Close tabs in different orders:
   - Close middle tab first
   - Close last tab first
   - Close first tab first
3. Verify remaining tabs still work correctly
4. Verify no errors occur

---

## Validation Checklist

### Tab Management

- [ ] Multiple files can be open simultaneously
- [ ] Each file opens in a new tab
- [ ] Tabs display correct file names
- [ ] Tabs can be closed individually
- [ ] Last tab cannot be closed if it's the only one
- [ ] Tab order is maintained correctly

### Content Integrity

- [ ] Each tab shows correct file content
- [ ] No content mixing between tabs
- [ ] Cross-references work correctly
- [ ] Internal links work within each file
- [ ] External links work correctly

### State Management

- [ ] Scroll position is preserved per tab
- [ ] Selection/cursor position is preserved per tab
- [ ] Edit history is separate per tab
- [ ] Undo/redo works independently per tab
- [ ] No state leaks between tabs

### Performance

- [ ] Opening multiple tabs doesn't cause performance issues
- [ ] Switching tabs is smooth
- [ ] Memory usage is reasonable
- [ ] No duplicate rendering
- [ ] Diagrams render correctly in each tab

### Edge Cases

- [ ] Opening same file twice (should reuse tab or create new?)
- [ ] Opening very large files in multiple tabs
- [ ] Opening files with many diagrams simultaneously
- [ ] Rapid tab switching
- [ ] Closing all tabs

---

## Cross-File Content Examples

### Reference to Table Examples

For table examples, see:
- Simple tables: [03_simple_tables.md](./03_simple_tables.md#simple-tables-test)
- Complex tables: [04_complex_tables.md](./04_complex_tables.md#complex-tables-test)

### Reference to Diagram Examples

For diagram examples, see:
- Flowcharts: [06_flowchart_diagrams.md](./06_flowchart_diagrams.md#flowchart-diagrams-test)
- Sequence diagrams: [07_sequence_diagrams.md](./07_sequence_diagrams.md#sequence-diagrams-test)

---

## Testing Instructions

1. **Open Multiple Files**
   - Click links in this document to open other files
   - Verify each opens in a new tab
   - Verify tab titles are correct

2. **Navigate Between Tabs**
   - Use mouse to click tabs
   - Use keyboard shortcuts
   - Verify smooth transitions

3. **Edit in Multiple Tabs**
   - Make edits in one tab
   - Switch to another tab
   - Make edits there
   - Switch back and verify edits preserved

4. **Close Tabs**
   - Close tabs in various orders
   - Verify remaining tabs work
   - Verify no errors

5. **Check for Issues**
   - Look for duplicate rendering
   - Check for state leaks
   - Verify performance is acceptable
   - Check console for errors

---

## Expected Behavior

- Each file should open in its own tab
- Tabs should be clearly labeled with file names
- Content should be isolated per tab
- State should be preserved per tab
- No performance degradation with multiple tabs
- Smooth tab switching experience
- Proper cleanup when tabs are closed

