# Event Ticketing and Seating Management System

## Project Overview

The Event Ticketing and Seating Management System is a Database Management System (DBMS) project designed to organize event information and manage users, organizers, venues, seats, ticket bookings, payments, refunds, and ticket scanning.

The project demonstrates how a relational database can store connected information and maintain data integrity using MySQL and SQL.

## Project Objectives

- Design a relational database for an event-ticketing system.
- Organize information into related tables.
- Apply primary keys and foreign keys to maintain relationships.
- Use constraints to protect data integrity and reduce duplicate bookings.
- Apply indexes to support efficient data retrieval.
- Demonstrate SQL queries using joins, filtering, and aggregation.
- Connect a website prototype to a database through a Node.js backend.

## Technology Stack

- **Database:** MySQL 8.0
- **Database tool:** MySQL Workbench
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js and Express
- **Version control:** Git and GitHub

## Database Overview

The database design includes 11 tables:

1. `USERS`
2. `EVENT_CATEGORY`
3. `ORGANIZER`
4. `VENUE`
5. `SEAT_CATEGORY`
6. `SEAT`
7. `EVENT`
8. `TICKET`
9. `PAYMENT`
10. `REFUND`
11. `SCAN_LOG`

These tables represent the main entities involved in organizing events, assigning seats, issuing tickets, recording payments, processing refunds, and tracking ticket scans.

## Main Database Concepts Demonstrated

- Relational database design
- Entity relationships
- Primary and foreign keys
- Referential integrity
- Unique and check constraints
- Indexing
- SQL data insertion and retrieval
- Joins and aggregate queries

## Repository Resources

- [Source Code and SQL Files](https://github.com/kaminimanjhi828-png/Event-Ticketing-and-Seating-Management-System)
- [Project README](https://github.com/kaminimanjhi828-png/Event-Ticketing-and-Seating-Management-System/blob/main/README.md)

## Academic Scope

This project is intended as an academic DBMS prototype. Its primary purpose is to demonstrate database design, SQL operations, relationships, and data integrity. The website and backend provide a practical interface for demonstrating the database workflow.