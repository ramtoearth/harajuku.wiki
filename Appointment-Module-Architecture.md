# Appointment Module

## Entity relation model

Since our system uses a relational database, we have modeled the schema the following way:

```mermaid
erDiagram
    users ||--o{ Quote : creates
    TypeOfService ||--o{ Quote : has
    Quote ||--o{ QuoteImages : contains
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
        BOOLEAN testRequired
    }
    QuoteImages {
        UUID id PK
        UUID quoteId FK
        TEXT url
    }
    AvailabilitySlot {
        UUID id PK
        UUID userId FK
        TIMESTAMPTZ start_time
        TIMESTAMPTZ end_time
        BOOLEAN is_booked
    }
    Appointment {
        UUID id PK
        UUID userId FK
        UUID slotId FK
        UUID quoteId FK
        appointment_status_enum status "booked, cancelled, completed, needs_review"
    }

```
## Manage Available Dates

The first process ever needed to create an appointment it's creating `AvaiabilitySlots` this term corresponds to the time that an appointment will cover. 

```mermaid
sequenceDiagram
    participant A as Admin
    participant B as Backend
    participant DB as Database

    A ->> B: Admin Creates availability slot
    B ->> DB: Slot is saved in database
```

When the slot is created we have to store a new record in `AvailabilitySlot` table with following information:

- **id**: Generated
- **userId**: Set to null since no user is using it while creating it.
- **start_time**: Set by admin
- **end_time**: Set by admin
- **is_booked**: Set to false by default