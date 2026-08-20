# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

A data type is what determines the kind of data a column can store such as a text or integer. This matters because the data type will determine how the database system stores the data, how it optimizes queries and allows for specific operations based off the data type. If the wrong data type is assigned to a piece of data the database could overlook certain actions such as a mathematical operation or the database might perform an action that is not what was intended for example, sorting a price like 100 and 20 but assigning a text data type will result in 100 coming before 20 because it is sorted alphabetically and 1 comes before 2.

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

A constraint is a rule enforced on a database table that ensures accuracy and consistency of the data, for example `PRIMARY KEY` enforces that every value in the column is unique, making it a unique identifier for each row in a table. `FOREIGN KEY` makes sure that a value in one table corresponds to a valid existing record in another referenced table so a value cannot reference another value that doesn't exist.

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

The difference between `WHERE` and `HAVING` is that `WHERE` filters individual rows before any grouping or aggregation compared to `HAVING` which filters aggregated groups after a `GROUP BY` has processed the rows. You can use both in the query by using `WHERE` to filter out records first, then group them using `GROUP BY`, then finally use `HAVING` to filter the resulting groups.

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

A seed file is a script used to populate a database with dummy data which is best used when working with a team because it ensures that every developer is building and testing using the same data that the entire team is using this removes the need to work on one computer and allows for more efficient workflow.

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
SELECT
    customer_name,
    SUM(total) AS total_spending
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
