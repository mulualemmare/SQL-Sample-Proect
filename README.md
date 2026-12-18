# SQL-Sample-Proect
-- Capstone Project — DVD Rental Database
-- Section 1: DDL and DML (Scenario-Based)
-- Scenario 1: A new customer walks into the store to rent a movie. You need to capture all the necessary information.
-- 1. Write the DDL to create a new temporary table called new_customer with appropriate fields (first_name, last_name, email, address_id, active, etc.).
-- 2. Insert a record for the new customer into the new_customer table.
-- 3. Insert the customer into the main customer table based on the record in new_customer.
-- 4. Simulate a new rental:
-- Insert a new record into the rental table 
for this customer, including rental date, inventory_id (assume it's available), and staff_id.

-- 5. Insert a corresponding payment record into the payment table for this rental, recording the amount and payment date.

-- Scenario 2: A new film is released and needs to be added to the system.
-- 6. Create a temporary table new_film with fields such as title, description, release_year, language_id, rental_duration, 
--rental_rate, length, replacement_cost, and rating.
-- 7. Insert a record for the new film into new_film table.
-- 8. Insert the new film into the main film table using the data from new_film.
-- 9. Add inventory: insert 3 available copies of this new film into the inventory table, assigning them to different store locations.

-- Section 2: DQL — Data Query Language (SELECT, WHERE, Aggregates, GROUP BY, HAVING, ORDER BY, JOINS, Subqueries)
-- General Analysis
-- 8. List the top 10 longest movies along with their length and title.
-- 9. Find all customers who have rented more than 10 movies.
-- 10. Get the average rental rate for each movie rating (G, PG, R, etc.).
-- 11. Find the top 5 cities with the most customers.
-- 12. Show the total revenue (payment amount) collected by each staff member.
-- 13. Retrieve the 10 most rented films along with how many times each was rented.
-- 14. Find the customer who has spent the most in total payments.
