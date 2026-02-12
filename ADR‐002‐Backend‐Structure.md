# ADR‐002‐Backend‐Structure

## Status
Accepted

## Context
After selecting the SQL database, we needed to define how to organize the source code of the backend service.

## Decision
The team decided to divide the whole stack into independent components, and split each component into 3 layers: _entry-points_, _domain_ and _data-access_. 

## Consequences
* **High Cohesion**: All code related to a specific feature is located in one folder.
* **Maintainability**: It is easier to make changes without affecting other parts of the system.
* **Scalability**: If a component becomes too large or complex, it can be easily extracted/divided since it is already isolated.
