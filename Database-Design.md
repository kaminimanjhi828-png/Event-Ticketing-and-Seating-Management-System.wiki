<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Database Design</span></h1><h2><span>Overview</span></h2><p><span>The Event Ticketing and Seating Management System uses a relational database to organize information about users, events, organizers, venues, seats, tickets, payments, refunds, and ticket scans.</span></p><p><span>The database is designed to connect related records using primary keys and foreign keys while applying constraints to maintain data integrity.</span></p><h2><span>Database Tables</span></h2>
No. | Table Name | Purpose
-- | -- | --
1 | USERS | Stores user details and roles
2 | EVENT_CATEGORY | Classifies events into categories
3 | ORGANIZER | Stores organizer information
4 | VENUE | Stores event venue details
5 | SEAT_CATEGORY | Defines seat categories and pricing groups
6 | SEAT | Stores individual seats within venues
7 | EVENT | Stores event details, schedules, and related references
8 | TICKET | Records ticket bookings and seat assignments
9 | PAYMENT | Records ticket payment transactions
10 | REFUND | Records refund information
11 | SCAN_LOG | Records ticket scanning activity

<h2><span>Primary Keys</span></h2><p><span>Each table uses a primary key to uniquely identify its records. Primary keys prevent duplicate identification values and help establish relationships between tables.</span></p><h2><span>Foreign Keys and Relationships</span></h2><p><span>The database uses foreign keys to connect related entities:</span></p><ul><li><p><code><span>EVENT</span></code><span> references </span><code><span>EVENT_CATEGORY</span></code><span>, </span><code><span>VENUE</span></code><span>, and </span><code><span>ORGANIZER</span></code><span>.</span></p></li><li><p><code><span>SEAT</span></code><span> references </span><code><span>VENUE</span></code><span> and </span><code><span>SEAT_CATEGORY</span></code><span>.</span></p></li><li><p><code><span>TICKET</span></code><span> references </span><code><span>USERS</span></code><span>, </span><code><span>EVENT</span></code><span>, and </span><code><span>SEAT</span></code><span>.</span></p></li><li><p><code><span>PAYMENT</span></code><span> references </span><code><span>TICKET</span></code><span>.</span></p></li><li><p><code><span>REFUND</span></code><span> references </span><code><span>PAYMENT</span></code><span>.</span></p></li><li><p><code><span>SCAN_LOG</span></code><span> references </span><code><span>TICKET</span></code><span> and the staff user who scans it.</span></p></li></ul><p><span>These relationships help maintain referential integrity and keep related information consistent.</span></p><h2><span>Constraints</span></h2><p><span>The database applies integrity rules such as:</span></p><ul><li><p><strong><span>PRIMARY KEY:</span></strong><span> Uniquely identifies each record.</span></p></li><li><p><strong><span>FOREIGN KEY:</span></strong><span> Connects records across related tables.</span></p></li><li><p><strong><span>UNIQUE:</span></strong><span> Prevents duplicate values where required.</span></p></li><li><p><strong><span>NOT NULL:</span></strong><span> Requires essential fields to contain values.</span></p></li><li><p><strong><span>CHECK:</span></strong><span> Validates values against defined conditions.</span></p></li></ul><p><span>The ticket table uses a uniqueness rule on the event and seat combination to prevent duplicate seat assignments for the same event. In the current design, this also prevents rebooking a seat after cancellation unless the constraint design is changed.</span></p><h2><span>Indexes</span></h2><p><span>Indexes support faster lookups for common operations. The project includes indexes for selected ticket, venue, payment, and scan-log lookup fields.</span></p><h2><span>SQL Files</span></h2><p><span>The repository contains SQL scripts for creating the database, defining tables, inserting sample data, and running demonstration queries:</span></p><ul><li><p><code><span>database.sql</span></code></p></li><li><p><code><span>table_creation.sql</span></code></p></li><li><p><code><span>insert_data.sql</span></code></p></li><li><p><code><span>queries.sql</span></code></p></li><li><p><code><span>database/schema.sql</span></code></p></li><li><p><code><span>database/seed.sql</span></code></p></li><li><p><code><span>database/demo_queries.sql</span></code></p></li></ul><p><span>See the </span><a href="https://github.com/kaminimanjhi828-png/Event-Ticketing-and-Seating-Management-System"><span>project repository</span></a><span> for the SQL scripts.</span></p><h2><span>Summary</span></h2><p><span>The database design organizes the ticketing workflow into related tables and demonstrates relational database concepts, constraints, indexing, and SQL operations using MySQL.</span></p></body></html><!--EndFragment-->
</body>
</html># Database Design

## Overview

The Event Ticketing and Seating Management System uses a relational database to organize information about users, events, organizers, venues, seats, tickets, payments, refunds, and ticket scans.

The database is designed to connect related records using primary keys and foreign keys while applying constraints to maintain data integrity.

## Database Tables

| No. | Table Name | Purpose |
|---:|---|---|
| 1 | `USERS` | Stores user details and roles |
| 2 | `EVENT_CATEGORY` | Classifies events into categories |
| 3 | `ORGANIZER` | Stores organizer information |
| 4 | `VENUE` | Stores event venue details |
| 5 | `SEAT_CATEGORY` | Defines seat categories and pricing groups |
| 6 | `SEAT` | Stores individual seats within venues |
| 7 | `EVENT` | Stores event details, schedules, and related references |
| 8 | `TICKET` | Records ticket bookings and seat assignments |
| 9 | `PAYMENT` | Records ticket payment transactions |
| 10 | `REFUND` | Records refund information |
| 11 | `SCAN_LOG` | Records ticket scanning activity |

## Primary Keys

Each table uses a primary key to uniquely identify its records. Primary keys prevent duplicate identification values and help establish relationships between tables.

## Foreign Keys and Relationships

The database uses foreign keys to connect related entities:

- `EVENT` references `EVENT_CATEGORY`, `VENUE`, and `ORGANIZER`.
- `SEAT` references `VENUE` and `SEAT_CATEGORY`.
- `TICKET` references `USERS`, `EVENT`, and `SEAT`.
- `PAYMENT` references `TICKET`.
- `REFUND` references `PAYMENT`.
- `SCAN_LOG` references `TICKET` and the staff user who scans it.

These relationships help maintain referential integrity and keep related information consistent.

## Constraints

The database applies integrity rules such as:

- **PRIMARY KEY:** Uniquely identifies each record.
- **FOREIGN KEY:** Connects records across related tables.
- **UNIQUE:** Prevents duplicate values where required.
- **NOT NULL:** Requires essential fields to contain values.
- **CHECK:** Validates values against defined conditions.

The ticket table uses a uniqueness rule on the event and seat combination to prevent duplicate seat assignments for the same event. In the current design, this also prevents rebooking a seat after cancellation unless the constraint design is changed.

## Indexes

Indexes support faster lookups for common operations. The project includes indexes for selected ticket, venue, payment, and scan-log lookup fields.

## SQL Files

The repository contains SQL scripts for creating the database, defining tables, inserting sample data, and running demonstration queries:

- `database.sql`
- `table_creation.sql`
- `insert_data.sql`
- `queries.sql`
- `database/schema.sql`
- `database/seed.sql`
- `database/demo_queries.sql`

See the [project repository](https://github.com/kaminimanjhi828-png/Event-Ticketing-and-Seating-Management-System) for the SQL scripts.

## Summary

The database design organizes the ticketing workflow into related tables and demonstrates relational database concepts, constraints, indexing, and SQL operations using MySQL.