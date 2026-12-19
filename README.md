# EventHive – Event Management and Ticket Booking System

## Project Overview

EventHive is a PostgreSQL-based event management and ticket booking system. It helps users discover events, organize events, and book tickets efficiently.

The database stores information about users, events, and bookings. It also supports practical queries such as finding event booking details, identifying events without bookings, filtering upcoming events, and calculating booking statistics.

The project demonstrates relational database design using primary keys, foreign keys, constraints, and SQL queries.

---

## Design Considerations

- The database contains three main tables: `users`, `events`, and `bookings`.
- Users can have two roles: attendee and organizer.
- One organizer can create multiple events.
- One attendee can make multiple bookings.
- One event can have multiple bookings.
- The `events` table stores total seats and available seats.
- The `bookings` table stores the number of tickets, total price, and booking status.
- Foreign keys maintain relationships between users, events, and bookings.
- Primary keys uniquely identify each record.
- SQL keywords are written in uppercase for better readability.

---

## Database Tables

### 1. Users Table

The `users` table stores information about people using the EventHive system.

**Attributes:**

- `id` – Primary Key, auto-generated.
- `name` – User's full name.
- `email` – User's email address.
- `password` – User's password.
- `role` – User role, such as attendee or organizer.

### 2. Events Table

The `events` table stores information about events created by organizers.

**Attributes:**

- `id` – Primary Key, auto-generated.
- `title` – Event title.
- `description` – Event description.
- `category` – Event category.
- `date` – Event date.
- `location` – Event location.
- `total_seats` – Total number of seats.
- `available_seats` – Number of available seats.
- `price` – Ticket price.
- `organizer_id` – Foreign Key referencing the users table.

### 3. Bookings Table

The `bookings` table stores ticket booking information.

**Attributes:**

- `id` – Primary Key, auto-generated.
- `event_id` – Foreign Key referencing the events table.
- `attendee_id` – Foreign Key referencing the users table.
- `number_of_tickets` – Number of tickets booked.
- `total_price` – Total booking price.
- `status` – Booking status.

---

## Table Relationships

| Relationship      | Type | Meaning                                   |
| ----------------- | ---- | ----------------------------------------- |
| Users → Events    | 1:N  | One organizer can create multiple events. |
| Users → Bookings  | 1:N  | One attendee can make multiple bookings.  |
| Events → Bookings | 1:N  | One event can have multiple bookings.     |

### Relationship Explanation

- One user with the organizer role can create multiple events.
- One user with the attendee role can make multiple bookings.
- Each booking belongs to one event.
- Each booking belongs to one attendee.
- The bookings table connects attendees and events.

## queries.sql Explanation

The `queries.sql` file contains four SQL queries required for the EventHive assignment. Each query demonstrates a different SQL concept.

### Query 1: INNER JOIN

**Requirement:**

Show booking information together with the attendee's name and the event title.

**Explanation:**

The bookings table is joined with the users table using `attendee_id` and with the events table using `event_id`.

This query displays booking information along with the related attendee and event details.

### Query 2: NOT EXISTS

**Requirement:**

Find events that have never received any bookings.

**Explanation:**

The `NOT EXISTS` condition checks whether an event has any matching booking in the bookings table.

If no matching booking exists, the event appears in the result.

### Query 3: WHERE

**Requirement:**

Find events that match specific conditions, such as a selected category, event date, or available seats.

**Explanation:**

The `WHERE` clause filters records based on the given conditions.

Only events that satisfy all the specified conditions appear in the result.

### Query 4: GROUP BY and HAVING

**Requirement:**

Show event-wise booking statistics and filter events based on their booking counts.

**Explanation:**

The `GROUP BY` clause groups bookings by event.

Aggregate functions such as `COUNT()` and `SUM()` can calculate the number of bookings and total booking revenue.

The `HAVING` clause filters grouped results based on aggregate conditions.

---

## Key Features

- Three related PostgreSQL database tables.
- Primary keys and foreign keys.
- Organizer and attendee roles.
- Event creation and management.
- Ticket booking information.
- Event-wise booking statistics.
- SQL concepts including INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT, and SUM.

---

## Technologies Used

- PostgreSQL
- SQL
- Beekeeper Studio
- DrawSQL

---

## Project Files

- `queries.sql` – Contains the four SQL queries required for the assignment.
- `README.md` – Contains the project overview, database tables, relationships, and query explanations.

---

## Conclusion

EventHive demonstrates how a relational database can be designed for an event management and ticket booking system using PostgreSQL.

It manages users, events, and bookings through related tables and demonstrates important SQL concepts such as joins, filtering, existence checks, and grouping.

## Important Links

- **GitHub Repository:** https://github.com/mdnaimhosain/Eventhive-Datase.git

- **ER Diagram:** https://drawsql.app/teams/md-naim-hosain/diagrams/eventhive-database-erd

- **Viva Video:** https://drive.google.com/drive/folders/12xbrH4pezMUfeRP3Gsha90hl9w8XeTnk?usp=sharing
