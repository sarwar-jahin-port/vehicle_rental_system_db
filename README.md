# Vehicle Rental System Database

## Overview
This project contains a relational database design for a Vehicle Rental System, implemented in SQL.
The main script, [queries.sql](queries.sql), includes:

1. Database schema creation
2. Sample data insertion
3. Practical SQL queries demonstrating common database operations

The goal is to model core rental operations such as managing users, vehicles, and bookings, then solve business questions using SQL.

## Database Structure
The database consists of three tables:

1. `Users`
- Stores customer and admin information.
- Key fields: `user_id`, `name`, `email`, `phone`, `role`.

2. `Vehicles`
- Stores vehicle inventory and rental details.
- Key fields: `vehicle_id`, `name`, `type`, `model`, `registration_number`, `rental_price`, `status`.

3. `Bookings`
- Stores rental booking records linking users and vehicles.
- Key fields: `booking_id`, `user_id`, `vehicle_id`, `start_date`, `end_date`, `status`, `total_cost`.

## What `queries.sql` Covers
The script in [queries.sql](queries.sql) is organized as follows:

1. `CREATE TABLE` statements for `Users`, `Vehicles`, and `Bookings`.
2. `INSERT INTO` statements with sample records.
3. Query solutions for common reporting and filtering requirements.

## Query Solutions

### Query 1: Booking Details with Customer and Vehicle
Problem:
Retrieve booking information along with customer name and vehicle name.

Concepts used:
- `INNER JOIN`

SQL:
```sql
SELECT 
	b.booking_id, 
	u.name AS customer_name, 
	v.name AS vehicle_name, 
	b.start_date, 
	b.end_date
FROM Bookings b
INNER JOIN Users u ON b.user_id = u.user_id
INNER JOIN Vehicles v ON b.vehicle_id = v.vehicle_id;
```

Solution explanation:
This query joins `Bookings` with `Users` and `Vehicles` to return human-readable booking records instead of only IDs.

Expected result (from sample data):
- Returns all bookings with the matching customer and vehicle names.

### Query 2: Vehicles Never Booked
Problem:
Find all vehicles that have never been booked.

Concepts used:
- `NOT EXISTS`

SQL:
```sql
SELECT *
FROM Vehicles v
WHERE NOT EXISTS (
	SELECT 1 
	FROM Bookings b 
	WHERE b.vehicle_id = v.vehicle_id
);
```

Solution explanation:
`NOT EXISTS` filters vehicles for which no related record is found in `Bookings`.

Expected result (from sample data):
- Returns vehicles with no booking history.

### Query 3: Available Vehicles by Type
Problem:
Retrieve all available vehicles of a specific type (cars).

Concepts used:
- `WHERE`

SQL:
```sql
SELECT name, model, registration_number, rental_price
FROM Vehicles
WHERE type = 'car' 
  AND status = 'available';
```

Solution explanation:
This query applies two filters: vehicle type must be `car`, and status must be `available`.

Expected result (from sample data):
- Returns `Toyota Corolla` only.

### Query 4: Vehicles with More Than 2 Bookings
Problem:
Find the total number of bookings for each vehicle and display only those with more than 2 bookings.

Concepts used:
- `GROUP BY`
- `HAVING`
- `COUNT`

SQL:
```sql
SELECT 
	v.name, 
	COUNT(b.booking_id) AS total_bookings
FROM Vehicles v
JOIN Bookings b ON v.vehicle_id = b.vehicle_id
GROUP BY v.name
HAVING COUNT(b.booking_id) > 2;
```

Solution explanation:
The query aggregates bookings per vehicle and uses `HAVING` to keep only vehicles with booking count greater than 2.

Expected result (from sample data):
- Returns `Honda Civic` with `3` bookings.

## How to Run
Use PostgreSQL (or another SQL engine with minor syntax adjustments):

1. Create a database.
2. Open and execute [queries.sql](queries.sql).
3. Run each query block to verify the outputs.

## Notes
- `SERIAL` is PostgreSQL-specific.
- The sample data is intentionally small for learning and demonstration.
