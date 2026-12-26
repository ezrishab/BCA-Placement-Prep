# DBMS — Interview Notes

## Key ideas
- **DBMS** stores data with structure, security, backup and concurrent access — unlike flat files.
- **Primary key:** uniquely identifies a row. **Foreign key:** links one table to another.
- **Normalization** removes redundancy: 1NF (atomic values), 2NF (no partial dependency), 3NF (no transitive dependency).
- **ACID:** Atomicity, Consistency, Isolation, Durability — the guarantees of a transaction.
- **Indexing** speeds up searching (B-tree) at the cost of extra storage and slower writes.
- **Joins:** INNER (matching rows), LEFT (all left + matches), RIGHT, FULL OUTER.

## Interview questions
1. Difference between DELETE, TRUNCATE and DROP?
   DELETE removes rows (can use WHERE, can roll back); TRUNCATE empties the table fast; DROP removes the table itself.
2. What is a deadlock in a database?
   Two transactions each wait for a lock held by the other; neither can proceed.
3. SQL vs NoSQL?
   SQL: fixed schema, relations, strong consistency. NoSQL: flexible schema, horizontal scaling, document/key-value models.
