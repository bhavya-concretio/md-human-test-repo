# Table CRUD Actions Test

This document contains multiple tables for testing CRUD (Create, Read, Update, Delete) operations in the markdown editor.

---

## Table 1: Simple Data Table

| ID | Name | Value |
|----|------|-------|
| 1  | Item A | 100 |
| 2  | Item B | 200 |
| 3  | Item C | 300 |

**Manual Actions to Test:**
- Insert new table
- Add row after row 2
- Add column before "Value"
- Remove row 1
- Remove column "ID"
- Delete entire table

---

## Table 2: User Management

| Username | Email | Role | Status |
|----------|-------|------|--------|
| admin | admin@example.com | Administrator | Active |
| user1 | user1@example.com | User | Active |
| user2 | user2@example.com | User | Inactive |

**Manual Actions to Test:**
- Add new user row
- Add "Last Login" column
- Remove inactive users
- Delete "Status" column
- Insert table above this one

---

## Table 3: Product Inventory

| Product | SKU | Quantity | Price | Category |
|---------|-----|----------|-------|----------|
| Widget | W-001 | 50 | $19.99 | Electronics |
| Gadget | G-002 | 30 | $29.99 | Electronics |
| Tool | T-003 | 100 | $9.99 | Hardware |

**Manual Actions to Test:**
- Add new product
- Add "Supplier" column
- Remove low quantity items
- Delete "SKU" column
- Add row at the beginning

---

## Table 4: Task List

| Task | Priority | Assignee | Due Date | Status |
|------|----------|----------|----------|--------|
| Fix bug #123 | High | Alice | 2024-01-15 | In Progress |
| Update docs | Medium | Bob | 2024-01-20 | Pending |
| Code review | High | Charlie | 2024-01-12 | Completed |

**Manual Actions to Test:**
- Add new task
- Add "Estimated Hours" column
- Remove completed tasks
- Delete "Priority" column
- Insert row in the middle

---

## Table 5: Financial Summary

| Month | Revenue | Expenses | Profit |
|-------|---------|----------|--------|
| January | $50,000 | $30,000 | $20,000 |
| February | $55,000 | $32,000 | $23,000 |
| March | $60,000 | $35,000 | $25,000 |

**Manual Actions to Test:**
- Add April row
- Add "Tax" column
- Remove first month
- Delete "Expenses" column
- Add "Year" column at start

---

## Markdown Source Integrity Checks

After performing CRUD operations, verify:

- [ ] Table syntax remains valid markdown
- [ ] Pipe characters (`|`) are properly escaped if needed
- [ ] Column alignment markers (`:---:`) are preserved
- [ ] No extra blank rows are introduced
- [ ] Cell content is properly formatted
- [ ] Special characters in cells are handled correctly

---

## Undo/Redo Behavior Tests

1. **Insert Table**
   - Insert a new table
   - Undo - table should be removed
   - Redo - table should reappear

2. **Add Row**
   - Add a row to Table 1
   - Undo - row should be removed
   - Redo - row should reappear

3. **Add Column**
   - Add a column to Table 2
   - Undo - column should be removed
   - Redo - column should reappear

4. **Remove Row**
   - Remove a row from Table 3
   - Undo - row should be restored
   - Redo - row should be removed again

5. **Remove Column**
   - Remove a column from Table 4
   - Undo - column should be restored
   - Redo - column should be removed again

6. **Delete Table**
   - Delete Table 5
   - Undo - table should be restored
   - Redo - table should be deleted again

7. **Multiple Operations**
   - Perform 3-4 operations in sequence
   - Undo multiple times - each operation should reverse correctly
   - Redo multiple times - each operation should reapply correctly

---

## Edge Cases

### Empty Table

| Column 1 | Column 2 |
|----------|----------|
|          |          |

**Test:** Add rows/columns to empty table

### Single Cell Table

| Data |
|------|
| Test |

**Test:** Add columns/rows to single cell table

### Table with Empty Cells

| A | B | C |
|---|---|---|
| 1 |   | 3 |
|   | 2 |   |

**Test:** CRUD operations preserve empty cells correctly

---

## Validation Checklist

- [ ] Insert table creates valid markdown
- [ ] Add row maintains table structure
- [ ] Add column updates header row correctly
- [ ] Remove row doesn't break table syntax
- [ ] Remove column updates all rows
- [ ] Delete table removes entire table cleanly
- [ ] Undo restores previous state accurately
- [ ] Redo reapplies changes correctly
- [ ] Multiple undo/redo operations work sequentially
- [ ] Markdown source remains editable after operations

