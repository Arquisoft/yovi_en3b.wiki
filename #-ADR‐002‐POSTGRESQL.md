# ADR‐002‐Backend‐Structure

## Status
Accepted

## Context
To be able to develop the database we had to choose a DBMS .

## Decision
After analizing the needs of the application, the team decided to use PostgreSQL as DBMS because it offers some advantages:
- It is free and open source.
- It supports relational and non-relational databases. In a future could be useful if we need to change the database or use a hybrid approach.

## Consequences
* **Robustness and reliability**
* **Data integrity**
* **Performance and concurrency**