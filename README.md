
# EventHive

EventHive is an event management and ticket booking database system built using PostgreSQL. It manages users, events, and ticket bookings efficiently.

## Database Tables

### 1. Users

The users table stores user information, including name, email, password, and role. Users can be attendees or organizers.

### 2. Events

The events table stores event details such as title, description, category, date, location, total seats, available seats, and price. Each event is created by an organizer.

### 3. Bookings

The bookings table stores ticket booking information, including event ID, attendee ID, number of tickets booked, total price, and booking status.

## Table Relationships

- **Users to Events:** One-to-Many. One organizer can create multiple events.
- **Users to Bookings:** One-to-Many. One attendee can make multiple bookings.
- **Events to Bookings:** One-to-Many. One event can have multiple bookings.

## Technologies Used

- PostgreSQL
- SQL
- Beekeeper Studio

## Project Files


- `queries.sql` – Contains four SQL queries required for the assignment.
- `README.md` – Contains the project description and database relationships.

## Important Links

- **GitHub Repository:** https://github.com/mdnaimhosain/Eventhive-Database.git

- **ER Diagram:** https://drawsql.app/teams/md-naim-hosain/diagrams/eventhive-database-erd

- **Viva Video:** https://drive.google.com/drive/folders/12xbrH4pezMUfeRP3Gsha90hl9w8XeTnk
