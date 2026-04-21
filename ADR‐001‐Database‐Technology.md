# ADR-001: Database Technology Selection

## Status
Accepted

## Context
The GAME Y project requires persistent data storage to support game-related information.
At this early stage of the project, a decision about the database technology is needed to guide further architectural and implementation decisions.

## Decision
The team decided to use a SQL-based relational database as the persistence technology for the project because we can fix an schema for the tables and we are very used to use it in the projects.

## Consequences
- The data model will follow a relational structure.
- The backend architecture will be designed to interact with a SQL database.
- This decision may limit flexibility compared to NoSQL alternatives, but provides data consistency and maturity of tooling.
