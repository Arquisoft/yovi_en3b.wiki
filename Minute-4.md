# Meeting Minutes 4 – GAME Y

## Date
2026-02-19

## Participants
- Elena Quintes (UO269665@uniovi.es)
- David Alonso (UO300569@uniovi.es)
- Ceyda Tolunay (UO318869@uniovi.es)
- Marcos José Sánchez (UO300022@uniovi.es)
- Lucas Uña García (UO302165@uniovi.es)
- Luis Sánchez De Posada Orihuela (UO277488@uniovi.es)

## Review of Tasks from Previous Meetings
- **Database Layers**: 3-layer architecture (Controller-Service-Repository) for backend components is confirmed.
- **Documentation Status**: Initial drafts are done, but need heavy revision based on instructor feedback.

## Agreements and Work Assignment (Open Issues)

### 1. Database & Backend Development
- **Table Ownership**: Each member is responsible for the initialization, functions (CRUD), and API testing of their respective tables:
  - **Users Table**: Assigned to **Lucas**.
  - **GameSave Table**: Assigned to **Marcos**.
  - **Matches Table**: Assigned to **Ceyda**.
- **Mock Database**: A mock environment (in-memory DB) will be set up to run tests without affecting the production database.
- **Cloud Migration**: Database will be moved from local environments to a Cloud provider to ensure continuous integration.
- **Feature**: Implementation of a "Check Connection" button in the admin/dev interface.

### 2. Documentation Refinement (Based on Feedback)
- **General**: Update and customize the GitHub `README.md`.
- **Diagrams**: 
  - Ensure naming consistency.
  - Redraw the **Context Diagram** to clearly separate the system from external entities (User and Bot).
  - Update **Building Block Diagrams** to follow professional conventions.
- **Technical Specs**: Be more specific in Section 1.2 regarding performance (e.g., testing the 200ms requirement) and usability.
- **Protocols**: Define communication protocols (JSON/HTTP) and database connection strings in Section 3.1.

### 3. Frontend & Prototypes
- Development of a functional **Login Screen** prototype.
- Capture of initial **game screenshots** for the documentation.
- Merging all current progress into the `master` branch for the upcoming control point.

## Decisions Taken
- **Infrastructure**: "Cloud-first" approach for the database.
- **Quality**: Performance metrics (200ms) must be validated with actual tests.

## Related Links

- Issues:
  - [Issue #44 – Initialize and implement Users Table (Lucas)](https://github.com/Arquisoft/yovi_en3b/issues/44)
  - [Issue #45 – Initialize and implement Matches Table (Ceyda)](https://github.com/Arquisoft/yovi_en3b/issues/45)
  - [Issue #46 – Initialize and implement GameSave Table (Marcos)](https://github.com/Arquisoft/yovi_en3b/issues/46)
  - [Issue #47 – Setup Mock Database for unit testing](https://github.com/Arquisoft/yovi_en3b/issues/47)
  - [Issue #48 – Redraw diagrams for consistency](https://github.com/Arquisoft/yovi_en3b/issues/48)
  - [Issue #49 – Develop Login Screen prototype and Game screenshots](https://github.com/Arquisoft/yovi_en3b/issues/49) 

### Pull Requests
- N/A

### Architectural Decision Records (ADRs)
- [ADR-004 – Mock Database for Testing](ADR‐004‐Mock‐Database‐for‐Testing)