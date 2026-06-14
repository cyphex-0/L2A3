# Football Match Ticketing Database System

This repository contains a PostgreSQL database schema and a set of queries for a Football Match Ticketing System. The project models users, match fixtures, and ticket bookings, showing basic database design principles, relationships, and queries.

---

## 📋 Database Schema

The system is composed of three main tables: `Users`, `Matches`, and `Bookings`. The relationships between these tables are illustrated in the structure below.

### 1. `Users` Table
Stores details of the users registered in the system.
*   `user_id`: Unique identifier (Primary Key, Serial).
*   `full_name`: The user's full name (Not Null).
*   `email`: Unique email address for login/contact (Unique, Not Null).
*   `role`: Role within the system (CHECK constraint: `'Ticket Manager'` or `'Football Fan'`).
*   `phone_number`: Optional contact number.

### 2. `Matches` Table
Contains details about individual football fixtures.
*   `match_id`: Unique identifier (Primary Key, Serial).
*   `fixture`: Teams playing (e.g., 'Real Madrid vs Barcelona') (Not Null).
*   `tournament_category`: The competition category (e.g., 'Champions League') (Not Null).
*   `base_ticket_price`: Base price for a ticket (Numeric, Not Null).
*   `match_status`: Current ticket status (CHECK constraint: `'Available'`, `'Selling Fast'`, `'Sold Out'`, or `'Postponed'`).

### 3. `Bookings` Table
Tracks ticket bookings made by users for specific matches.
*   `booking_id`: Unique identifier (Primary Key, Serial).
*   `user_id`: Reference to the user who booked (Foreign Key referencing `Users(user_id)` with `ON DELETE CASCADE`).
*   `match_id`: Reference to the match booked (Foreign Key referencing `Matches(match_id)` with `ON DELETE CASCADE`).
*   `seat_number`: Assigned seat (Optional).
*   `payment_status`: Status of the payment (CHECK constraint: `'Pending'`, `'Confirmed'`, `'Cancelled'`, or `'Refunded'`).
*   `total_cost`: Final amount paid for the booking (Numeric, Not Null).

---

## 🚀 Getting Started & Setup

### Prerequisites
*   **PostgreSQL** installed and running on your local machine or server.
*   Any SQL client tool (such as `psql`, pgAdmin, or DBeaver).

### Execution Instructions
To initialize the database, seed the sample data, and run the queries:

1. Connect to your PostgreSQL database.
2. Run the script [QUERY.sql](file:///g:/programming/PH-assignment/A3/QUERY.sql):
   ```sql
   \i QUERY.sql
   ```
   *Or copy the contents of the file and run it inside your database console/query editor.*

---

## 🔍 SQL Query Breakdown

The file [QUERY.sql](file:///g:/programming/PH-assignment/A3/QUERY.sql) includes 7 queries testing various SQL concepts:

### Query 1: Filter Available Champions League Matches
Retrieves all matches categorized under the 'Champions League' that are currently 'Available'.
```sql
SELECT match_id, fixture, base_ticket_price 
FROM Matches 
WHERE tournament_category = 'Champions League' AND match_status = 'Available';
```

### Query 2: Search Users by Pattern
Finds users whose names start with 'Tanvir' or contain 'Haque' using case-insensitive pattern matching (`ILIKE`).
```sql
SELECT user_id, full_name, email
FROM users
WHERE full_name ILIKE 'Tanvir%'
OR full_name ILIKE '%Haque%';
```

### Query 3: Handle Unpaid Bookings
Identifies bookings with missing (`NULL`) payment status and outputs `'Action Required'` as their status using the `COALESCE` function.
```sql
SELECT booking_id, user_id, match_id, 
       COALESCE(payment_status, 'Action Required') AS systematic_status
FROM bookings
WHERE payment_status IS NULL;
```

### Query 4: Detailed Booking Information (`INNER JOIN`)
Performs an `INNER JOIN` across all three tables (`Bookings`, `Users`, and `Matches`) to list every booking along with the user's name, match fixture, and the total cost.
```sql
SELECT b.booking_id, u.full_name, m.fixture, b.total_cost
FROM bookings b
INNER JOIN users u ON b.user_id = u.user_id
INNER JOIN matches m ON b.match_id = m.match_id;
```

### Query 5: User Booking History Overview (`LEFT JOIN`)
Retrieves all registered users and their booking IDs, ensuring that users with no bookings are still included in the result.
```sql
SELECT users.user_id, users.full_name, bookings.booking_id
FROM users
LEFT JOIN bookings ON users.user_id = bookings.user_id;
```

### Query 6: Bookings Above Average Cost (Subquery)
Retrieves bookings where the `total_cost` exceeds the average ticket price of all booking transactions.
```sql
SELECT booking_id, match_id, total_cost
FROM bookings
WHERE total_cost > (SELECT AVG(total_cost) FROM bookings);
```

### Query 7: Premium Match Selection (Pagination)
Orders matches by `base_ticket_price` in descending order, then by `match_id` ascending, skipping the first (highest price) match and returning the next two matches.
```sql
SELECT match_id, fixture, base_ticket_price
FROM matches
ORDER BY base_ticket_price DESC, match_id ASC
LIMIT 2 OFFSET 1;
```
