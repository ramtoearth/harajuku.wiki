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
## Manage available Dates

The first process ever needed to create an appointment it's creating `AvaiabilitySlots` this term corresponds to the time that an appointment will cover. 

### Creating Availability slots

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
- **userId**: This is de adminId to track who created this slot
- **start_time**: Set by admin
- **end_time**: Set by admin
- **is_booked**: Set to false by default

### Listing availability slots

```mermaid
sequenceDiagram
    participant A as Admin/Customer
    participant B as Backend
    participant DB as Database

    A ->> B: User requests listing AvailabilitySlot
    B ->> DB: Queries a select comamnd
    DB ->> B: Returns available records
    B ->> A: Returns data to user
```

Listing `AvailabilitySlot` records must include the following filtering options:

- userId: Filter by admin who created the slot.
- month: All the dates available within a month.
- is_booked: Filtering by this boolean flag.


### Updating availability slots

```mermaid
sequenceDiagram
    participant A as Admin
    participant B as Backend
    participant DB as Database

    A ->> B: Admin requests updating an AvailabilitySlot
    alt AvailabilitySlot does not exist
        B ->> A: Returns an error
    end
    B ->> DB: Queries an update comamnd
    DB ->> B: Returns result
    B ->> A: Returns an 200 ok
```

### Deleting an availability slot

```mermaid
sequenceDiagram
    participant A as Admin
    participant B as Backend
    participant DB as Database

    A ->> B: Admin requests deleting an AvailabilitySlot
    alt AvailabilitySlot does not exist
        B ->> A: Returns an error
    end
    alt AvailabilitySlot is already booked
        B ->> A: Returns an error
    end
    B ->> DB: Queries a delete comamnd
    DB ->> B: Returns result
    B ->> A: Returns an 200 ok
```