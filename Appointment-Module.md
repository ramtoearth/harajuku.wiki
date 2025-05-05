# Appointment Module

## AvailabilitySlots

The first process ever needed to create an appointment it's creating `AvaiabilitySlots` this term corresponds to the time that an appointment will cover. **Only Admins are able to do this process**.

### Creating Availability slots

```mermaid
sequenceDiagram
    participant A as Admin
    participant B as Backend
    participant DB as Database

    A ->> B: Admin Creates availability slot
    alt User does not have permission
        B ->> A: Returns error
    end
    B ->> DB: Slot is saved in database
    DB ->> B: Record is returned
    B ->> A: New slot is returned to user
```

When the slot is created we have to store a new record in `AvailabilitySlot` table with following information:

- **id**: Generated
- **userId**: This is de adminId to track who created this slot
- **startTime**: Set by admin
- **endTime**: Set by admin
- **isBooked**: Set to false by default

### Reading availability slots

Here both User and Admin have permission to do this process.

```mermaid
sequenceDiagram
    participant A as Admin/Customer
    participant B as Backend
    participant DB as Database

    A ->> B: User requests listing AvailabilitySlot
    alt User does not have permission
        B ->> A: Returns an error
    end
    B ->> DB: Queries a select comamnd
    DB ->> B: Returns available records
    B ->> A: Returns data to user
```

Listing `AvailabilitySlot` records must include the following filtering options:

- userId: Filter by admin who created the slot.
- month: All the dates available within a month.
- byState: 
    - Free slots
        - matches any slot that is not linked to an appointment.
        - any slot that is linked to an appointment but the appointment status is `needs_review`.
        - slots that have not been marked as booked
    - Booked slots


### Updating availability slots

Only admins are allowed to do this process.

```mermaid
sequenceDiagram
    participant A as Admin
    participant B as Backend
    participant DB as Database

    A ->> B: Admin requests updating an AvailabilitySlot
    alt User does not have permission
        B ->> A: Returns an error
    end
    alt AvailabilitySlot does not exist
        B ->> A: Returns an error
    end
    B ->> DB: Queries an update comamnd
    DB ->> B: Returns result
    B ->> A: Returns a 200 ok
```

### Deleting an availability slot

Only admins are allowed to do this process

```mermaid
sequenceDiagram
    participant A as Admin
    participant B as Backend
    participant DB as Database

    A ->> B: Admin requests deleting an AvailabilitySlot
    alt User does not have permission
        B ->> A: Returns an error
    end
    alt AvailabilitySlot does not exist
        B ->> A: Returns an error
    end
    alt AvailabilitySlot is already booked
        B ->> A: Returns an error
    end
    B ->> DB: Queries a delete comamnd
    DB ->> B: Returns result
    B ->> A: Returns a 200 ok
```

## Appointments

After the customer lists `AvailabilitySlots` they can book that specific slot and create an `Appointment`.

### Creating an appointment

Both customers and admins are able to do this process.

```mermaid
sequenceDiagram
    participant C as User
    participant B as Backend
    participant DB as Database

    C ->> B: User (Customer/Admin) requests creating an Appointment
    alt User does not have permission
        B ->> C: Returns an error
    end
    alt AvailabilitySlot does no exist
        B ->> C: Returns an error
    end
    alt AvailabilitySlot has already been booked
        B ->> C: Returns an error
    end
    alt slotId does not exist
        B ->> C: Returns an error
    end
    alt quoteId does not exist
        B ->> C: Returns an error
    end
    B ->> DB: Queries an insert
    DB ->> B: Returns record created
    B ->> C: Returns the Appointment
```

The data needed to create an appointment involves

- id: Generated
- customerId: The customer requesting the resource
- slotId: The id of the `AvailabilitySlot` the customer selected
- quoteId: The quote the user is booking the appointment for
- status: It has two different status as described [in](https://github.com/RamMaths/harajuku/wiki#entity-relation-model), it is *booked* by default.

### Reading Appointments

```mermaid
sequenceDiagram
    participant A as User
    participant B as Backend
    participant DB as Database

    A ->> B: User requests listing Appointments
    alt User does not have permission
        B ->> A: Returns an error
    end
    B ->> DB: Queries a select comamnd
    DB ->> B: Returns available records
    B ->> A: Returns data to user
```

#### Customer perspective

The customer is able to do the following with this process:

- Query only the appointments they have created
- Filter by month
- Filter by week
- Filter by month
- Filter by day

#### Admin perspective

- Filter by customer
- Filter by month
- Filter by week
- Filter by day

### Updating Appointments

```mermaid
sequenceDiagram
    participant A as User
    participant B as Backend
    participant DB as Database

    A ->> B: User requests updating an Appointment
    alt User does not have permission
        B ->> A: Returns an error
    end
    alt Appointment does not exist
        B ->> A: Returns an error
    end
    B ->> DB: Queries an update comamnd
    DB ->> B: Returns result
    B ->> A: Returns a 200 ok
```

### Deleting an appointment

```mermaid
sequenceDiagram
    participant A as User
    participant B as Backend
    participant DB as Database

    A ->> B: User requests deleting an Appointment
    alt User does not have permission
        B ->> A: Returns an error
    end
    alt Appointment does not exist
        B ->> A: Returns an error
    end
    B ->> DB: Queries a delete comamnd
    DB ->> B: Returns result
    B ->> A: Returns a 200 ok
```