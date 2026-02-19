# ADR-004: Selection of Mock Database for Testing

## Status
Accepted

## Context
With the migration to a Cloud-hosted PostgreSQL database, relying on a live connection for every test introduces latency and risks data pollution during concurrent development. We need a fast, isolated way to validate our 3-layer backend logic.

## Decision
The team decided to implement a **Mock Database strategy** using in-memory technologies (such as H2, SQLite :memory:, or mocking frameworks) for unit and integration tests.

## Consequences
* **Test Isolation**: Each test runs in a clean environment, preventing interference between team members.
* **Execution Speed**: In-memory operations are significantly faster than remote Cloud DB calls.
* **Development Independence**: Components (Users, GameSave, Matches) can be tested even without an active internet connection.
* **Maintenance**: Requires additional effort to keep mock data schemas synchronized with the production PostgreSQL schema.