# ADR‐005‐Backend programming paradigm

## Status
Accepted

## Context
We have to choose which paradigm we are going to use to develop the backend to ensure consistency between the different modules.

## Decision
The team decided to adopt the functional paradigm for implementing the modules instead of the OOP (Object Oriented Paradigm). The backend is based on pure functions and inmutable data.

## Consequences
* **Easier testing**: using functions that do not depend on the internal state will reduce issues when testing the app and will have a predictable behaviour.
* **Extinction of side effects**
* **Easier mantainence**: as we do not have complex hierarchies, it will be easier to understand what does each isolated function.