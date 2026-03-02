# ADR‐002‐Backend‐Structure

## Status
Accepted

## Context
After selecting the SQL database, we needed to define how to organize the source code of the backend service.

## Decision
The system is implemented as a Modular Monolith. This approach was chosen to minimize infrastructure complexity and deployment overhead for the current scope of the project, while the internal modular structure ensures a clear path to microservices if future scalability requires it.
The "big picture" of the backend is divided into independent components, and split each component into 3 layers: _entry-points_, _domain_ and _data-access_. 


## Consequences
* **High Cohesion**: All code related to a specific feature is located in one folder.
* **Maintainability**: It is easier to make changes without affecting other parts of the system.
* **Scalability**: If a component becomes too large or complex, it can be easily extracted/divided since it is already isolated.
