# Harajuku Backend

## System high overview

This is a high overview of the process we want to cover with this system.

```mermaid
flowchart TD
    A@{shape: pill, label: start}
    B@{shape: rect, label: Customer creates a quote}
    C@{shape: rect, label: Quote is marked as pending review}
    D@{shape: rect, label: Admin adds their review}
    E@{shape: diamond, label: Customer needs a strand test}
    E1@{shape: rect, label: User selects an availability slot}
    E2@{shape: rect, label: An appointment to do the test is made}
    F@{shape: rect, label: Admin adds the final price}
    F1@{shape: diamond, label: User cancels the appointment}
    F2@{shape: rect, label: Customer uploads payment proof}
    F3@{shape: rect, label: Admin approves the payment}
    G@{shape: rect, label: Customer selects an availability slot}
    G1@{shape: rect, label: Customer creates the final appointment}
    G2@{shape: rect, label: The slot is freed}
    H@{shape: diamond, label: Customer reschedules the appointment}
    I@{shape: diamond, label: Customer cancels the appointment}
    I1@{shape: rect, label: The slot is freed}
    Z@{shape: pill, label: end}
    

    A --> B
    B --> C
    C --> D
    D --> E
    E --> |yes| E1
    E1 --> E2
    E2 --> F
    E --> |no| F
    F --> F1
    F1 --> |no|F2
    F1 --> |yes| Z
    F2 --> F3
    F3 --> G
    G --> G1
    G1 --> H
    H --> |no|I
    H --> |yes|G2
    G2 --> G
    I --> |no| Z
    I --> |yes| I1
    I1 --> Z
```

## Entity relation model

Since our system uses a relational database, we have modeled the schema the following way:

```mermaid
erDiagram
    users ||--o{ Quote : creates
    TypeOfService ||--o{ Quote : has
    Quote ||--o{ QuoteImages : contains
    Quote ||--o{ Appointment : has
    Quote ||--o{ PaymentProof : has
    users ||--o{ AvailabilitySlot : creates
    users ||--o{ Appointment : books
    AvailabilitySlot ||--o{ Appointment : has

    users {
        UUID id PK
        varchar name
        varchar lastName
        varchar secondLastName
        varchar email
        varchar password
        users_role_enum role "admin or client"
    }
    TypeOfService {
        UUID id PK
        TEXT name
        REAL price
    }
    Quote {
        UUID id PK
        UUID typeOfServiceId FK
        UUID clientId FK
        TIMESTAMPTZ time
        TEXT description
        TEXT state
        REAL price
    }
    QuoteImages {
        UUID id PK
        UUID quoteId FK
        TEXT name
        TEXT url
    }
    AvailabilitySlot {
        UUID id PK
        UUID userId FK
        TIMESTAMPTZ startTime
        TIMESTAMPTZ endTime
        BOOLEAN isBooked
    }
    Appointment {
        UUID id PK
        UUID userId FK
        UUID slotId FK
        UUID quoteId FK
        appointment_status_enum status "booked, cancelled, completed, needs_review"
    }
    PaymentProof {
        UUID id PK
        UUID quoteId FK
        TEXT name
        TEXT url
    }
```