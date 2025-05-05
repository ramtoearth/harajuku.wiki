# Quotes

## Create
## Read
## Update
## Delete
## Admin adds review

```mermaid
sequenceDiagram
    participant U as User
    participant B as Backend
    participant DB as Database
    participant E as Email

    U ->> B: Admin adds review
    B ->> DB: Updates row
    DB ->> B: Returns result
    alt quote is marked as requires proof
        B ->> E: Email is sent to customer
    end 
    B ->> U: returns 200 ok
```
In case the quote is marked as requires strand test the customer will do the following process to schedule an appointment.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Backend
    participant DB as Database
    participant E as Email

    U ->> B: Customer requests an Appointment
    alt slot is already booked
        B ->> U: returns an error
    end
    alt slot does not exist
        B ->> U: returns an error
    end
    alt quote does not exist
        B ->> U: returns an error
    end
    alt quote is nos marked as requires test
        B ->> U: returns an error
    end
   
    B ->> DB: Creates an Appointment and marked as needs review
    B ->> E: Sends an email to admin
    B ->> U: returns result
    alt Approves
        U ->> B: Admin approves the appopintment
        B ->> DB: marks appointment as booked
        alt if slot selected is already booked
            B ->> E: send an email to customer to reschedule
            B ->> DB: appointment slot is marked as null
            B ->> U: returns an error
        end
        B ->> DB: marks isBooked flag as true to the slot
        B ->> E: Sends an email to customer that an appointment has been approved
        B ->> U: returns result
    end

    alt Rejects
        U ->> B: Admin rejects the appointment
        B ->> DB: marks appointment as cancelled
        B ->> E: Sends an email to customer that needs to reschedule
        B ->> U: returns result
    end
```