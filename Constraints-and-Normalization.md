# Constraints and Normalization

## Overview

Constraints and normalization are important concepts in Database Management Systems. In the Event Ticketing and Seating Management System, constraints help maintain data accuracy, while normalization helps organize information into related tables and reduce unnecessary duplication.

## 1. Database Constraints

### Primary Key

A primary key uniquely identifies each record in a table. It prevents duplicate identifiers and ensures that each row can be referenced reliably.

### Foreign Key

A foreign key connects one table to another. For example, the `TICKET` table references the user, event, and seat associated with a booking.

Foreign keys help maintain referential integrity by preventing invalid references to records that do not exist.

### UNIQUE Constraint

A `UNIQUE` constraint prevents duplicate values in the specified column or combination of columns.

The ticket table uses a uniqueness rule on `(event_id, seat_id)` to prevent the same seat from being assigned more than once for an event.

In the current design, this rule also prevents rebooking the seat after cancellation unless the constraint is redesigned.

### NOT NULL Constraint

A `NOT NULL` constraint requires a column to contain a value. It is useful for essential information that must be present.

### CHECK Constraint

A `CHECK` constraint validates values against a defined condition. For example, a database can require ticket prices or payment amounts to be non-negative.

The exact constraints depend on the SQL definitions implemented in the project.

## 2. Referential Integrity

Referential integrity ensures that relationships between tables remain valid.

Examples in this project include:

- A ticket references an existing user and event.
- A seat references its venue and seat category.
- A payment references a ticket.
- A refund references a payment.
- A scan log references a ticket and the staff user who scanned it.

These relationships help prevent inconsistent records.

## 3. Database Normalization

Normalization is the process of structuring relational tables to reduce unnecessary data duplication and avoid insertion, update, and deletion anomalies.

### First Normal Form (1NF)

A table is in 1NF when each field contains a single value and there are no repeating groups of attributes.

The project separates individual seats, tickets, payments, and other records into structured tables.

### Second Normal Form (2NF)

A table is in 2NF when it is in 1NF and every non-key attribute depends on the whole candidate key, rather than only part of a composite key.

When designing or evaluating the project tables, check whether any composite key creates partial dependencies.

### Third Normal Form (3NF)

A table is in 3NF when it is in 2NF and non-key attributes do not depend transitively on a candidate key.

Separating entities such as venues, organizers, events, and seat categories helps keep their respective information organized.

**Note:** These descriptions explain the normalization criteria. Confirming that every table satisfies 1NF, 2NF, and 3NF requires examining the actual attributes, keys, and functional dependencies in the SQL schema.

## 4. Benefits for This Project

- Improves consistency of stored data.
- Reduces avoidable duplication.
- Protects relationships between records.
- Helps prevent invalid or duplicate bookings.
- Makes database maintenance easier.
- Supports reliable SQL queries and reporting.

## Conclusion

Constraints protect data integrity, while normalization helps organize the database structure. Together, they support a more consistent and maintainable event-ticketing database.