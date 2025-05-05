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
In case the quote is marked as requires proof 