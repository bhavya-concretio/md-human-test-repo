# Entity Relationship Diagrams Test

## Simple ER Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
    
    CUSTOMER {
        int customer_id PK
        string name
        string email
    }
    
    ORDER {
        int order_id PK
        int customer_id FK
        date order_date
    }
    
    PRODUCT {
        int product_id PK
        string name
        float price
    }
    
    ORDER_ITEM {
        int order_id FK
        int product_id FK
        int quantity
    }
```

---

## ER Diagram with One-to-Many Relationships

```mermaid
erDiagram
    DEPARTMENT ||--o{ EMPLOYEE : "has many"
    EMPLOYEE ||--o{ PROJECT : "works on"
    PROJECT ||--o{ TASK : "contains"
    
    DEPARTMENT {
        int dept_id PK
        string name
        string location
    }
    
    EMPLOYEE {
        int emp_id PK
        int dept_id FK
        string first_name
        string last_name
        string email
    }
    
    PROJECT {
        int project_id PK
        int manager_id FK
        string title
        date start_date
        date end_date
    }
    
    TASK {
        int task_id PK
        int project_id FK
        string description
        string status
    }
```

---

## ER Diagram with Many-to-Many Relationship

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : enrolls
    COURSE ||--o{ ENROLLMENT : "has students"
    COURSE ||--o{ INSTRUCTOR : "taught by"
    
    STUDENT {
        int student_id PK
        string name
        string email
        date enrollment_date
    }
    
    COURSE {
        int course_id PK
        string title
        int credits
        string department
    }
    
    ENROLLMENT {
        int enrollment_id PK
        int student_id FK
        int course_id FK
        string grade
        date enrolled_date
    }
    
    INSTRUCTOR {
        int instructor_id PK
        string name
        string department
    }
```

---

## ER Diagram with Attributes

```mermaid
erDiagram
    USER ||--o{ POST : creates
    POST ||--o{ COMMENT : "has comments"
    USER ||--o{ COMMENT : writes
    
    USER {
        int user_id PK
        string username UK
        string email UK
        string password_hash
        date created_at
        boolean is_active
    }
    
    POST {
        int post_id PK
        int user_id FK
        string title
        text content
        date published_at
        int view_count
    }
    
    COMMENT {
        int comment_id PK
        int post_id FK
        int user_id FK
        text content
        date created_at
        boolean is_edited
    }
```

---

## Complex ER Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|| SHIPMENT : "has one"
    ORDER ||--o{ PAYMENT : "has payments"
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
    PRODUCT ||--o{ PRODUCT_CATEGORY : "belongs to"
    SUPPLIER ||--o{ PRODUCT : supplies
    WAREHOUSE ||--o{ INVENTORY : stores
    PRODUCT ||--o{ INVENTORY : "stored as"
    
    CUSTOMER {
        int customer_id PK
        string name
        string email
        string phone
        string address
    }
    
    ORDER {
        int order_id PK
        int customer_id FK
        date order_date
        string status
        float total_amount
    }
    
    PRODUCT {
        int product_id PK
        int supplier_id FK
        int category_id FK
        string name
        string description
        float price
        int stock_quantity
    }
    
    ORDER_ITEM {
        int order_item_id PK
        int order_id FK
        int product_id FK
        int quantity
        float unit_price
    }
    
    SHIPMENT {
        int shipment_id PK
        int order_id FK
        string tracking_number
        date shipped_date
        date delivered_date
    }
    
    PAYMENT {
        int payment_id PK
        int order_id FK
        float amount
        string payment_method
        date payment_date
    }
    
    PRODUCT_CATEGORY {
        int category_id PK
        string name
        string description
    }
    
    SUPPLIER {
        int supplier_id PK
        string name
        string contact_info
    }
    
    WAREHOUSE {
        int warehouse_id PK
        string location
        int capacity
    }
    
    INVENTORY {
        int inventory_id PK
        int warehouse_id FK
        int product_id FK
        int quantity
    }
```

---

## Validation Checks

- [ ] Entities display correctly with their attributes
- [ ] Primary keys (PK) are clearly marked
- [ ] Foreign keys (FK) are clearly marked
- [ ] One-to-many relationships render properly
- [ ] Many-to-many relationships display correctly
- [ ] Relationship cardinality symbols (||, o{, |{) show correctly
- [ ] Attribute types and constraints are readable
- [ ] Complex diagrams maintain proper layout
- [ ] No overlapping entities or relationships

