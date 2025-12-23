# Sequence Diagrams Test

## Simple Sequence Diagram

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    A->>B: Hello Bob, how are you?
    B-->>A: Great!
```

---

## Sequence Diagram with Multiple Actors

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web Browser
    participant S as Server
    participant D as Database
    
    U->>W: Enter URL
    W->>S: HTTP Request
    S->>D: Query Data
    D-->>S: Return Results
    S-->>W: HTTP Response
    W-->>U: Display Page
```

---

## Sequence Diagram with Notes

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Server
    participant DB as Database
    
    C->>API: POST /users
    Note over C,API: User registration request
    API->>DB: INSERT user
    Note right of DB: Validate unique email
    DB-->>API: Success
    API-->>C: 201 Created
    Note over C: User registered successfully
```

---

## Sequence Diagram with Loops

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    
    loop For each item
        U->>S: Process item
        S-->>U: Result
    end
    
    U->>S: Complete
    S-->>U: Done
```

---

## Sequence Diagram with Conditions (Alt)

```mermaid
sequenceDiagram
    participant U as User
    participant S as System
    
    U->>S: Login Request
    alt Successful login
        S-->>U: Welcome message
    else Failed login
        S-->>U: Error message
    end
```

---

## Sequence Diagram with Optional Steps

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant N as Notification Service
    
    U->>A: Open app
    A->>N: Check notifications
    opt New notifications available
        N-->>A: Notification data
        A-->>U: Show notifications
    end
```

---

## Complex Sequence Diagram

```mermaid
sequenceDiagram
    participant C as Customer
    participant W as Website
    participant P as Payment Gateway
    participant I as Inventory
    participant E as Email Service
    
    C->>W: Add item to cart
    W->>I: Check availability
    I-->>W: Item available
    W-->>C: Item added
    
    C->>W: Checkout
    W->>P: Process payment
    alt Payment successful
        P-->>W: Payment confirmed
        W->>I: Reserve item
        I-->>W: Reserved
        W->>E: Send confirmation
        E-->>C: Order confirmation email
        W-->>C: Order complete
    else Payment failed
        P-->>W: Payment declined
        W-->>C: Payment error
    end
```

---

## Sequence Diagram with Activation Boxes

```mermaid
sequenceDiagram
    participant A as Component A
    participant B as Component B
    participant C as Component C
    
    A->>+B: Request data
    B->>+C: Get information
    C-->>-B: Return data
    B-->>-A: Processed data
```

---

## Validation Checks

- [ ] Multiple actors display correctly
- [ ] Notes appear in correct positions
- [ ] Loops render with proper boundaries
- [ ] Alt conditions show both paths
- [ ] Optional steps display correctly
- [ ] Activation boxes show properly
- [ ] Arrow types (->>, -->, ->>, etc.) render correctly
- [ ] Text labels are readable
- [ ] Complex diagrams handle multiple interactions

