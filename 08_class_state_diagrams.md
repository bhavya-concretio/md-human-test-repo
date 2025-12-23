# Class and State Diagrams Test

## Simple Class Diagram

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +eat()
        +sleep()
    }
    
    class Dog {
        +String breed
        +bark()
    }
    
    class Cat {
        +String color
        +meow()
    }
    
    Animal <|-- Dog
    Animal <|-- Cat
```

---

## Complex Class Diagram with Relationships

```mermaid
classDiagram
    class User {
        +String username
        +String email
        +login()
        +logout()
    }
    
    class Order {
        +int orderId
        +Date date
        +calculateTotal()
    }
    
    class Product {
        +String name
        +float price
        +int stock
    }
    
    class OrderItem {
        +int quantity
        +float subtotal
    }
    
    class Payment {
        +float amount
        +processPayment()
    }
    
    User "1" --> "*" Order : places
    Order "1" --> "*" OrderItem : contains
    OrderItem "*" --> "1" Product : references
    Order "1" --> "1" Payment : has
```

---

## Class Diagram with Inheritance

```mermaid
classDiagram
    class Vehicle {
        <<abstract>>
        +String make
        +String model
        +start()
        +stop()
    }
    
    class Car {
        +int doors
        +drive()
    }
    
    class Motorcycle {
        +int wheels
        +ride()
    }
    
    class Truck {
        +float capacity
        +load()
    }
    
    Vehicle <|-- Car
    Vehicle <|-- Motorcycle
    Vehicle <|-- Truck
```

---

## Class Diagram with Interfaces

```mermaid
classDiagram
    class Flyable {
        <<interface>>
        +fly()
    }
    
    class Swimmable {
        <<interface>>
        +swim()
    }
    
    class Bird {
        +String species
        +fly()
    }
    
    class Fish {
        +String type
        +swim()
    }
    
    class Duck {
        +fly()
        +swim()
    }
    
    Flyable <|.. Bird
    Swimmable <|.. Fish
    Flyable <|.. Duck
    Swimmable <|.. Duck
```

---

## Simple State Diagram

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running : start
    Running --> Paused : pause
    Paused --> Running : resume
    Running --> Stopped : stop
    Paused --> Stopped : stop
    Stopped --> [*]
```

---

## Complex State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review : submit
    Review --> Approved : approve
    Review --> Rejected : reject
    Rejected --> Draft : revise
    Approved --> Published : publish
    Published --> Archived : archive
    Archived --> [*]
    
    state Review {
        [*] --> PendingReview
        PendingReview --> UnderReview : assign
        UnderReview --> Reviewed : complete
        Reviewed --> [*]
    }
```

---

## State Diagram with Concurrent States

```mermaid
stateDiagram-v2
    [*] --> Active
    
    state Active {
        [*] --> State1
        State1 --> State2
        State2 --> State3
        State3 --> [*]
    }
    
    Active --> Inactive : timeout
    Inactive --> Active : resume
    Inactive --> [*]
```

---

## Class Diagram with Composition and Aggregation

```mermaid
classDiagram
    class Engine {
        +int horsepower
        +start()
    }
    
    class Wheel {
        +int size
        +rotate()
    }
    
    class Car {
        +String model
        +drive()
    }
    
    class Garage {
        +String location
    }
    
    Car *-- Engine : has
    Car o-- Wheel : contains
    Garage o-- Car : stores
```

---

## Validation Checks

- [ ] Class diagrams show proper inheritance relationships
- [ ] State diagrams display state transitions correctly
- [ ] Relationships (inheritance, composition, aggregation) render properly
- [ ] Method and attribute visibility markers (+/-) display correctly
- [ ] Abstract classes and interfaces are distinguished
- [ ] Nested states in state diagrams render correctly
- [ ] Concurrent states display properly
- [ ] Text labels are readable
- [ ] Complex diagrams maintain proper layout

