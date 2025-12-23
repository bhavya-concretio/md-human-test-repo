# Flowchart Diagrams Test

## Simple Flowchart

```mermaid
flowchart TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
    C --> E[End]
    D --> E
```

---

## Complex Flowchart

```mermaid
flowchart TD
    Start([Start Process]) --> Input[Get User Input]
    Input --> Validate{Validate Input}
    Validate -->|Invalid| Error[Show Error Message]
    Validate -->|Valid| Process[Process Data]
    Error --> Input
    Process --> Check{Check Result}
    Check -->|Success| Save[Save to Database]
    Check -->|Failure| Retry{Retry Available?}
    Retry -->|Yes| Process
    Retry -->|No| LogError[Log Error]
    Save --> Notify[Send Notification]
    LogError --> End([End])
    Notify --> End
    
    style Start fill:#90EE90
    style End fill:#FFB6C1
    style Error fill:#FF6B6B
    style Save fill:#4ECDC4
```

---

## Flowchart with Subroutines

```mermaid
flowchart TD
    Main[Main Program] --> Sub1[Subroutine 1]
    Sub1 --> Sub2[Subroutine 2]
    Sub2 --> Sub3[Subroutine 3]
    Sub3 --> Return[Return to Main]
    Return --> End([End])
    
    Sub1 --> Detail1[Detail Process A]
    Detail1 --> Detail2[Detail Process B]
    Detail2 --> Sub1
```

---

## Flowchart with Loops

```mermaid
flowchart TD
    Start([Start]) --> Init[Initialize Counter]
    Init --> Loop{While Counter < 10}
    Loop -->|True| Process[Process Item]
    Process --> Increment[Increment Counter]
    Increment --> Loop
    Loop -->|False| Finish([Finish])
```

---

## Invalid Syntax Example

```mermaid
flowchart TD
    A[Start] --> B{Decision
    B --> C[End]
```

**Expected Behavior:** Should display an error message or handle gracefully without crashing.

---

## Flowchart with Different Shapes

```mermaid
flowchart TD
    A([Rounded Rectangle]) --> B[Rectangle]
    B --> C{Diamond Decision}
    C -->|Yes| D((Circle))
    C -->|No| E[[Subroutine]]
    D --> F[/Parallelogram/]
    E --> G[\Parallelogram Alt/]
    F --> H>Asymmetric Shape]
    G --> I{Hexagon}
    H --> J[/Trapezoid\]
    I --> K[\Trapezoid Alt/]
    J --> L([End])
    K --> L
```

---

## Validation Checks

- [ ] Correct layout and node positioning
- [ ] Arrows connect properly
- [ ] Text labels are readable
- [ ] Colors/styles render correctly
- [ ] Complex flowcharts handle multiple paths
- [ ] Invalid syntax shows helpful error message
- [ ] No crashes with malformed syntax
- [ ] Diagrams scale appropriately

---

## Error Handling Tests

### Unclosed Brackets

```mermaid
flowchart TD
    A[Start --> B[End]
```

### Missing Arrow

```mermaid
flowchart TD
    A[Start] B[End]
```

### Invalid Node Type

```mermaid
flowchart TD
    A[Start] --> B[InvalidNodeType]
```

**Expected:** All should handle gracefully without breaking the page.

